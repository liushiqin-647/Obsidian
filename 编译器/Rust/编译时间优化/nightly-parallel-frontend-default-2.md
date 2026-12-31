# Nightly 并行前端默认线程数为 2

## 相关链接

- MCP：https://github.com/rust-lang/compiler-team/issues/1005
- 实施 PR：https://github.com/rust-lang/rust/pull/162848
- PR 关联 Zulip 讨论：https://rust-lang.zulipchat.com/#narrow/channel/131828-t-compiler/topic/Enabling.20the.20parallel.20frontend.20by.20default.20on.20nightly/with/624597688
- 早期 tracking issue：https://github.com/rust-lang/rust/issues/113349

## 概述

- 主题：在 nightly/dev channel 默认启用 2 个并行前端线程（`--jobs-frontend 2`）。
- 方案来源：compiler-team MCP `#1005`。
- 落地 PR：`rust-lang/rust#162848`，标题 `Use 2 parallel frontend threads by default on the nightly and dev channel`，作者 `Kobzol`。
- 关键提交：`069674a3063eb00dd2543a5021234d10a2001d49`。

## 原因：要解决什么问题

1. 并行前端此前只能在 nightly 上通过 `-Zthreads` 显式开启，stable 用户默认使用串行前端。
2. MCP `#1005` 的目标是最终在 stable 上提供并行前端，但直接切换 stable 默认存在风险：
   - 并行模式仍有产物/诊断可复现性问题；
   - 需要更多正确性和稳定性验证；
   - 需要真实用户反馈；
   - 资源使用（线程/内存/OOM）需要控制。
3. 因此先在 nightly/dev 上默认启用并行前端，作为收集反馈的试点阶段。
4. UI 测试继续默认使用单线程，避免诊断输出顺序不稳定导致 `.stderr` 对比失败。

## 理由：为什么默认值是 2

MCP `#1005` 在 `Enabling on nightly` 章节中明确写道：

> It makes sense to limit the parallelism to `--jobs-frontend 2`, this way we may get fewer reported bugs and reproducibility issues, but we'll at least get less reports related to resource exhaustion issues like OOMs.

同节还说明：

> After all the options are implemented, the parallel frontend needs to be enabled by default on nightly by default, and we'll need to collect user feedback for it for at least ~3 months.

因此，2 是保守的 nightly 试运行值，而不是理论最优并行度：

- 1 是串行，不会真正启用并行前端路径；
- 2 是最小并行值，能验证并行路径；
- 相比 4/8/16 线程，能减少并发 bug、可复现性问题和 OOM 等资源耗尽反馈；
- 先收集约 3 个月 nightly 用户反馈，再进行后续 stabilization；
- stable/beta 保持串行，UI 测试保持单线程。

## 上游实现位置

### 1. bootstrap 在 nightly/dev 构建时设置默认值

`src/bootstrap/src/core/build_steps/compile.rs` 第 1313-1319 行附近：

```rust
let nightly = builder.config.channel == "nightly" || builder.config.channel == "dev";
if nightly {
    // We want to enable Polonius Alpha by default on nighty
    cargo.env("CFG_DEFAULT_POLONIUS_NEXT", "1");
    // Enable 2 threads for the parallel frontend by default on nightly
    cargo.env("CFG_DEFAULT_FRONTEND_JOBS", "2");
}
```

### 2. rustc 会话解析默认值

`compiler/rustc_session/src/config.rs` 的 `parse_jobs_all()`，约第 1574-1597 行：

```rust
None => {
    if let Some(default_frontend_jobs) = option_env!("CFG_DEFAULT_FRONTEND_JOBS") {
        let mut frontend_jobs = parse_jobs_one(
            early_dcx,
            "CFG_DEFAULT_FRONTEND_JOBS",
            default_frontend_jobs,
            true,
            &mut available,
        );

        if let Some(jobs) = jobs
            && frontend_jobs.limit() > jobs.limit()
        {
            frontend_jobs = jobs;
        }
        frontend_jobs
    } else {
        JobsMode::Sequential
    }
}
```

行为：

- 未显式传 `--jobs-frontend` / `-Zthreads` 时，nightly/dev 默认 `JobsMode::Parallel(2)`；
- 用户显式传 `--jobs-frontend` / `-Zthreads` 时优先使用用户值；
- 如果 `--jobs` 更小，默认前端线程数会被 `--jobs` 上限压低；
- stable/beta 没有 `CFG_DEFAULT_FRONTEND_JOBS`，默认 `JobsMode::Sequential`。

## 状态

- MCP `#1005`：`2026-06-23` 创建，`2026-07-08` 关闭。
- PR `#162848`：`2026-09-16` 创建，`2026-11-13` 合并（merged）。
- 合并后效果：
  - nightly/dev 默认并行前端线程数 2；
  - stable/beta 仍默认串行；
  - UI 测试仍默认 1 个前端线程。
- 性质：nightly 试点默认值，后续仍可能根据反馈调整。

## 备注

- 当前本地 `/home/liushiqin/rust-1.100.1` 源码快照中还没有这段 nightly 默认 2 线程逻辑；以上代码位置来自 upstream `rust-lang/rust` master。

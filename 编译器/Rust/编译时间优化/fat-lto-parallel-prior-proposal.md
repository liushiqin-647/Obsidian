# Fat LTO 并行代码生成：最早的社区提出记录

## 相关链接

- compiler-team MCP：#1023 `Parallel and scoped fat LTO`
  https://github.com/rust-lang/compiler-team/issues/1023
- Rust PR：#159767 `Add -Zfat-lto-partitions to split fat LTO for parallel codegen`
  https://github.com/rust-lang/rust/pull/159767
- Rust PR：#159768 `Add -Zfat-lto-crates: scoped fat LTO inside a ThinLTO link`
  https://github.com/rust-lang/rust/pull/159768
- MCP 关联 Zulip 讨论：
  https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Parallel.20and.20scoped.20fat.20LTO.20compiler-team.231023/with/612325197
- 作者个人 fork 实现提交：
  - https://github.com/OursCodeur/rust/commit/526b85dc872d4a732675e08eaaeaa124f6690984
  - https://github.com/OursCodeur/rust/commit/de397115594872d4e8074ae6acf6a4e03cc3b4b2

## 概述

- 最早提出人：`OursCodeur`
- 提案 MCP：`rust-lang/compiler-team#1023`，标题 `Parallel and scoped fat LTO`
  - 创建时间：`2026-07-23T10:42:52Z`
- 实现 PR：
  - `rust-lang/rust#159767` `Add -Zfat-lto-partitions to split fat LTO for parallel codegen`
    - 创建时间：`2026-07-23T10:48:32Z`
  - `rust-lang/rust#159768` `Add -Zfat-lto-crates: scoped fat LTO inside a ThinLTO link`
    - 创建时间：`2026-07-23T10:52:50Z`
- 主题：在 fat LTO 完成完整合并和 IR 优化后，把优化后的 module 拆分为多个 partition，并行执行 codegen；同时提出 scoped fat LTO 实验方案。

## 原因：要解决什么问题

1. Full fat LTO 会把参与 LTO 的 LLVM IR 合并成一个 module，但 rustc 随后只把这个优化后的 module 交给一个 backend codegen job。
2. ThinLTO 可以按 module 并行，但它依赖 module summary 和选择性 function importing，而不是把所有 IR 合并成一个完整 module。
3. 因此 fat LTO 虽然具有完整程序优化视图，但 codegen 阶段存在单 module/单 job 的串行瓶颈。
4. 提案希望在保留现有 fat-LTO 合并与 IR 优化流程的前提下，并行化优化后的机器码/object 生成。

## 方案与理由

### MCP #1023 提出两个实验开关

1. `-Zfat-lto-partitions=N`
   - 保留现有 fat-LTO merge 和 IR optimization pipeline；
   - 当 `N > 1` 时，把优化后的 module 拆成 N 个 function partitions 和 1 个 data partition；
   - 在 jobserver 预算内并行 codegen；
   - `N=1` 是默认值，保持原单 module 路径；
   - 合法范围：`1..=256`。

2. `-Zfat-lto-crates=a,b`
   - 在 ThinLTO link 中选择若干 crate，合并成一个 core；
   - core 使用 fat-LTO 优化 pipeline；
   - core 之外的 crate 仍作为独立 ThinLTO module。

### 关键设计约束

- Partitioning 发生在 fat-LTO IR optimization 之后，以保留完整合并优化。
- 不可分割的定义必须放在同一 partition：
  - COMDAT members；
  - aliases 及其 target；
  - ifunc resolver；
  - 必须保持在一起的 block-address 引用用户。
- 被其他 partition 引用的 local definition 会提升为 external linkage + hidden visibility + `dso_local`。
- 如果 module 含有 module-level inline assembly，所有定义保留在 partition 0，且只在 partition 0 保留 assembly。
- Partition 名称来自索引，结果按索引顺序收集，不依赖 worker 完成顺序。
- 测试要求：
  - 固定 N 下重复构建输出 byte-identical；
  - 并行 codegen 与 `-Zno-parallel-backend` 输出 byte-identical；
  - 不同 partition 数之间不要求 byte-identical。

### Scoped fat LTO 与增量缓存

- Scoped core 没有 dep-graph node，因此需要额外的增量复用控制：
  - pre-LTO merge cache 使用 sorted member names + LLVM full-module hashes，manifest 保存 BLAKE3 checksum；
  - post-LTO objects 只有在 pre-LTO merge 命中、work products 完整且 LLVM ThinLTO cache key 匹配时才复用；
  - cache 文件先写临时路径再 rename，避免修改旧 incremental session 的 hardlink 文件；
  - 缺失/checksum 不匹配/格式错误/partition 不完整时重建。
- 作者也明确指出：scoped core 不等价于 full fat LTO，只有选中的 core 获得无限制的 merged-module 优化；收益取决于 crate 结构和 core 大小。

## 性能数据

作者在约 110k LoC 的个人项目、16 线程主机上给出 warm-dependency release rebuild 数据（启用 `-Zverify-llvm-ir`，每种模式运行两次）：

| 模式 | 时间 | 相对 N=1 |
|---|---:|---:|
| Full fat LTO, N=1 | 155s / 156s | 基线 |
| Full fat LTO, N=16 | 104s / 102s | 约 33% 更少 wall time |
| Scoped core, N=16 | 40s / 40s | 约 75% 更少 wall time |

PR #159767 中给出的 partitioning 部分数据：

- `N=1`：155.50s / 155.26s，平均 155.38s；
- `N=16`：104.71s / 102.42s，平均 103.57s；
- 约减少 33.3% wall time。

## 验证

MCP 中作者列出的验证包括：

- `./x fmt --check`、tidy；
- LLVM、Cranelift、GCC backend check；
- touched SSA/LLVM compiler crates 的 Clippy；
- `fat-lto-partitions` run-make 测试：
  - 默认 vs 显式 N=1；
  - 固定 N determinism；
  - parallel vs sequential 输出；
  - artifact counts；
  - saturated-jobserver 回归。
- `fat-lto-crates` 缓存/增量测试：
  - 未变化复用；
  - core body 变化；
  - core 外 imported body 变化；
  - 损坏的 merge data；
  - malformed/duplicate key records；
  - missing partition objects；
  - partition-count 双向变化；
  - A-B-A rebuild。
- `reproducible-build-2`。

作者关于 LLM 的声明：

> Abiding by the upcoming LLM policy, I used LLMs solely to analyze the test suite completeness and suggest further edge cases validations, not for code generation.

即按作者陈述：LLM 只用于测试集完整性分析和额外 edge case 建议，没有用于代码生成。

## Zulip 讨论中的反馈要点

在 MCP 关联的 Zulip topic（`t-compiler/major changes`，消息 ID `612325197` 起）中，维护者的反馈并不是只针对 `-Zfat-lto-partitions=N`，而是覆盖整个提案：

- `RalfJ`：质疑验证声明与 tidy 失败；指出文本/实现有 LLM 生成特征，认为 MCP 应由人类完整撰写，LLM 辅助但未经本人验证的内容应标明；对验证声明感到不放心。
- `Nikita Popov`：认为实现自己重造 module splitting，而不是使用 LLVM 的 `SplitModule` / LTO `splitCodeGen`；同时指出 split 只发生在 codegen，不是 optimization。
- `bjorn3`：
  - 认为 MCP 包含两个互不相关的提案：codegen 前 split 和 ThinLTO 内做 fat LTO；
  - 质疑 split 是否真的有明显编译时间收益（主要慢在 optimization）；
  - 质疑 `-Zfat-lto-crates` 的使用场景：如果能用 ThinLTO，为什么还要局部 fat LTO；fat LTO 不天然更快；
  - 建议如果 fat LTO 太慢，应该让 ThinLTO 更适合需求，而不是让 fat LTO 基础设施更复杂。
- 作者 `Thomas Portal`（GitHub: `OursCodeur`）回应：
  - 承认用 GPT 辅助检查了验证清单，但文字/代码由本人负责；
  - 接受把 MCP 拆成两个方向的建议；
  - 表示愿意从 LLVM 的实现重新开始；
  - 接受暂时搁置 `-Zfat-lto-crates`，等有明确 runtime/size 收益再提；
  - 最后表示将关闭 MCP 和 drafts。

## 状态

- MCP `#1023`：
  - 创建：`2026-07-23T10:42:52Z`
  - 关闭：`2026-07-23T12:27:44Z`
  - 结论：未继续推进。
- PR `#159767`：
  - 创建：`2026-07-23T10:48:32Z`
  - 关闭：`2026-07-23T12:24:25Z`
  - `state: closed`，`merged: false`
  - 唯一评论是 `rust-log-analyzer` 报告 tidy / clang-format 失败。
- PR `#159768`：
  - 创建：`2026-07-23T10:52:50Z`
  - 关闭：`2026-07-23T12:24:10Z`
  - `state: closed`，`merged: false`
  - 依赖 PR `#159767`，实现 scoped-core 部分；
  - 唯一评论同样是 `rust-log-analyzer` 报告 tidy / clang-format 失败。
- 关闭原因：作者 `OursCodeur` 在 MCP 中说明：

> Closing, following quick and clear feedback on the Zulip stream, thanks everyone! I'll pursue the underlying thinLTO avenue further instead, as suggested.

即：作者在 Zulip 收到快速而明确的反馈后关闭了 MCP/PR，转而继续研究建议的 ThinLTO 方向。

该提议最终未合入，原因是当时社区反馈建议转往 ThinLTO 方向继续探索。

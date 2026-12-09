rustc 是 Rust 写的，编它得先有一个 rustc。于是构建分几轮，每轮产出一整套"编译器 + 标准库"，这一整套就叫一个 stage。构建系统在 `src/bootstrap`，入口是 `./x`（Windows 上是 `x.ps1`）。

## 为什么不能一步到位

最初的 rustc 用 OCaml 写，早已废弃。现在唯一的办法是拿"稍旧一点的 rustc"编"新一点的 rustc"：先下载当轮 beta 当起点，再一轮轮往上叠。

## 四个 stage

```mermaid
graph LR
  S0["stage0<br/>下载的 beta"] -->|编 rustc 源码| S1["stage1<br/>日常开发"]
  S1 -->|编 rustc 源码| S2["stage2<br/>发布"]
  S2 -->|重编 std 比对| S3["stage3<br/>可选"]
```

| stage | 编译器从哪来 | 标准库从哪来 | 用途 |
|---|---|---|---|
| 0 | 下载的 beta，本身不编 | 下载的 beta std | 只当工具用 |
| 1 | 用 stage0 编 rustc 源码 | 用 stage1 编 std 源码 | 日常开发 |
| 2 | 用 stage1 编 rustc 源码 | 用 stage2 编 std 源码 | 发布 |
| 3 | 同 stage2 | 用 stage2 重编 std，与上一次比对 | 可选，验证可复现 |

规律：**stage N 的编译器由 stage N-1 编出，stage N 的 std 由 stage N 编出。**

stage0 的 std 现在直接下 beta 的预编译版。早期流程是拿 stage0 从源码树里编一份，那时 std 得靠 `cfg(bootstrap)` 同时兼容两个编译器版本。

## 为什么 stage1 不能发布

| 问题 | 说明 |
|---|---|
| ABI 可能不匹配 | stage0 生成的代码和新编译器生成的不一致，动态库、`rustc_private` 工具、测试都容易出问题 |
| 可能继承旧 bug | 新代码交给旧编译器编，旧编译器的 codegen 缺陷会一起带进来 |

stage2 才是"新编译器编新编译器"，自举闭环。stage3 是最后一道校验：stage2 重编出的 std 和上一轮逐字节相同，说明输出稳定。

`proc-macro` 是例外，它走 C FFI 桥 `proc_macro::bridge`，stage1 上也能正常用。

## 目录

```text
build/<host>/
├── stage0/            下载的编译器
├── stage0-sysroot/    临时 sysroot，装刚编出的 std，供 stage0 编 stage1 时用
├── stage1/            可以直接当 sysroot 用的完整目录
├── stage1-std/        中间产物
├── stage1-rustc/
├── stage2/
├── stage2-std/
└── stage2-rustc/
```

`stageN/` 是拼好的成品，`stageN-std/`、`stageN-rustc/` 是编到一半的零件，最后硬链接进成品目录。

## 命令

```bash
./x build --stage 1              # 改编译器时的常用命令
./x build --stage 1 library/std  # 只编标准库
./x dist --stage 2               # 发布构建
```

`--stage N` 的意思是"用 stage N 的编译器来编"，所以 `./x build --stage 0 rustc` 产出的是 stage1 rustc——差一位，第一次用容易懵。

| 子命令 | 默认 stage |
|---|---|
| `check`、`clippy`、`doc`、`build`、`test` | 1 |
| `dist`、`install`、`bench` | 2 |

配置写在 `bootstrap.toml`（旧名 `config.toml`）。

## 容易混

| 说法 | 实际 |
|---|---|
| stage0 是 stable | 是 beta，因为编译器源码会用当轮 beta 才有的特性 |
| rustup 装的也是分 stage 编的 | 装的是别人编好的 stage2，本地没有 `stageN/` 目录 |
| `cargo build` 也会走 stage | 自己的项目只有一次 rustc 调用，看到 stage 说明在编 rustc 本身 |
| `stage1 compiler artifacts` 指我的 crate | 指那套编译器，stage 既是轮次也是目录名 |
| `cfg(bootstrap)` 是配置项 | 源码里的开关，标记"这段正在被旧编译器编" |

相关：[[package 和 crate]]、[[cargo 与 rustc 的编译流程]]、[[编译期 vs 运行时]]

cargo 是调度器，rustc 是单 crate 编译器：cargo 决定"调谁、按什么顺序、带什么参数"，自己从不编译代码；rustc 每次只处理一个 crate。crate 怎么划分见 [[package 和 crate]]，文件放哪见 [[项目文件结构]]。

## 总览

```text
Cargo.toml + 源码
   │ cargo：解析依赖（建包图）→ 展开 unit graph → 查 fingerprint
   ▼
unit graph（每个 unit = 一个 crate + 一套编译参数）
   │ 按 DAG 拓扑序，并行调 rustc
   ▼
rustc × N  →  liba.rlib、libb.rlib …（依赖先编）
   │ 最后一个 bin crate 编完，调 cc / lld
   ▼
可执行文件
```

| | cargo | rustc |
|---|---|---|
| 作用 | 读 `Cargo.toml`，排构建计划，调度编译器 | 把**一个** crate 编成 `.rlib` 或可执行文件 |
| 一次处理 | 整个依赖图 | 一个 crate |
| 输入 | 清单、lock 文件、源码树 | 一个 crate root + 依赖的 `.rlib` |
| 输出 | `target/` 下的完整产物 | 单个 `.rlib` / `.rmeta` / 可执行文件 |

## cargo 做的事

### 解析依赖，建出包图

`Cargo.toml` 写的是版本范围，不是具体版本：

```toml
serde = "1.0"      # 意思是 >=1.0.0, <2.0.0
```

依赖自带的 `Cargo.toml` 也各自声明范围，所以同一个包可能被要求不同版本。resolver 要定两件事：用哪个版本、开哪些 feature。

- 版本范围有交集：取其中最新的
- 交集为空（一个要 `0.9`、一个要 `1.0`）：允许两份共存，`deps/` 里出现两个 `.rlib`
- feature 取并集：同一构建里，任何一方开了 `derive`，这个包就带 `derive` 编一次，所有使用方共用

结果写进 `Cargo.lock`（精确版本 + 校验和）。之后 `cargo build` 直接照 lock 来，不再重算；只有改 `Cargo.toml` 或跑 `cargo update` 才重新求解。

这一步同时建出**包图**：节点是 package，边是"A 依赖 B"，`cargo tree` 画的就是它。包图必须无环；`dev-dependencies` 是例外，允许成环，不参与正式构建。

### 展开成 unit graph

包图只说明用哪份代码，还不能直接排编译——同一个包可能编出好几份。于是展开成以 unit 为节点的图，这才是调度器真正用的那张：

unit 不是"一个 crate"，而是"一个 crate + 一套确定的编译参数"：

| 同一依赖的不同情况 | 是否算不同 unit |
|---|---|
| 不同 feature 组合 | 是，各编一份 |
| 不同 profile（debug / release） | 是 |
| 不同编译模式（build / test / check） | 是 |

所以项目里只有一个 `serde`，`target/debug/deps/` 里可能躺着好几份不同 feature 的 `.rlib`，文件名靠哈希区分。

### 查 fingerprint，跳过没变的

fingerprint 决定哪些 unit 可以跳过。它看：

- 源码文件的哈希或 mtime
- rustc 版本
- 编译参数、feature 集合、profile
- 依赖的 fingerprint（依赖重编了，自己也要重编）
- `build.rs` 产出的环境变量

全都对得上，这个 crate 就不重编——这就是"改一行代码不会重编依赖"的原因。

### build.rs 排在最前

`build.rs` 要在正式编译前编好并运行：它编在宿主机上（不是目标平台），跑完把 `OUT_DIR` 和 `cargo:rustc-*` 指令交回 cargo，影响后续所有 crate 的编译参数。所以它总排在依赖图最前面。

## cargo 调 rustc 的命令行

`cargo build -v` 会把真实命令打出来。一个 lib + bin 的项目大概是这样：

```bash
# 先编 lib
rustc --crate-name mylib --edition=2024 src/lib.rs \
      --crate-type lib \
      --emit=dep-info,metadata,link \
      -C debuginfo=2 -C metadata=1a2b3c4d \
      --out-dir target/debug/deps

# 再编 bin，通过 --extern 拿到 lib
rustc --crate-name myapp --edition=2024 src/main.rs \
      --crate-type bin \
      --emit=dep-info,link \
      -C debuginfo=2 -C metadata=9f8e7d6c \
      --extern mylib=target/debug/deps/libmylib-1a2b3c4d.rlib \
      -L dependency=target/debug/deps \
      --out-dir target/debug/deps
```

常用参数：

| 参数 | 作用 |
|---|---|
| `--crate-name` / `--crate-type` | 这个 crate 叫什么、编成什么（bin、lib 等） |
| `--extern mylib=...rlib` | 依赖这样接进来，路径写死 |
| `-C metadata=...` | 由包名、版本、feature、profile 算出的哈希，让不同变体的符号不冲突，也进文件名 |
| `--emit=metadata` | 只产 `.rmeta`，`cargo check` 就只发这个 |
| `--emit=link` | 产 `.rlib` 或可执行文件 |
| `-L dependency=...` | 告诉 rustc 去哪找依赖 |

## rustc 编一个 crate

rustc 一次只处理一个 crate：

```text
解析 → 宏展开 → 名称解析 → 类型检查（读依赖的 .rmeta）
     → MIR 优化 → 单态化 → LLVM IR → 目标文件 .o
     → 打包成 .rlib，或链接成可执行文件
```

### 类型检查要读依赖的元数据

`--extern` 传进去的 `.rlib` 里嵌着 `.rmeta`，rustc 先读它，知道依赖里有哪些类型、哪些签名。所以**依赖必须比使用者先编完**，整个构建是一张有向无环图，cargo 按拓扑序推进。

### 单态化发生在使用方

泛型函数 `Vec::push` 的机器码不是在标准库里生成好的，而是在你的 crate 里按具体类型实例化出来的。于是：

- 泛型多的库，下游每个 crate 都要重新生成一遍代码，编译变慢
- `#[inline]` 的函数会把 MIR 一起带进 `.rlib`，让下游能内联——这也是它比普通函数多占体积的原因

## rlib 里装了什么

`.rlib` 本质是 `ar` 归档：

| 内容 | 作用 |
|---|---|
| 目标文件 `.o` | 最终链接用 |
| `.rmeta` | 下游做类型检查用，不含机器码 |
| MIR（部分函数） | 供下游内联泛型和 `#[inline]` 函数 |
| 依赖列表 | 防止漏链 |

所以它既是可链接的静态库，又是可被读取的接口描述。

## 并行与链接

- 没有依赖关系的 crate 可以同时编，cargo 用 jobserver 限制并发（默认按 CPU 核数）
- 同一个 crate 内部还能切成多个 CGU 并行 codegen
- 整个 DAG 跑完，bin crate 进入**链接**：rustc 调 `cc`（或 lld），把用到的 `.o` 和系统库拼成可执行文件

链接经常是大项目最慢的一步：它是串行的，而且要把所有 crate 的产物合到一起。

## 增量：两层缓存

| 层 | 谁管 | 粒度 | 失效条件 |
|---|---|---|---|
| 增量编译 | rustc `-C incremental` | crate 内部（函数、查询） | 该 crate 源码改动 |
| freshness | cargo fingerprint | crate 之间 | 源码、参数、feature、依赖任一变化 |

cargo 判断"这个 crate 要不要重编"，rustc 判断"重编时哪些查询结果能复用"。两层叠加，才有改一行代码秒级出结果的效果。

## 拆 crate 的取舍

crate 划得越细，并行度越高、改动的重编范围越小；但代价也真实存在：

| 拆分方式 | 好处 | 代价 |
|---|---|---|
| 拆得细 | 改动只重编局部，构建可并行 | 每个 crate 有元数据和链接开销；边界切断优化，跨 crate 内联要用 LTO |
| 拆得粗 | 边界少，优化能跨函数做 | 改一行重编一大块，并行度也上不去 |

所以"多拆几个 crate"不是免费的，得看项目的编译时间和优化需求。

## 常见现象

| 现象 | 原因 |
|---|---|
| 首次构建特别慢，之后很快 | 依赖全部要编一次，之后 fingerprint 命中 |
| 加了 feature 后依赖重编 | feature 变了，unit 变了 |
| `cargo check` 快得多 | 只 `--emit=metadata`，不做 codegen 和链接 |
| 改一行只重编一个 crate | 只有它的 fingerprint 变了 |
| release 又慢一次 | profile 不同，是另一套 unit |
| 链接阶段卡住 | 所有 crate 编完后统一链接，串行 |

## 怎么观察

```bash
cargo build -v          # 每条真实的 rustc 命令
cargo build --timings   # 每个 crate 的耗时和并行度，产出 HTML
cargo tree              # 包图（人类可读）
cargo metadata          # 包图的 JSON 形式
ls target/debug/deps/   # 带哈希的 rlib / rmeta
```

想看 unit graph 本身，得用 nightly：`cargo +nightly build -Z unstable-options --unit-graph`，能打出真正参与调度的每个 unit。

相关：[[项目文件结构]]、[[package 和 crate]]、[[rustc codegen 后端选择]]、[[clang 与 rustc 编译开关对照]]

crate 是 rustc 的一次编译单元，package 是 Cargo 的管理单位：一个 `Cargo.toml` 就是一个 package，通常产出多个 crate。构建过程见 [[cargo 与 rustc 的编译流程]]，文件布局见 [[项目文件结构]]。

## 三者的区别

| | package | crate | module |
|---|---|---|---|
| 是什么 | 一个 `Cargo.toml`，版本和发布的单位 | 一次 `rustc` 调用 | crate 内的命名空间 |
| 谁处理 | cargo | rustc | 编译器前端 |
| 边界 | 依赖声明 | `pub` 可见性 | 编译期抹平 |

有版本号的是 package，能单独 `rustc` 编一次的是 crate。crate 同时也是隐私边界；module 只组织代码，编译时被抹平。

## crate 的种类

Cargo 用 target 声明产出：`[[bin]]` 是可执行文件，`[lib]` 是库。库的具体形态写在 `crate-type` 里，构建时翻译成 `--crate-type`：

```toml
[package]
name = "myapp"
version = "0.1.0"

[lib]
crate-type = ["rlib", "cdylib"]    # → --crate-type rlib,cdylib

[[bin]]
name = "tool"
path = "src/bin/tool.rs"           # → --crate-type bin
```

| 值 | 产物 |
|---|---|
| `bin` | 可执行文件 |
| `lib`（rlib） | `.rlib`，默认库类型 |
| `dylib` | 动态库，Rust 之间 |
| `cdylib` | 动态库，给 C 等 |
| `staticlib` | 静态库 `.a`，给 C 等 |
| `proc-macro` | 过程宏，与普通 lib 互斥 |

- `[lib]` 只能写库类型：`rlib`（默认）、`dylib`、`cdylib`、`staticlib`
- `proc-macro` 用 `proc-macro = true`，不写进 `crate-type`
- `[[bin]]` 不写 `crate-type`，固定为 `bin`
- 写多个仍是一次编译、一个 crate，只是多几份产物

## 一个 package 有几个 crate

lib 最多 1 个，bin 不限，至少要有 1 个 target。

```mermaid
graph LR
  P[myapp package] --> B[bin: main.rs]
  P --> L[lib: lib.rs]
  P --> T[bin: tool.rs]
```

- 只有 `main.rs`：1 bin
- 加 `lib.rs`：1 bin + 1 lib
- `src/bin/` 每个文件或子目录：再多 1 bin

bin 的位置自动发现，也可以用 `[[bin]]` 指定；`autobins = false` 关掉自动发现。完整目录见 [[项目文件结构]]。

## crate root

每个 crate 只有一个 root：bin 是 `main.rs`，lib 是 `lib.rs`；测试、示例、`build.rs` 也是独立 crate，各有自己的 root。

`main.rs` 和 `lib.rs` 同时存在时是**两个 crate**，各编一次；bin 能看到同包 lib 的 `pub` 项，方向反过来不行。

## 依赖的 crate

`[dependencies]` 里的包也是 crate，但不算项目组成：

| | 自己的 crate | 依赖的 crate |
|---|---|---|
| 来源 | target 或 workspace 成员 | `[dependencies]` |
| 源码 | 自己的仓库 | registry、vendor 或 git |
| 算项目组成 | 算 | 不算 |

依赖只能链接 lib crate，`bin` 和 `proc-macro` 都不行。

## 容易混

| 说法 | 实际 |
|---|---|
| 简单项目里两个词混用 | 只有 `lib.rs` 时 1:1 |
| crates.io 上叫 crate | `cargo publish` 发的是 package |
| package 名和 crate 名 | 可以不同 |
| `crate::` | 指当前 crate，不是 package 名 |
| `use serde::...` 里的 `serde` | 是 crate 名 |

相关：[[项目文件结构]]、[[cargo 与 rustc 的编译流程]]、[[cargo 与 rustc 的并发编译]]

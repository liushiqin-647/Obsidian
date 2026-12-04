crate 是 rustc 的一次编译单元，package 是 Cargo 的管理单位：一个 `Cargo.toml` 就是一个 package，通常产出多个 crate。构建过程见 [[cargo 与 rustc 的编译流程]]，文件布局见 [[项目文件结构]]。

## 三者的区别

| | package | crate | module |
|---|---|---|---|
| 是什么 | 一个 `Cargo.toml`，版本和发布的单位 | 一次 `rustc` 调用 | crate 内的命名空间 |
| 谁处理 | cargo | rustc | 编译器前端 |
| 边界 | 依赖声明 | `pub` 可见性 | 编译期抹平 |

crate 既是编译单元，也是隐私边界。module 只组织代码，整个 crate 一次编译，内部再切成多个 CGU 并行 codegen。

判断：有版本号的是 package，能单独 `rustc` 编一次的是 crate。

## crate 的种类

Cargo 里用 target 声明产出：`[[bin]]` 是可执行文件，`[lib]` 是库。库的具体形态写在 `[lib]` 的 `crate-type` 字段里，cargo 构建时翻译成 rustc 的 `--crate-type` 参数：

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

`--crate-type` 的取值：

| 值 | 产物 |
|---|---|
| `bin` | 可执行文件 |
| `lib`（rlib） | `.rlib`，默认库类型 |
| `dylib` | 动态库，Rust 之间 |
| `cdylib` | 动态库，给 C 等 |
| `staticlib` | 静态库 `.a`，给 C 等 |
| `proc-macro` | 过程宏，与普通 lib 互斥 |

- `[lib]` 只能写库类型：`rlib`（默认）、`dylib`、`cdylib`、`staticlib`
- `proc-macro` 在 Cargo 里用 `proc-macro = true`，不写进 `crate-type`
- `[[bin]]` 不写 `crate-type`，固定 `bin`
- 写多个仍是一次编译、一个 crate，只是多几份产物

## 一个 package 有几个 crate

lib 最多 1 个，bin 不限；至少要有 1 个 target。

```text
myapp/
├── Cargo.toml
└── src/
    ├── main.rs      → bin
    ├── lib.rs       → lib
    └── bin/
        └── tool.rs  → bin
```

完整目录见 [[项目文件结构]]。

- 只有 `main.rs`：1 bin
- 加 `lib.rs`：1 bin + 1 lib
- `src/bin/` 每个文件或子目录：再多 1 bin

bin 的位置自动发现，也可以用 `[[bin]]` 指定；`autobins = false` 关掉自动发现。

## 入口文件

每个 crate 只有一个 crate root：

| 产物 | 入口 |
|---|---|
| 默认 bin | `src/main.rs` |
| 其他 bin | `src/bin/*.rs`、`src/bin/*/main.rs` |
| lib | `src/lib.rs` |
| 测试、示例、基准 | `tests/`、`examples/`、`benches/` 下每个文件 |
| 构建脚本 | `build.rs` |

测试、示例、基准、`build.rs` 是附属 crate，不进正式产物。

改路径或名字在 `Cargo.toml` 里写 `[[bin]]`、`[lib]`。workspace 的每个成员 package 各有自己的入口。

`main.rs` 和 `lib.rs` 同时存在时各编各的：bin 可以直接用同包 lib；只有 `main.rs` 时 `tests/` 链接不到代码。

## 依赖的 crate

`[dependencies]` 里的包也是 crate，但不算项目组成：

| | 自己的 crate | 依赖的 crate |
|---|---|---|
| 来源 | target 或 workspace 成员 | `[dependencies]` |
| 源码 | 自己的仓库 | registry、vendor 或 git |
| 算项目组成 | 算 | 不算 |

## 容易混

- 简单项目 1:1（只有 `lib.rs`），日常混着说
- crates.io 叫 crate，`cargo publish` 发的是 package
- 依赖只能链接 lib crate
- `crate::` 指当前 crate，不是 package 名
- package 名和 crate 名可以不同
- `use serde::...` 的 `serde` 是 crate 名

相关：[[项目文件结构]]、[[cargo 与 rustc 的编译流程]]、[[rustc codegen 后端选择]]、[[clang 与 rustc 编译开关对照]]

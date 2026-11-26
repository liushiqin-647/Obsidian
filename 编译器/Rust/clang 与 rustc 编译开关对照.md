clang driver 接受 `-f` / `-m` / `-W`，LLVM 层参数通过 `-mllvm` 透传。rustc 也有自己的 driver，但它接受 `-C`（codegen 选项）和 `-Z`（unstable，需 nightly），LLVM 层参数通过 `-C llvm-args=` 透传。

## 为什么选项前缀不同

编译器是分层的：driver 在最外层，`-f` / `-m` 这类选项由它自己消费，LLVM 并不认识 `-fno-plt`。`-mllvm` 是 clang driver 提供的透传前缀——"这个参数我不解释，直接交给 LLVM"。

```text
clang -O2 -flto=thin -fno-plt -mcpu=hip12 -mllvm -inline-threshold=1050
  ├─ driver 层：解析 -O2 / -flto / -fno-plt，自己消费
  ├─ -mcpu=hip12 → 翻译成 cc1 的 -target-cpu hip12
  ├─ clang 前端：源码 → LLVM IR
  └─ LLVM 中端/后端：IR → 优化 → 机器码
       ↑ -mllvm 是 driver 前缀，剥掉后 LLVM 只认裸参数 -inline-threshold=1050
```

rustc 同样有自己的 driver，所以不认 `-mllvm`；它用 `-C` 做 codegen 配置，透传给 LLVM 的口子是 `-C llvm-args=`。两者结构相同，只是前缀不同。

```text
rustc -C opt-level=2 -C target-cpu=hip12 -C llvm-args=-inline-threshold=1050
  ├─ rustc driver：-C 是它的 codegen 配置前缀
  ├─ rustc 前端：源码 → MIR
  └─ codegen 后端（默认 LLVM）→ LLVM IR → LLVM 中端/后端
       ↑ -C llvm-args= 是 driver 前缀，剥掉后 LLVM 只认裸参数 -inline-threshold=1050
```

## 常见开关对照

| 目的      | clang                           | rustc                                                  |
| ------- | ------------------------------- | ------------------------------------------------------ |
| 指定 CPU  | `-mcpu=hip12`                   | `-C target-cpu=hip12`                                  |
| 打开架构特性  | `-march=armv9.2-a+sve`          | `-C target-feature=+sve`                               |
| 内联阈值    | `-mllvm -inline-threshold=1050` | `-C llvm-args=-inline-threshold=1050`                  |
| LTO     | `-flto=thin`                    | `-C lto=thin`，或 Cargo `[profile.release] lto = "thin"` |
| 链接器     | `-fuse-ld=lld`                  | `-C linker=rust-lld` 或 `-C link-arg=-fuse-ld=lld`      |
| 关闭 PLT  | `-fno-plt`                      | `-C plt=no`（较新版本）                                      |
| 符号可见性   | `-fvisibility=hidden`           | Rust 默认隐藏符号，导出靠 `#[no_mangle] extern "C"`              |
| 跨语言 LTO | `-flto=thin` + clang            | `-C linker-plugin-lto -C linker=clang`                 |
| 优化级别    | `-O2`                           | `-C opt-level=2` 或 Cargo `opt-level = 2`               |

## 虚表优化对应关系（Rust 1.99.0）

| clang 参数 | Rust 1.99.0 里的对应物 | 状态 |
|---|---|---|
| `-fwhole-program-vtables` | `-Zvirtual-function-elimination` + `-Clto` | **可用但 unstable**：只在 nightly 下有效；必须同时开 `-Clto`，否则 rustc 报错。语义更接近 LLVM VFE（裁掉没人调用的虚表函数），不完全等于 clang 的 whole-program-vtables。 |

用法示例：

```bash
RUSTFLAGS="-Zvirtual-function-elimination -Clto" cargo +nightly build --release
```

走 Cargo 时用 `RUSTFLAGS` 让所有 crate 都带上，而不是只给最终 target；这与 LTO 需要全程序视野一致。依据：[Rust Unstable Book: virtual_function_elimination](https://doc.rust-lang.org/beta/unstable-book/compiler-flags/virtual-function-elimination.html)。

## rustc 加开关的几种位置

| 方式                   | 作用范围          | 写法                                               |
| -------------------- | ------------- | ------------------------------------------------ |
| 命令行                  | 单次编译          | `rustc -C opt-level=3 ...`                       |
| Cargo 仅目标 crate      | 不加到依赖         | `cargo rustc --release -- -C target-cpu=hip12`   |
| `RUSTFLAGS`          | 所有 crate（含依赖） | `RUSTFLAGS="-C target-cpu=hip12" cargo build`    |
| `.cargo/config.toml` | 项目级           | `[build] rustflags = ["-C", "target-cpu=hip12"]` |
| `Cargo.toml` profile | 项目级           | `[profile.release] lto = "thin"`                 |

## 开关从 cargo 怎么到 rustc

Cargo 不解析 `-C`，它只把开关**拼进 rustc 命令行**；`-C` 的含义仍由 rustc driver 解释。

```mermaid
flowchart LR
    A["Cargo.toml profile<br/>lto = thin"] -->|Cargo 翻译成 -C lto=thin| R["rustc 命令行"]
    B["RUSTFLAGS / build.rustflags"] -->|追加到所有 rustc 调用| R
    C["cargo rustc --lib -- -C ..."] -->|只追加到选中的 target| R
    R --> D["rustc --crate-name ... -C ... src/lib.rs"]
```

| 来源 | 谁处理 | 落到哪次 rustc |
|---|---|---|
| `Cargo.toml` profile | Cargo 翻译成 `-C` | 该 profile 下的所有 crate |
| `RUSTFLAGS`、`.cargo/config.toml [build] rustflags` | Cargo | 所有 rustc 调用（含依赖） |
| `cargo rustc -- <args>` | Cargo | 只给选中的最终 target，不给依赖 |
| 直接 `rustc -C ...` | rustc | 这一次编译 |

Cargo 还会自己加 `--crate-name`、`--extern`、`-L` 等参数；你给的开关只是**追加**在后面。用 `cargo build -v` 能看到拼出来的完整命令（依据：[Cargo Book: cargo rustc](https://doc.rust-lang.org/cargo/commands/cargo-rustc.html)）。

## 关键差异

- **没有 `-mllvm`**：LLVM 参数一律写进 `-C llvm-args=`；多个参数用引号包起来空格分隔，例如 `RUSTFLAGS="-C llvm-args='-inline-threshold=1050 -profile-summary-cutoff-hot=999990'" cargo build`。
- **`-Z` 是 unstable**：只在 nightly 有效（如 `-Z codegen-backend=cranelift`），稳定版只能用 `-C`。
- **`RUSTFLAGS` 影响所有 crate**：改动会导致依赖全部重编译，增量缓存失效；只调自己 crate 时用 `cargo rustc --`。
- **LTO 靠 rlib 带 bitcode**：rlib 默认带；`-C linker-plugin-lto` 才能和 C/C++ 跨语言 LTO，见 [[LTO]]。
- **选项名以版本为准**：用 `rustc -C help`、`rustc -Z help`（nightly）确认你的工具链支持哪些。

## 验证

```bash
rustc -C help                      # 列出可用 -C 选项
rustc -Z help                      # nightly 的 unstable 选项
cargo build -v                     # 看 rustc 实际收到的参数
readelf -S target/release/deps/xxx.o | grep llvm.lto   # 确认 bitcode 参与 LTO
```

相关：[[rustc codegen 后端选择]]、[[编译选项速查]]、[[LTO]]、[[前端 vs 后端]]。

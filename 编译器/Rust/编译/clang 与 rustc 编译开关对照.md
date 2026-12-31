两家编译器都是"driver + 前端 + LLVM"三层，开关的差别只在每层叫什么名字。clang 用 `-f` / `-m` / `-W`，rustc 用 `-C` / `-Z`；要穿过 driver 摸到 LLVM，clang 是 `-mllvm`，rustc 是 `-C llvm-args=`。后端怎么选见 [[rustc codegen 后端选择]]。

## 分层与前缀

```mermaid
graph LR
  S[命令行] --> D[driver]
  D -->|driver 自己解释| F[前端]
  D -->|透传 LLVM| L[LLVM 中后端]
  F -->|源码 → IR / MIR| L
  L --> O[机器码]
```

```text
clang -O2 -mcpu=hip12 -mllvm -inline-threshold=1050 main.c
rustc -C opt-level=2 -C target-cpu=hip12 -C llvm-args=-inline-threshold=1050 main.rs
```

| 层 | 谁消费 | clang | rustc |
|---|---|---|---|
| driver | 编译器自己 | `-O` `-f` `-m` `-W` `-std=` | `-C` `-Z` `--edition` `--cfg` |
| 透传 LLVM | 剥掉前缀后交给 LLVM | `-mllvm X` | `-C llvm-args=X` |
| 链接 | 链接器或链接驱动 | `-fuse-ld=` `-Wl,` | `-C linker=` `-C link-arg=` |

`-fno-plt` 这种参数 LLVM 根本不认识，是 driver 自己翻译掉的，所以必须有个"不解释、直接转交"的口子。clang 的 `-mcpu` 也是一样：driver 先把它翻成 cc1 的 `-target-cpu`，不是原样丢给 LLVM。

## 常见开关对照

| 目的 | clang | rustc |
|---|---|---|
| 指定 CPU | `-mcpu=hip12` | `-C target-cpu=hip12` |
| 打开架构特性 | `-march=armv9.2-a+sve` | `-C target-feature=+sve` |
| 优化级别 | `-O2` | `-C opt-level=2` |
| LTO | `-flto=thin` | `-C lto=thin` |
| 跨语言 LTO | `-flto=thin` + clang 链接 | `-C linker-plugin-lto` + `-C linker=clang` |
| 链接器 | `-fuse-ld=lld` | `-C link-arg=-fuse-ld=lld`，或 `-C linker=lld` |
| 内联阈值 | `-mllvm -inline-threshold=1050` | `-C llvm-args=-inline-threshold=1050` |
| 关闭 PLT | `-fno-plt` | `-Z plt=no`（nightly；x86_64 全 RELRO 时默认已关） |
| 符号可见性 | `-fvisibility=hidden` | 默认就隐藏，导出靠 `#[no_mangle] pub extern "C"` |

`-C lto`、`-C opt-level` 这类也可以写进 `Cargo.toml` 的 profile，效果一样，见 [[编译器/优化/LTO]] 和 [[编译选项速查]]。

## 虚表优化

| clang | rustc（nightly） | 状态 |
|---|---|---|
| `-fwhole-program-vtables` | `-Z virtual-function-elimination -C lto` | 可用但 unstable，必须同时开 LTO |

语义比 clang 窄：只裁掉没人调用的虚表函数，不是整个 whole-program-vtables。用法：

```bash
RUSTFLAGS="-Zvirtual-function-elimination -Clto" cargo +nightly build --release
```

要放 `RUSTFLAGS` 而不是 `cargo rustc --`，因为 LTO 需要全程序视野，只给最终 crate 加没用。

## 开关从哪进 rustc

Cargo 不解释 `-C`，只负责把它拼到 rustc 命令行里，含义仍由 rustc 的 driver 定。

| 写法 | 作用范围 |
|---|---|
| `Cargo.toml` 的 `[profile.release]` | 该 profile 下的所有 crate |
| `RUSTFLAGS`、`[build] rustflags` | 所有 rustc 调用，含依赖 |
| `cargo rustc -- -C ...` | 只给选中的那个 target |
| 直接 `rustc -C ...` | 这一次编译 |

`cargo build -v` 能看到最终拼出来的命令：前面是 cargo 自己加的 `--crate-name`、`--extern`、`-L`，你的开关追加在后面。

## 关键差异

| 差异 | 说明 |
|---|---|
| 没有 `-mllvm` | LLVM 参数一律走 `-C llvm-args=`，多个参数用引号包住、空格分隔 |
| `-Z` 只在 nightly | stable 上只有 `-C`，`-Z` 会直接报错 |
| `RUSTFLAGS` 影响依赖 | 改动会让全部依赖重编译，增量缓存失效；只调自己时用 `cargo rustc --` |
| LTO 靠 rlib 里的 bitcode | 默认就带；跨语言要额外的 `-C linker-plugin-lto` |
| 选项名随版本变 | 以 `rustc -C help`、`rustc -Z help` 的输出为准 |

## 验证

```bash
rustc -C help                      # 列出可用 -C 选项
rustc -Z help                      # nightly 的 unstable 选项
cargo build -v                     # 看 rustc 实际收到的参数
readelf -S target/release/deps/xxx.o | grep llvm.lto   # 确认 bitcode 参与 LTO
```

相关：[[rustc codegen 后端选择]]、[[编译选项速查]]、[[编译器/优化/LTO]]、[[前端 vs 后端]]

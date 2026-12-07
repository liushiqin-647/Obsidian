rustc 是 Rust 写的，想编它得先有一个 rustc。于是构建分成几轮，每轮产出"编译器 + 标准库"一整套，这套东西就叫一个 stage。构建系统在 `src/bootstrap`，入口是 `./x`（Windows 上是 `x.ps1`）。

## 为什么不能一步到位

最初的 rustc 用 OCaml 写，早已废弃；现在唯一的办法是拿"稍旧一点的 rustc"编"新一点的 rustc"。所以每次构建先下载当前 beta 作为起点，再一轮轮往上叠。

## 四个 stage

| stage | 编译器从哪来 | 标准库从哪来 | 用途 |
|---|---|---|---|
| 0 | 下载的 beta，本身不编 | 下载的 beta std | 只当工具用 |
| 1 | 用 stage0 编 rustc 源码 | 用 stage1 编 std 源码 | 日常开发 |
| 2 | 用 stage1 编 rustc 源码 | 用 stage2 编 std 源码 | 发布 |
| 3 | 同 stage2 | 用 stage2 重编 std，与上一次比对 | 可选，验证可复现 |

规律是：**stage N 的编译器由 stage N-1 编出，stage N 的 std 由 stage N 编出。**

```text
下载：stage0 compiler + stage0 std
     │ ① 编 rustc 源码
     ▼
stage1 compiler
     │ ② 编 std 源码 ──▶ stage1 std
     │ ③ 用自己 + stage1 std 再编一遍 rustc
     ▼
stage2 compiler
```

stage0 的 std 现在直接下载 beta 的预编译版；更早的流程是拿 stage0 从树里编一份，那时 std 需要靠 `cfg(bootstrap)` 同时兼容两个编译器版本。

## 为什么 stage1 不能发布

stage1 的二进制是 stage0 编出来的，问题有两层：

- **ABI 可能不匹配**：stage0 生成的代码和新编译器生成的不一致，动态库、`rustc_private` 工具、测试都容易出问题
- **可能继承旧编译器的 bug**：新代码交给旧编译器编，旧编译器的 codegen 缺陷会带进来

stage2 才是"新编译器编新编译器"，自举闭环。stage3 是可选的最后一道校验：如果 stage2 重编出的 std 和上一轮逐字节相同，说明编译器输出稳定。

`proc-macro` 是例外——它通过 C FFI 桥 `proc_macro::bridge` 传递，所以 stage1 上也能正常用。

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

`stageN/` 是拼好的成品（编译器 + 库），`stageN-std/`、`stageN-rustc/` 是编到一半的零件，最后硬链接进成品目录。

## 命令

```bash
./x build --stage 1              # 改编译器时的常用命令
./x build --stage 1 library/std  # 只编标准库
./x dist --stage 2               # 发布构建
```

`--stage N` 的意思是"用 stage N 的编译器来编"，所以 `./x build --stage 0 rustc` 产出的其实是 stage1 rustc——差一位，第一次用容易懵。

默认值不用记太死：`check`、`clippy`、`doc`、`build`、`test` 默认 stage1，`dist`、`install`、`bench` 默认 stage2。配置写在 `bootstrap.toml`（旧名 `config.toml`）。

## 容易混

- **stage0 是 beta，不是 stable**：编译器源码会用当轮 beta 才有的特性，版本号和校验和钉在 bootstrap 的配置里
- **rustup 装的就是别人编好的 stage2**，本地根本没有 `stageN/` 这些目录
- **`cargo build` 自己的项目只有一次 rustc 调用**，不存在 stage；看到 stage 字样，说明在编 rustc 本身
- **stage 既是轮次也是目录名**，日志里的 `stage1 compiler artifacts` 指那套编译器，不是你的 crate
- **`cfg(bootstrap)`**：源码里的开关，用来标记"这段正在被旧编译器编"，改标准库时常见

相关：[[编译期 vs 运行时]]、[[cargo 与 rustc 的编译流程]]、[[package 和 crate]]

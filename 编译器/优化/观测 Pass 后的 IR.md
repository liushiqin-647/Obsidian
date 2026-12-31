# 观测 Pass 后的 IR

> [!info] 这篇的定位
> 命令手册：怎么把 pipeline 打印出来、怎么定位“谁改了 IR”。pipeline 本身是什么、三条 pipeline 怎么分、`-O` 三档差在哪，见 [[Pass pipeline]]。
>
> `-mllvm -print-after-all` 让 LLVM 在每个 pass 执行后把 IR 打到 **stderr**。它不写进 `-o` 产物；终端里能直接看到，但要保存/检索就得把 stderr 重定向到文件。

## 怎么拿到打印结果

```bash
# 直接运行：IR 会刷在终端里（因为 stderr 默认连着终端），可执行文件仍正常生成
clang -O2 -mllvm -print-after-all hello.c -o hello

# 保存到文件：把 stderr 重定向出去（> 只抓 stdout，抓不到 IR）
clang -O2 -mllvm -print-after-all hello.c -o hello 2> passes.log

# 同时看终端和存文件（Git Bash / Linux）
clang -O2 -mllvm -print-after-all hello.c -o hello 2>&1 | tee passes.log
```

- Windows PowerShell 的 `2>` 可能按 UTF-16/系统编码写文件；乱码时用 `cmd /c "clang ... 2> passes.log"` 或 Git Bash。
- 较新的 LLVM 可直接落盘成多个文件：`-mllvm -ir-dump-directory=ir_dump`（目录自动创建）。

## 打印的是哪条 pipeline

`-print-after-all` 打印的是**这次调用实际跑到的 pass**，内容取决于你在编译还是链接：

| 命令 | 打印了什么 |
|---|---|
| `clang -O2 -c hello.c` | 中端 pipeline，也就是本篇讲的那条 |
| `clang -O2 -flto=thin ... -o app` | 编译期那条中端 pipeline；链接期那条 LTO pipeline 要 `-Wl,-mllvm,-print-after-all`，见 [[编译器/优化/LTO]] |
| `opt -passes='default<O2>'` | 只有中端 pipeline，最干净 |

后端 codegen 的机器指令（MIR）另有开关：`llc -print-machineinstrs`。

## 命令要点

```bash
clang -O2 -mllvm -print-after-all -mllvm -filter-print-funcs=foo hello.c -o hello 2> passes.log
```

| 片段 | 含义 |
|---|---|
| `-O2` | 跑 O2 pipeline；`-O0` 下函数带 `optnone`，几乎看不到优化 pass |
| `-mllvm <arg>` | 把 LLVM 选项交给 cc1；**每个 LLVM 参数都要单独写一次 `-mllvm`** |
| `-print-after-all` | 每个 pass 后打印（也可写 `--print-after-all`） |
| `-filter-print-funcs=foo` | 只看 `foo`；C++ 要用 mangled 名（`llvm-nm`/`nm` 查） |
| `2> passes.log` | 把 IR 从 stderr 落到文件 |

## 怎么凭借 IR 看问题

核心思路：**先缩到“哪一个 pass 把 IR 变坏了”，再对比它前后的 IR**，不要从头读整份 dump。

### 1. 先定位“谁改了”

```bash
clang -O2 -mllvm -print-changed -mllvm -filter-print-funcs=foo hello.c -o hello 2> changed.log
```

在 `changed.log` 里搜 `*** IR Dump After`。看到异常变化的第一条，就是嫌疑 pass。

### 2. 再看这个 pass 的前后

```bash
clang -O2 \
  -mllvm -print-before=instcombine \
  -mllvm -print-after=instcombine \
  -mllvm -filter-print-funcs=foo \
  hello.c -o hello 2> around.log
```

`-print-before/after` 用的是**小写 pass 名**（如 `instcombine`），不是 banner 里的类名（`InstCombinePass`）。

### 3. 对照 IR 时重点看什么

| 你怀疑的问题 | 在 IR 里看什么 |
|---|---|
| 没内联 | `call @bar` 还在不在；内联后调用消失、被调函数体被展开进来 |
| 没向量化 | 循环体还是标量 `load/add/store`，还是变成 `<4 x float>` 这类向量类型 |
| 常量没折叠 | `add i32 %x, 0` / 可算出的表达式是否变成常量 |
| 分支没消掉 | `br i1 %cond` 是否被简化成无条件 `br` 或直接 `ret` |
| 死代码没删 | 无副作用且结果无人用的指令/基本块是否还在 |
| 别名/优化被挡住 | 是否有多余的 `load/store`、`bitcast`，或本可消除的内存往返 |
| 循环没优化 | 循环前置（LICM）没发生、归纳变量没简化、回边还很“原始” |

> [!tip] 实用技巧
> - 只关心最终结果：`clang -O2 -S -emit-llvm hello.c -o hello.ll`。
> - 看不懂 pass 名：先 `-print-changed` 拿到嫌疑 pass，再去 [LLVM Passes 文档](https://llvm.org/docs/Passes.html) 查它做什么。
> - 需要整个模块（看跨函数/全局变量）：加 `-mllvm -print-module-scope`（会变大，且会绕过函数过滤）。

### 4. 用 opt 做最小复现

已有 `.ll` 时可绕开 clang driver：

```bash
# -O0 产物带 optnone，先去掉
clang -O0 -Xclang -disable-O0-optnone -S -emit-llvm hello.c -o hello.ll
opt -passes='default<O2>' -print-changed hello.ll -disable-output 2> changed.log
```

`opt` 不需要 `-mllvm`；它更适合最小复现和对比 LLVM 版本。

## 常用参数（够用版）

| 目的 | 参数 |
|---|---|
| 只看某函数 | `-mllvm -filter-print-funcs=foo` |
| 只看 IR 变化 | `-mllvm -print-changed`（最安静：`-print-changed=quiet`） |
| 只看某个 pass | `-mllvm -print-before=<pass> -mllvm -print-after=<pass>` |
| 限定 print-changed 的 pass | `-mllvm -filter-passes=instcombine,gvn`（只对 `-print-changed` 生效） |
| 看整个模块 | `-mllvm -print-module-scope` |
| 分文件落盘 | `-mllvm -ir-dump-directory=ir_dump` |
| 崩溃时保留现场 | `-mllvm -print-on-crash -mllvm -print-on-crash-path=crash.ll` |

## 常见坑

- **`> file` 抓不到**：IR 在 stderr，要 `2> file`。
- **`-O0` 没变化**：函数是 `optnone`；至少 `-O1`，或用 `-disable-O0-optnone` 生成 IR 再交给 `opt`。
- **参数没生效**：LLVM 参数忘了加 `-mllvm`，或多个参数只写了一个 `-mllvm`。
- **C++ 名字对不上**：`foo` 要写 mangled 名。
- **LTO 看不到链接期优化**：链接命令也要带同样的 `-mllvm`（或 `-Wl,-mllvm,...`），见 [[编译器/优化/LTO]]。
- **只想确认工具链支持哪些打印选项**：`clang -mllvm -help-hidden 2>&1 | grep print-`

## 相关笔记

- [[中间表示]]
- [[编译选项速查]]
- [[Pass pipeline]]
- [[编译器/优化/LTO]]
- [[Inline Threshold]]
- [[PGO]]
- 外部：[LLVM DebuggingLLVM](https://llvm.org/docs/DebuggingLLVM.html)
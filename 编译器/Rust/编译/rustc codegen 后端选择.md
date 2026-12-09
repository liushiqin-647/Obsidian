官方 rustc 用 LLVM 生成机器码，但**选哪个后端不是前端决定的**：driver 在读源码之前就把后端定好了，前端只负责产出 MIR，然后交给 `CodegenBackend` trait。LLVM 是不是存在，前端一概不知道。

## 前端止步于 MIR

```mermaid
graph LR
  D[driver 启动] -->|先选定后端实现| F["前端：AST → HIR → MIR"]
  F -->|CodegenBackend trait| B[后端]
  B --> M[机器码]
```

| 阶段 | 产出 | 依赖 LLVM 吗 |
|---|---|---|
| 词法、语法、宏展开 | AST | 否 |
| 名称解析、类型检查 | HIR，再做一遍带类型的 THIR | 否 |
| 借用检查、生命周期检查、MIR 优化 | MIR | 否 |
| codegen | 机器码（LLVM 后端先生成 LLVM IR） | 看后端 |

MIR 是 rustc 自己的中间表示，形状接近控制流图（CFG），借用检查和生命周期检查都在这一层做完。前端交付的就是它，之后调用哪个后端实现完全是配置问题。

## 有哪些后端

| 后端 | `-Z codegen-backend=` | 经过 LLVM IR | 说明 |
|---|---|---|---|
| `rustc_codegen_llvm` | `llvm`（默认） | 是 | 官方唯一随 stable 分发的 |
| `rustc_codegen_cranelift` | `cranelift` | 否 | MIR 直接出机器码，编译快、代码慢 |
| `rustc_codegen_gcc` | `gcc` | 否 | 借 GCC 后端，支持更多目标 |

cranelift 最能说明问题：它完全绕开 LLVM，前端照样工作。

## 怎么选

| 方式 | 写法 | 前提 |
|---|---|---|
| 默认 | 什么都不写 | 官方 rustc |
| 命令行 | `rustc -Z codegen-backend=cranelift` | nightly |
| Cargo | `cargo +nightly rustc -- -Zcodegen-backend=cranelift` | nightly |
| 指定 dylib | `-Z codegen-backend=/path/to/librustc_codegen_gcc.so` | 自己编好的后端 |

还有一层限制：后端实现得先编进 rustc 二进制（或作为 dylib 提供），否则选不了。官方发行版里只有 LLVM 后端。

## 与 libLLVM.so 的关系

| | 选后端 | 加载 LLVM |
|---|---|---|
| 谁决定 | driver 读配置 | 只有 `rustc_codegen_llvm` 会去加载 |
| 依赖什么 | 编译时有没有编进这个后端 | rustc 是动态链接还是静态链接 LLVM |
| 发生时机 | 前端跑之前 | codegen 开始时 |

官方 Linux 版 rustc 动态链接 `libLLVM.so`，构建时也可以把 LLVM 静态编进去，那样就完全不需要外部 `.so`。Cranelift 和 GCC 后端从头到尾不碰 LLVM。

验证方式：

```bash
ldd $(which rustc) | grep LLVM     # 有输出 = 动态链接
```

**结论：driver 先定"用 `rustc_codegen_llvm`"，这个实现才去调用 LLVM。** 不是发现有 `libLLVM.so` 才选 LLVM。

相关：[[中间表示]]、[[前端 vs 后端]]、[[clang 与 rustc 编译开关对照]]

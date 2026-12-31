> [!info] 一句话
> cgroup 是内核的**资源账本**：把进程按树分组，然后按组分配 CPU、内存、IO、PID 数。
> v1 是每个控制器各管一棵树，v2 把所有控制器收进**一棵树**，并统一了接口与委派规则。

## 1. 它解决什么问题

调度器眼里全是单个线程，可运维要问的是"这**一组**进程一共能用多少"。cgroup 补的就是这一层：

| 动作 | 含义 | 例子 |
|---|---|---|
| 记账 | 统计一组用了多少 | `memory.current`、`cpu.stat` |
| 限额 | 一组最多能用多少 | `memory.max`、`cpu.max` |
| 保护 | 一组至少能保留多少 | `memory.low`、`memory.min` |
| 优先级 | 争抢时谁多分一点 | `cpu.weight`、`io.weight` |

关键前提：**分配是沿树往下走的**。父节点拿到的额度，子节点只能再分，不能凭空造。所以上层设的限制，下层怎么调都突破不了。

## 2. 三个基本概念

```
cgroup（组／节点）     目录树上的一个点，例如 /sys/fs/cgroup/system.slice/nginx.service
controller（控制器）  负责一种资源的内核模块：cpu、memory、io、pids、cpuset……
hierarchy（层级）     这棵树本身，由挂载点体现
```

三者关系：

- 一个 cgroup 可以**启用若干控制器**，启用了才有对应的 `xxx.*` 文件；
- 控制器是**层级化**的：在父节点启用，就管住了整棵子树；
- 进程在树里**只有一个位置**（v1 并非如此，见第 4 节）；
- fork 出来的子进程**继承**父进程所在的 cgroup，之后可以再迁移。

注意 cgroup 树和进程树**不是一回事**：进程树是 fork 关系，cgroup 树是管理员的分配决策。一个 shell 里的两个进程完全可以在不同的 cgroup 里。

## 3. 和 namespace 的分工

这两个东西常被混为一谈，其实一个管"多少"，一个管"看见什么"：

| | cgroup | namespace |
|---|---|---|
| 回答 | 你能用多少资源 | 你能看到哪些东西 |
| 对象 | CPU、内存、IO、PID 数 | PID、挂载点、网络栈、主机名、用户、IPC、cgroup 路径 |
| 越界后果 | 被限流、被 OOM | 看不见、摸不到 |
| 典型文件 | `/sys/fs/cgroup/...` | `/proc/self/ns/...` |

容器 = namespace（视图）+ cgroup（配额）+ rootfs（文件）+ 安全策略（capability、seccomp）。少任何一样都不完整，见 [[虚拟机、容器与沙箱]]。

> [!note] cgroup 曾经就叫“进程容器”
> 2006 年这套机制的初版名字是 **process containers**，2007 年才改名 control groups——原因之一正是 "container" 已被 LXC 那套（namespace + rootfs）占用。所以“cgroup 是不是容器”这个直觉有历史根源，但两个词今天指的不是一回事。

把“cgroup 是容器”拆成三种说法：

| 说法 | 成立吗 | 原因 |
|---|---|---|
| cgroup 是“装进程的盒子” | 字面成立 | 它确实把进程按树分组、按组记账 |
| cgroup 是一个容器 | 不成立 | 没有 namespace 和 rootfs，组内进程看到的世界和外面一样 |
| cgroup 是一个 VM | 更不成立 | 没有独立内核、没有虚拟硬件，连世界切换都没有 |

判据很直接：进到这个 cgroup 的进程，`ps` 还看得见外面、`ls /` 还是宿主根、`ip addr` 还是宿主网卡——那就只是被限了资源，不是容器。反过来，容器可以完全不放限额（cgroup 只用来记账），普通服务器上一个 systemd slice 也是 cgroup 却没有容器。两者是**交叉**关系，不是包含关系。

唯一接近"cgroup 自己造出容器"的是 **cgroup namespace**（4.6+）：它把 `/proc/self/cgroup` 和 cgroupfs 的挂载点裁到子树根，让里面看不到外面的层级。但它裁的只是**路径视图**，PID、网络、挂载都没动，所以容器 runtime 拿它来隐藏宿主结构，而不是拿它当隔离手段。

### 依赖方向

有，但只有单向，而且要分清"逻辑必需"和"实践必需"：

| 依赖 | 程度 | 说明 |
|---|---|---|
| 容器 → namespace | 逻辑必需 | 没有它，进程看见的还是宿主 |
| 容器 → rootfs | 逻辑必需 | 没有它，进程还在宿主文件系统里 |
| 容器 → cgroup | 实践必需 | 不设限额也能起，但记账、冻结、整组 kill、systemd scope、K8s QoS 全建立在这上面 |
| 容器 → VM | 可选 | 云上常跑在 VM 里；microVM 是反过来用 VM 实现容器 |
| VM → cgroup | 不需要 | 但宿主用 cgroup 管 VMM 进程，guest 里另有一棵树 |
| cgroup → 任何东西 | 无 | 内核机制，挂载即用 |

看"抽掉一样会怎样"最清楚：

- 抽掉 cgroup：容器还能启动，但 `docker stats` 失效、冻结和整组 SIGKILL 没了、K8s 的 requests/limits 无处落地；
- 抽掉 namespace：剩下的只是"被限了资源的进程组"，`ps` 一眼看穿；
- 抽掉 VM：容器照跑；
- 抽掉容器：VM 照跑。

实际链路是自下而上叠的：

```
kubectl → kubelet → containerd → runc → { namespace, cgroup, pivot_root }
                                          ↑
                              systemd 建 scope（Delegate=yes）
```

所以"依赖"更多是**上层依赖下层提供的接口**，而不是机制之间互相需要：cgroup 不知道谁在用它，容器却绕不开它。版本上还有一条链：cgroup v2 的完整能力要内核 4.5+/5.x、systemd 247+、runtime 与 K8s 1.25 都跟上才齐。

## 4. v1：每个控制器一棵树

挂载点下每个目录是一棵**独立**的层级，各管各的资源：

```
/sys/fs/cgroup/
├── cpu,cpuacct/        ← 只管 CPU 份额与统计
│     └── docker/abc
├── memory/             ← 只管内存
│     └── docker/abc        （同一容器，但这是另一棵树）
├── blkio/              ← 只管块设备 IO
│     └── system.slice/sshd.service
├── pids/
├── cpuset/
├── devices/
├── freezer/
├── net_cls,net_prio/
├── perf_event/
├── hugetlb/
├── rdma/
└── systemd/            ← systemd 自己的记账树（name=systemd）
```

于是同一个进程在每棵树里都有一个位置：

```
PID 1234
├── cpu,cpuacct: /docker/abc
├── memory:      /docker/abc
├── blkio:       /                       ← 没被移进去，留在根
└── pids:        /system.slice/sshd.service
```

`/proc/1234/cgroup` 会列出多行，一行一棵树。**没有单一答案能回答"1234 属于哪个 cgroup"**，这是 v1 最根本的结构问题。

## 5. v1 的五个问题

1. **归属不唯一**：上面那张图。想表达"这一组进程"，却要维护 N 棵树里 N 份一致的路径。
2. **接口不统一**：`cpu.shares`、`memory.limit_in_bytes`、`blkio.throttle.read_bps_device`，命名、单位、默认值各写各的。
3. **控制器被割裂**：`cpu` 管份额、`cpuacct` 管统计，得同时挂两个；`blkio` 把块设备限速和页缓存回写混在一起，语义含糊。
4. **无法安全委派**：没有统一的"这棵子树归你"模型。把目录 chown 给普通用户，他既能改自己的配额，也可能影响兄弟节点，内核没有 containment 保证。
5. **挂载点爆炸 + 线程粒度缺失**：容器 runtime 要判断"该往哪几棵树写"；而 v1 只有 `tasks` 文件，线程级控制既粗糙又容易和进程级设置打架。

## 6. v2：一棵树

```
mount -t cgroup2 none /sys/fs/cgroup

/sys/fs/cgroup/                  ← 唯一一棵，文件系统类型 cgroup2fs
├── cgroup.controllers           ← 本层可用的控制器
├── cgroup.subtree_control       ← 往下启用了哪些
├── cgroup.procs                 ← 本层的进程
├── system.slice/
│     └── nginx.service/
│           ├── cgroup.procs
│           ├── cpu.weight
│           ├── cpu.max
│           ├── memory.max
│           └── memory.current
└── user.slice/
```

一个进程**只在一个位置**，`/proc/self/cgroup` 只有一行：

```
0::/user.slice/user-1000.slice/session-2.scope
```

开头那个 `0` 是 v1 残留的 hierarchy ID 字段，v2 里恒为 0。

顺带澄清命名：`cgroup2` 是**文件系统类型名**（magic `0x63677270`），`cgroup v2` 是**版本名**；v1 的挂载类型就叫 `cgroup`。日常说的 "cgroup2" 通常指的就是 v2。

接口约定也被统一了（这是 v2 最实用的部分）：

| 后缀 | 语义 | 缺省 |
|---|---|---|
| `weight` | 按比例分，仅在争抢时生效 | 100，范围 1–10000 |
| `max` | 硬上限 | `max`（不限） |
| `high` | 软上限，超过就施压 | `max` |
| `low` | 尽力保护 | 0 |
| `min` | 硬保护 | 0 |
| `stat` / `events` | 只读统计与事件 | — |

所以 `cpu.weight`、`io.weight`、`memory.max`、`memory.high` 看一眼名字就知道行为，不用逐个查文档。

## 7. v2 的三条硬规则

### 7.1 no internal process

一个 cgroup 只要在 `cgroup.subtree_control` 里给子节点启用了控制器，它自己就**不能再放进程**。

```
A  (启用了 memory)
├── 进程   ✗ 不允许
└── B
    └── 进程   ✓
```

理由很直白：否则父节点里的进程会和子节点抢同一份资源，配额就没法算了。根节点豁免。

实践含义：**先建子目录、把进程挪下去，再启用控制器**。顺序错了会得到 `EBUSY`。

### 7.2 top-down constraint

子节点能启用的控制器，必须是父节点已经启用的；父节点也不能在子节点还用着的时候关掉。

```
root:  +cpu +memory
  └── A: +memory          ← 只能启用 memory，cpu 没往下发
        └── B: (空)        ← 这里没有 memory.* 文件
```

要什么资源，得从根一路 `+` 下来。

### 7.3 委派有边界

把子树的目录和 `cgroup.procs`、`cgroup.subtree_control` 的写权限交给某个用户后，他能在里面随便建、随便分，但**挪不进也挪不出**这棵子树——迁移要求对源和目标的共同祖先也有写权限，而他只拥有这一段。

`nsdelegate` 挂载选项把 cgroup namespace 也变成委派边界，适合给容器用。

### 7.4 threaded 模式

默认所有线程同属一个 cgroup。少数场景（把同一进程的线程分到不同组）需要线程粒度，就把 `cgroup.type` 写成 `threaded`，然后用 `cgroup.threads` 搬线程。

- 支持线程模式的控制器只有 `cpu`、`cpuset`、`perf_event`、`pids`；
- 一个 threaded 子树共用一个"资源域"，域根负责记账；
- 根节点可以同时当域根和普通域，其它节点不行；
- 单向操作：变成 threaded 后回不去 domain。

## 8. 控制器对照表

| 资源 | v1 | v2 | 说明 |
|---|---|---|---|
| CPU 份额 | `cpu.shares`（默认 1024） | `cpu.weight`（默认 100） | 只在争抢时起作用 |
| CPU 上限 | `cpu.cfs_quota_us` + `cpu.cfs_period_us` | `cpu.max`（`$MAX $PERIOD`） | 超了就 throttle |
| CPU 统计 | `cpuacct.usage`、`cpuacct.stat` | `cpu.stat` | v2 合并了 cpuacct |
| 内存上限 | `memory.limit_in_bytes` | `memory.max` | 超了 OOM kill |
| 内存软限 | `memory.soft_limit_in_bytes` | `memory.high` | 近似：超了优先回收、施压，不杀 |
| 内存保护 | 无（只有 soft limit） | `memory.low` / `memory.min` | 尽力 / 硬保证 |
| swap | `memory.memsw.limit_in_bytes` | `memory.swap.max` | v2 单独算 |
| 块设备 IO | `blkio.throttle.*`、`blkio.weight` | `io.max`、`io.weight` | 按 `MAJ:MIN` 指定设备 |
| IO 延迟保护 | 无 | `io.latency` | 按目标延迟反推权重 |
| PID 数 | `pids.max` | `pids.max` | 计的是任务（线程）数 |
| CPU 亲和 | `cpuset.cpus` / `cpuset.mems` | 同名 | v2 多了分区语义 |
| 设备访问 | `devices.allow` / `devices.deny` | **无**，改用 eBPF | `BPF_CGROUP_DEVICE` |
| 网络分类 | `net_cls`、`net_prio` | **无**，改用 eBPF / tc | 不再由 cgroup 管 |
| 冻结 | `freezer.state` | `cgroup.freeze`（核心文件） | 不再是独立控制器 |
| 大页 | `hugetlb.*.limit_in_bytes` | `hugetlb.*.max` | |
| RDMA | `rdma.max` | `rdma.max` | |
| 标量资源 | 无 | `misc.*` | 给无法归类的单值资源留的口子 |

v2 里"消失"的控制器不是功能没了，而是**换实现**：危险操作交给 eBPF，由加载程序的一方负责审计，比一个开关式的 `devices.deny` 更灵活也更难配错。

## 9. 常用文件速查

**核心（`cgroup.` 前缀，所有节点都有）**

| 文件 | 作用 |
|---|---|
| `cgroup.procs` | 本层进程 PID，写入即迁移（一次一个） |
| `cgroup.threads` | 线程级版本；写线程只在同一 threaded 子树内有效 |
| `cgroup.controllers` | 本层可用的控制器 |
| `cgroup.subtree_control` | 往子节点启用的控制器，`+cpu -memory` |
| `cgroup.events` | `populated`、`frozen`，可 poll |
| `cgroup.freeze` | 写 1 冻结整棵子树 |
| `cgroup.kill` | 写 1 对整个子树发 SIGKILL（5.14+） |
| `cgroup.stat` | 子孙数量、濒死节点数 |
| `cgroup.pressure` | 关掉本层 PSI 记账（层级深时省开销） |
| `cgroup.type` | `domain` / `domain threaded` / `threaded` |

**cpu**：`cpu.weight`、`cpu.weight.nice`、`cpu.max`、`cpu.max.burst`、`cpu.stat`、`cpu.pressure`、`cpu.idle`、`cpu.uclamp.min|max`

**memory**：`memory.current`、`memory.max`、`memory.high`、`memory.low`、`memory.min`、`memory.swap.max`、`memory.stat`、`memory.events`、`memory.oom.group`、`memory.pressure`

**io**：`io.max`、`io.weight`、`io.latency`、`io.stat`、`io.pressure`

**pids**：`pids.max`、`pids.current`、`pids.events`

**cpuset**：`cpuset.cpus`、`cpuset.mems`、`cpuset.cpus.partition`（`root` / `member` / `isolated`）

## 10. 手工操作一遍

```bash
# 1. 建组
mkdir /sys/fs/cgroup/demo

# 2. 从根往下启用控制器（root 的 subtree_control 通常 systemd 已配好）
echo "+cpu +memory +pids" > /sys/fs/cgroup/cgroup.subtree_control

# 3. 设限额
echo 512M            > /sys/fs/cgroup/demo/memory.max
echo "50000 100000"  > /sys/fs/cgroup/demo/cpu.max     # 0.5 个核
echo 256             > /sys/fs/cgroup/demo/pids.max

# 4. 把当前 shell 放进去
echo $$ > /sys/fs/cgroup/demo/cgroup.procs

# 5. 验证
cat /proc/self/cgroup
cat /sys/fs/cgroup/demo/memory.current
```

两个容易踩的点：

- 第 2 步之后，`demo` 自己还能不能放进程？能——因为它没有给**下一层**启用控制器。一旦 `demo` 里也写了 `subtree_control`，它就必须先清空自己的 `cgroup.procs`。
- `cpu.max` 的单位是微秒：`50000 100000` 表示每 100ms 最多跑 50ms。写成 `0.5` 会报错。

## 11. systemd、容器、Kubernetes 怎么用它

**systemd** 把 cgroup 树直接映射成 slice/service/scope：

```
/sys/fs/cgroup/system.slice/nginx.service
/sys/fs/cgroup/user.slice/user-1000.slice/session-2.scope
```

unit 文件里的设置就是往对应文件写：

| systemd 属性 | 落到 |
|---|---|
| `CPUWeight=` | `cpu.weight` |
| `CPUQuota=` | `cpu.max` |
| `MemoryMax=` / `MemoryHigh=` | `memory.max` / `memory.high` |
| `MemoryLow=` / `MemoryMin=` | `memory.low` / `memory.min` |
| `TasksMax=` | `pids.max` |
| `IOWeight=` | `io.weight` |
| `AllowedCPUs=` | `cpuset.cpus` |
| `Delegate=yes` | 把子树交给服务自己管（容器 runtime 就要这个） |

临时跑一个受限进程：`systemd-run --scope -p MemoryMax=200M -p CPUQuota=50% ./job`

**容器 runtime**（runc/containerd）在 systemd 的 scope 下建子 cgroup，然后把 Docker 参数翻译过去：

| Docker 参数 | cgroup v2 文件 |
|---|---|
| `--memory` | `memory.max` |
| `--memory-reservation` | `memory.low` |
| `--cpus` | `cpu.max` |
| `--cpu-shares` | `cpu.weight`（需换算，量纲不同） |
| `--cpuset-cpus` | `cpuset.cpus` |
| `--pids-limit` | `pids.max` |
| `--blkio-weight` | `io.weight` |
| `--device-read-bps` | `io.max` |

**Kubernetes** 把 requests 换算成权重、limits 换算成上限：`requests.cpu` → `cpu.weight`，`limits.cpu` → `cpu.max`，`limits.memory` → `memory.max`。cgroup v2 支持在 1.25 转正。

## 12. 怎么判断系统用的是哪套

```bash
stat -fc %T /sys/fs/cgroup
# cgroup2fs → 纯 v2
# tmpfs     → v1 或 hybrid

mount | grep cgroup
cat /proc/self/cgroup          # 多行 → v1；一行 "0::/..." → v2
cat /sys/fs/cgroup/cgroup.controllers
```

hybrid 模式下 v2 挂在 `/sys/fs/cgroup/unified`，但控制器大多还被 v1 占着，`cgroup.controllers` 往往是空的——**看到 cgroup2fs 不等于真在用 v2**，得看这个文件。

切换靠内核参数：

```
systemd.unified_cgroup_hierarchy=1    # 只用 v2
systemd.unified_cgroup_hierarchy=0    # 退回 hybrid
cgroup_no_v1=all                      # 不给 v1 留控制器
```

改完要重建 initramfs 并重启。生产上不建议运行中把控制器在 v1/v2 之间搬来搬去：卸载有延迟，控制器可能一时半会不出现。

## 13. 版本与默认值的时间线

| 时间 | 事件 |
|---|---|
| 2008（2.6.24） | cgroup v1 合入，最初叫 process containers |
| 2016（4.5） | cgroup v2 首次合入，实验性 |
| 2017（4.14） | threaded 模式 |
| 2018（4.20） | PSI（`*.pressure`） |
| 2019（5.2） | `cgroup.freeze` |
| 2019–2022 | Fedora 31、Debian 11、Ubuntu 21.10、RHEL 9 陆续默认 v2 |
| 2021（5.14） | `cgroup.kill` |

## 14. 常见误解

- **cgroup = 容器？** 不是。容器是 namespace + cgroup + rootfs + 安全策略的组合，cgroup 只负责配额。
- **cgroup 能当安全边界？** 不能。它管"用多少"，不管"能碰什么"。限制内存不等于限制权限。
- **v2 是 v1 的增强开关？** 是替代。同一个控制器只能待在一套层级里，不能两边同时用。
- **设了上限立刻生效？** `cpu.max` 立刻 throttle；`memory.max` 要等分配路径压到上限；`weight` 只在有竞争时才体现，空闲时谁都能跑满。
- **迁移进程会带着内存走？** 不会。内存、页表这些有状态资源留在原 cgroup 记账，这也是文档里"organize once and control"的原因：**按结构分一次，之后只调参数**。
- **树越深越好？** 越深，统计与 PSI 的开销越大。层级深又不需要每层压力数据时，用 `cgroup.pressure=0` 关掉中间层。
- **v2 少了 devices 就是功能退化？** eBPF 版本能表达"按路径放行"这类规则，只是需要自己写程序，门槛高了。

## 15. 相关

- [[虚拟机、容器与沙箱]]：容器那堵墙由哪些部分组成，cgroup 只占其中一块
- [[rootfs]]：容器的另一半，文件系统视角
- [[CPU 工作模式]]：CPU 份额最终落到调度器上是什么样

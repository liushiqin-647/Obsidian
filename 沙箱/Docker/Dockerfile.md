> [!info] 一句话
> Dockerfile 是构建镜像的脚本：一行一条指令，一条指令产出一层，层会被缓存复用。

## 一个最小的例子

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["python", "app.py"]
```

`docker build -t myapp .` 把它变成镜像，`docker run -p 8000:8000 myapp` 跑起来。

## 常用指令

| 指令 | 作用 | 备注 |
|---|---|---|
| `FROM` | 指定基础镜像 | 必须是第一条（`ARG` 可放它前面） |
| `RUN` | 构建时执行命令，产生新层 | 装依赖、编译都在这 |
| `COPY` | 从构建上下文复制文件进镜像 | 首选 |
| `ADD` | COPY 的超集，还能解压 tar、拉 URL | 容易埋坑，一般不用 |
| `WORKDIR` | 设置工作目录 | 不存在会自动创建，影响后续所有指令 |
| `ENV` | 设置环境变量 | 构建和运行时都可见 |
| `ARG` | 构建参数 | 只在构建时可见，`--build-arg` 传入 |
| `EXPOSE` | 声明端口 | 纯文档，不会真的发布端口 |
| `CMD` | 容器启动的默认命令 | 会被 `docker run` 的参数覆盖 |
| `ENTRYPOINT` | 容器的固定入口 | `docker run` 的参数追加在它后面 |
| `USER` | 切换运行用户 | 生产镜像应当非 root |
| `VOLUME` | 声明匿名卷挂载点 | |
| `HEALTHCHECK` | 健康检查命令 | |
| `LABEL` | 元数据 | 作者、版本等 |

## 分层与缓存

每条 `RUN`、`COPY`、`ADD` 都是一层。构建时 Docker 逐层比对缓存，命中就直接复用：

- `RUN`：看命令字符串是否完全相同
- `COPY` / `ADD`：还看被复制文件的校验和，文件改了就失效
- 基础镜像换了（`FROM` 的 tag 指向新镜像），后面全部失效

**所以顺序很重要**：容易变的东西放后面。

```dockerfile
COPY requirements.txt .          # 依赖清单不常变
RUN pip install -r requirements.txt
COPY . .                         # 源码常变，放最后
```

反过来写（先 `COPY . .` 再装依赖），改一行代码就会重装一遍依赖。

构建参数 `--no-cache` 可以强制不用缓存；BuildKit 下还能用 `RUN --mount=type=cache` 挂载包管理器缓存目录。

## CMD 与 ENTRYPOINT

| | `CMD` | `ENTRYPOINT` |
|---|---|---|
| 定位 | 默认命令，可被整体替换 | 固定入口，参数追加 |
| `docker run img bash` | 执行 `bash`，CMD 被丢弃 | 执行 `<entrypoint> bash` |

两者可以配合：

```dockerfile
ENTRYPOINT ["python", "app.py"]
CMD ["--port", "8000"]
```

`docker run img --port 9000` 只替换 CMD 部分。

写法上有两种形式，**优先用 exec 形式**（JSON 数组）：

```dockerfile
CMD ["python", "app.py"]     # exec 形式：python 直接是 PID 1，能收信号
CMD python app.py            # shell 形式：实际是 /bin/sh -c "python app.py"，信号到不了
```

shell 形式下容器收到 `SIGTERM` 时，进程可能来不及优雅退出，最后被 `SIGKILL` 杀掉。

## ARG 与 ENV

| | `ARG` | `ENV` |
|---|---|---|
| 生效范围 | 只在构建时 | 构建时和运行时 |
| 传值方式 | `docker build --build-arg X=1` | 写死在镜像里，或 `docker run -e` 覆盖 |
| 默认值 | `ARG X=1` | `ENV X=1` |

`ARG` 的值不会留在最终镜像的环境变量里，适合放版本号、代理地址这类构建期参数。

## 多阶段构建

编译型语言用两段：第一段编译，第二段只拷产物。

```dockerfile
FROM rust:1.83 AS build
WORKDIR /src
COPY Cargo.toml Cargo.lock ./
RUN cargo fetch
COPY . .
RUN cargo build --release

FROM debian:bookworm-slim
COPY --from=build /src/target/release/myapp /usr/local/bin/myapp
USER nobody
CMD ["myapp"]
```

最终镜像里没有编译器、没有源码、没有中间产物，体积能小一个数量级。

## 构建上下文与 .dockerignore

`docker build .` 会把当前目录整个发给构建器。源码里有 `target/`、`node_modules/`、`.git/` 时，传输和缓存都会变慢。加 `.dockerignore`：

```text
target/
node_modules/
.git/
*.log
```

## 常见错误

| 写法 | 问题 | 改法 |
|---|---|---|
| `RUN apt-get update` 和 `RUN apt-get install` 分两行 | 上层缓存了旧索引，装包失败 | 合并成一条，并删掉 `/var/lib/apt/lists/*` |
| 先 `COPY . .` 再装依赖 | 改任何文件都重装依赖 | 先 COPY 依赖清单 |
| `FROM ubuntu:latest` | 构建结果不可复现 | 固定版本或 digest |
| 默认 root 运行 | 容器逃逸后权限过大 | 加 `USER` |
| `RUN cd /app` | 只对这一条指令有效 | 用 `WORKDIR` |
| 用 `ADD` 拷普通文件 | 行为不直观，还可能意外解压 | 用 `COPY` |

合并安装与清理的写法：

```dockerfile
RUN apt-get update && apt-get install -y --no-install-recommends \
        curl ca-certificates \
    && rm -rf /var/lib/apt/lists/*
```

## 相关笔记

- [[虚拟机、容器与沙箱]]：容器隔离的原理，Dockerfile 只是造镜像的那一层
- [[rootfs]]：镜像解压后落在文件系统里的样子

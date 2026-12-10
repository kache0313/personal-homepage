# 个人主页 Docker 部署实践

## 项目简介

这是我的个人主页项目，用于学习 Git、GitHub、Docker 和 Docker Compose。

## 页面内容

页面包含我的个人简介、专业和爱好。

## 当前运行方式

目前可以直接使用浏览器打开 `index.html` 查看页面。

Docker 运行方式将在后续学习和实践中补充。
## Docker 单容器运行

### 构建镜像

```bash
docker build -t personal-homepage:1.0 .
### 修改页面后的更新方式

`COPY` 指令在构建镜像时把 `index.html` 写入镜像。修改本地页面后，旧镜像和旧容器中的文件不会自动变化，因此只重启容器没有作用。

更新页面需要重新构建镜像，并使用新镜像重新创建容器：

```bash
docker build -t personal-homepage:1.0 .
docker stop personal-homepage-web
docker rm personal-homepage-web
docker run -d --name personal-homepage-web -p 12312:80 personal-homepage:1.0
### ENV 环境变量

Dockerfile 中的 `ENV` 用于设置镜像内的默认环境变量，格式如下：

```dockerfile
ENV 变量名=变量值
```

运行容器时，也可以使用 `-e` 临时指定或覆盖环境变量：

```bash
docker run -e COURSE=engineering nginx:1.27-alpine
```

环境变量常用于配置运行环境、服务地址和功能开关。本项目只是提供固定的静态 HTML 页面，暂时不需要设置环境变量。密码和令牌等敏感信息不应直接写入 Dockerfile。
## 镜像选择说明

本项目选择 Docker Hub 作为镜像仓库，使用 Docker 官方镜像命名空间下的 `library/nginx:1.27-alpine`。官方 nginx 镜像来源明确、文档完整、使用广泛，适合部署简单的静态网页。

我选择固定标签 `1.27-alpine`，而不使用 `latest`。`latest` 指向的具体版本可能随着官方更新而变化，不同时间构建可能得到不同结果；固定版本更容易保证构建过程可以复现。`alpine` 表示镜像基于轻量级的 Alpine Linux，通常体积较小，适合本项目。

镜像标签中的 `slim` 通常表示某个 Linux 发行版的精简版本；`bookworm` 表示基于 Debian 12。它们通常拥有比 Alpine 更完整的软件生态和兼容性，但镜像体积也可能更大。

`library/nginx` 是 Docker Official Image 使用的官方命名空间；`bitnami/nginx` 由 Bitnami 维护。它们的维护方、目录结构、默认用户、配置方式和安全策略可能不同，因此不能直接假设两者的使用方式完全相同。本项目使用 `library/nginx`，网页文件放在默认目录 `/usr/share/nginx/html`。
## Docker Compose 双容器部署

本项目使用 Docker Compose 管理两个服务：

- `web`：运行个人主页。
- `proxy`：作为反向代理，接收浏览器请求并转发给 web。

启动服务：

```bash
docker compose up -d --build
```

查看服务状态：

```bash
docker compose ps
```

停止并删除 Compose 创建的容器和网络：

```bash
docker compose down
```

浏览器访问：

```text
http://localhost:12312
```

请求路径如下：

```text
浏览器 → localhost:12312 → proxy:80 → web:80 → index.html
```

### Compose 的作用

Docker Compose 使用一个 YAML 文件统一定义和管理多个相互协作的容器。与分别执行多个 `docker run` 命令相比，Compose 可以集中记录服务、镜像、构建方式、端口、挂载目录和依赖关系，使整套环境更容易启动、停止和复现。

### 服务与端口

`compose.yaml` 定义了 `web` 和 `proxy` 两个服务。只有 `proxy` 需要通过 `12312:80` 向宿主机发布端口，因为浏览器只访问 proxy。`web` 只接收 proxy 从 Compose 内部网络发来的请求，因此不需要向宿主机发布端口。

### 服务名与容器通信

Compose 默认会为项目创建一个内部网络，并把两个服务连接到该网络。Docker 内置 DNS 可以把服务名 `web` 解析为 web 容器的 IP 地址，因此代理配置可以使用：

```nginx
proxy_pass http://web:80;
```

容器的 IP 地址可能发生变化，所以应使用稳定的服务名，而不是写死 IP 地址。

### depends_on 的限制

`depends_on` 可以控制容器的启动顺序，使 Compose 先启动 `web`，再启动 `proxy`。但是它只保证容器启动，不保证 web 中的程序已经准备好接收请求。需要严格判断服务是否就绪时，应配置 `healthcheck`，并根据健康状态管理依赖。
## 运行截图

![通过 Docker Compose 访问个人主页](screenshots/homepage.png)
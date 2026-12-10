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

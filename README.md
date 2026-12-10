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
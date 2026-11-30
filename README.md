# Cannery for TerraMaster TOS

Cannery  是面向 TerraMaster TOS 的应用说明与部署文档。

## 应用简介

Cannery 是一个可在自有 NAS 上运行的容器应用。

- 上游项目：https://cannery.app
- Docker 镜像：shibaobun/cannery:1.5.7
- 项目仓库：https://github.com/waskevin/tnas-app-cannery

## 双架构支持

本项目按双架构准备，目标平台为：

- linux/amd64（x86_64）
- linux/arm64（aarch64）

镜像版本固定为 1.5.7，不使用 latest。发布前应分别在 amd64 与 arm64 节点完成镜像拉取和启动检查。

## Docker Compose 运行示例

```bash
docker compose up -d
```

Cannery 官方 Docker 部署需要 PostgreSQL，应用容器监听 4000，TOS 映射为 10120。首次访问后按页面创建管理员；默认注册策略为邀请制。

## 配置与数据

- `./pg_data` 持久化 PostgreSQL 数据。
- `./uploads` 持久化附件上传目录。
- `POSTGRES_PASSWORD`、`SECRET_KEY_BASE` 和 `HOST` 可通过环境变量覆盖；示例默认值仅用于首次本地预检，不应作为公网生产密钥。
- 不在仓库、镜像或 compose 文件中写入真实密码、令牌和私钥。

## 合规与维护

- 来源：上游项目和 Docker Hub 镜像。
- 版本：固定版本标签，变更时更新说明。
- 权限：默认不使用 privileged 和 host network。
- 许可证：以 Cannery 上游项目许可证为准。

## 相关链接

- 上游：https://cannery.app
- 镜像：https://hub.docker.com/r/shibaobun/cannery


## 仓库文件

- README.md：项目说明与双架构部署说明。
- pp-metadata.json：镜像、版本和架构元数据。
- docker-compose.yml：基础容器启动示例。

## 仓库文件说明

`README.md` 为用户说明，`docker-compose.yml` 为部署配置，`app-metadata.json` 为应用元数据；其余文件按应用实际目录提供。

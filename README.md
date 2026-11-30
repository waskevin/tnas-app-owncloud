# ownCloud for TerraMaster TOS


## 应用信息

- 上游项目：https://owncloud.org/
- Docker 镜像：`owncloud/server:11.1.0-20261123`
- 架构：linux/amd64、linux/arm64（已通过 Docker Hub 多架构标签核验）

## 运行示例

```bash
docker run -d --name owncloud --restart unless-stopped -e TZ=Asia/Shanghai owncloud/server:11.1.0-20261123
```

官方 Compose 部署使用 ownCloud、MariaDB 和 Redis 三个服务，Web 容器端口为 8080；本仓库映射宿主端口 10085，并持久化 `./files`、`./mysql` 和 `./redis`。部署时请替换示例密码。

## 状态

- x86_64 运行预检：已通过（登录页面可访问）。

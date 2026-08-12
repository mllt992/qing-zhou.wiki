# Docker 部署

面板是「中心机」，通过 SSH 管理远程落地 sing-box —— **容器本身不需要跑 sing-box**，只需持久化数据库。镜像已内置两个架构的探针二进制，监控开箱即用。

支持 `linux/amd64` 与 `linux/arm64`。

## 方式一：docker compose（推荐）

仓库根目录已带 [`docker-compose.yml`](https://github.com/mllt992/qing-zhou/blob/main/docker-compose.yml)：

```bash
git clone https://github.com/mllt992/qing-zhou.git && cd qing-zhou
# 改 compose 里的 QZ_PUBLIC_BASE 和 QZ_SECRET_KEY(openssl rand -hex 32)
docker compose up -d
docker compose logs -f qingzhou     # 首启会打印随机管理员密码（若未设 QZ_ADMIN_PASS）
```

浏览器打开 `http://<你的IP>:8081`，用日志里的管理员账号登录。

## 方式二：docker run

```bash
docker run -d --name qingzhou --restart unless-stopped \
  -p 8081:8081 \
  -e QZ_PUBLIC_BASE=https://node.example.com \
  -e QZ_SECRET_KEY=$(openssl rand -hex 32) \
  -v qingzhou-data:/data \
  ghcr.io/mllt992/qing-zhou:latest
```

## 方式三：自己构建镜像

```bash
# 单架构
docker build --build-arg VERSION=v0.2.38 -t qingzhou .
# 多架构
docker buildx build --platform linux/amd64,linux/arm64 --build-arg VERSION=v0.2.38 -t qingzhou .
```

或在 compose 里注释掉 `image:`、放开 `build: .`。

> **务必传 `--build-arg VERSION=<tag>`**，否则版本是 `dev`，「在线更新」页无法正确比较版本。

## 关键点

| 项 | 说明 |
|---|---|
| **监听地址** | 容器内镜像默认 `QZ_LISTEN=0.0.0.0:8081`（必须 0.0.0.0，否则端口映射不通）。 |
| **数据持久化** | DB 在 `/data/qingzhou.db`（`QZ_DB` 默认已指向），务必挂 `-v .../data:/data` 或命名卷，否则重建容器丢数据。 |
| **加密密钥** | 生产必设 `QZ_SECRET_KEY`（`openssl rand -hex 32`），否则退化用库内 `jwt_secret`（有安全警告）。**设了勿改**。 |
| **访问地址** | `QZ_PUBLIC_BASE` 设成对外域名/IP，订阅链接、探针安装命令、邮件链接才正确。 |
| **非 root 运行** | 镜像以 uid 10001 运行。用**命名卷**可直接写入；若改用**主机 bind 挂载**（如 `./data:/data`），需 `chown 10001 ./data` 或在 compose 加 `user: root`。 |
| **本地无 sing-box** | 日志里 `sing-box: executable file not found` 属正常——面板管的是远程落地，容器不带本地 sing-box。 |

完整环境变量见 **[配置项参考](配置项参考)**。

## 反向代理 + HTTPS

容器只暴露 8081（HTTP）。生产建议前面挂 nginx / Caddy 做 TLS：

- 反代到 `127.0.0.1:8081`；
- 设 `QZ_TRUSTED_PROXIES` 为反代的 IP/CIDR，限流与日志才拿到真实客户端 IP；
- `QZ_PUBLIC_BASE` 填 `https://` 域名。

## 升级

**Docker 部署请用「拉新镜像 + 重建容器」升级，不要用面板内「在线更新」**（容器内改二进制会在重建时丢失，且非 root 无权覆盖）：

```bash
docker compose pull && docker compose up -d
# 或 docker pull ghcr.io/mllt992/qing-zhou:latest && 重建容器
```

数据库随卷保留，启动自动迁移。

## 备份

数据库是单文件，直接备份卷里的 `qingzhou.db`：

```bash
docker cp qingzhou:/data/qingzhou.db ./qingzhou-$(date +%F).db
```

或对命名卷用 `docker run --rm -v qingzhou-data:/data -v "$PWD":/b alpine cp /data/qingzhou.db /b/`。

## 镜像发布（fork 者）

仓库带 [`.github/workflows/docker.yml`](https://github.com/mllt992/qing-zhou/blob/main/.github/workflows/docker.yml)：**在 GitHub 发布 release 时自动构建多架构镜像并推送到 GHCR**（`ghcr.io/<owner>/qing-zhou:<tag>` 与 `:latest`）。首次推送后到仓库 **Packages** 把镜像设为 **Public**，匿名 `docker pull` 才可用。fork 后若要用自己的镜像，记得把 compose 里的 image 改成你的仓库，并把面板 `QZ_UPDATE_REPO` 指向你的仓库。

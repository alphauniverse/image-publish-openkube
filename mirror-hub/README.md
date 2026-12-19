# Mirror Hub Registry 镜像

基于固定 digest 的官方 `registry:3.1.4`，将本目录的 `config.yml` 复制到 `/etc/distribution/config.yml`，提供 Docker Hub 代理缓存。

## 镜像行为

- 支持 `linux/amd64`、`linux/arm64`
- 暴露端口 `5000`，数据卷 `/var/lib/registry`
- 上游为 `https://registry-1.docker.io`
- 默认关闭镜像删除 API，不配置宽松 CORS
- 内置 `/v2/` 容器健康检查
- 可通过 build-arg `BASE_IMAGE` 覆盖基础镜像；默认值和 CI 均固定版本及 digest

## 触发与标签

由 `.github/workflows/mirror-hub.yml` 触发：相关 main push、`mirror-hub/v*` Git tag 或手动执行。

| 场景 | 镜像 Tag |
|------|----------|
| main push | `latest` + `main` + `sha-<short-sha>` |
| Git tag `mirror-hub/v1.2.3` | `1.2.3` + `1.2` + `latest` + `sha-<short-sha>` |
| 预发布 Git tag | 完整预发布版本 + `sha-<short-sha>`，不更新 `latest` |
| 从 main 手动触发 | `latest` + `main` + `sha-<short-sha>` |

已存在的 release 版本默认跳过；手动触发可显式启用 `force_rebuild` 覆盖。发布按镜像串行执行。

## 本地验证

```bash
docker build -t mirror-hub:test -f mirror-hub/Dockerfile mirror-hub/
docker run --rm mirror-hub:test cat /etc/distribution/config.yml

docker run -d --name mirror-hub \
  -p 5000:5000 \
  -v registry-data:/var/lib/registry \
  mirror-hub:test

curl --fail http://localhost:5000/v2/
docker pull localhost:5000/library/alpine:3.23
```

## Docker Compose

本目录提供基于发布镜像 `openkube/mirror-hub` 的 `docker-compose.yml`，含公网 htpasswd 认证的注释示例：

```bash
cd mirror-hub
docker compose up -d
```

## 配置项

| 配置项 | 值 | 说明 |
|--------|-----|------|
| `http.addr` | `:5000` | 监听地址 |
| `http.relativeurls` | `true` | 便于反向代理 |
| `storage.filesystem.rootdirectory` | `/var/lib/registry` | 存储目录 |
| `storage.delete.enabled` | `false` | 默认禁止删除 |
| `storage.maintenance.uploadpurging` | `age: 168h, interval: 24h` | 清理 7 天前的上传分块 |
| `proxy.remoteurl` | `https://registry-1.docker.io` | Docker Hub 上游 |
| `auth` | 默认未启用 | 公网部署必须配置访问控制 |
| `HEALTHCHECK` | `GET /v2/` | 容器健康检查 |

## 公网部署与认证

当前配置允许匿名拉取，适合受信网络。公网暴露前应启用 htpasswd 或 token 认证、TLS 和防火墙。可使用官方 Registry 的环境变量覆盖配置：

```bash
# 示例密码仅作占位，请替换为独立强密码
docker run --rm -v "$PWD:/auth" httpd:2.4-alpine \
  htpasswd -Bbc /auth/htpasswd admin 'replace-with-a-strong-password'

docker run -d --name mirror-hub \
  -p 5000:5000 \
  -v registry-data:/var/lib/registry \
  -v "$PWD/htpasswd:/etc/secrets/htpasswd:ro" \
  -e REGISTRY_AUTH_HTPASSWD_REALM=basic-realm \
  -e REGISTRY_AUTH_HTPASSWD_PATH=/etc/secrets/htpasswd \
  mirror-hub:test
```

如确需删除功能，可另行将 `storage.delete.enabled` 改为 `true`，并同时启用认证及定期垃圾回收。

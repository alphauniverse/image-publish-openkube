# PocketBase 镜像

使用固定 digest 的 Alpine，从上游 [PocketBase Release 站点](https://ganigeorgiev.com/pocketbase/pocketbase/releases)下载指定版本，支持 `linux/amd64` 和 `linux/arm64`。

## 镜像行为

- 以非 root 用户 `pocketbase` 运行
- 暴露端口 `8080`，数据卷 `/pb/pb_data`
- 启动命令 `/pb/pocketbase serve --http=0.0.0.0:8080`
- 内置 `/api/health` 健康检查
- `PB_VERSION` 默认 `0.43.1`，CI 显式传入解析后的版本
- 下载 zip 及同版本 `checksums.txt`，匹配目标架构的 SHA256 后才解压
- `RELEASE_BASE_URL` 可用于可信镜像源；默认与 CI 上游一致

## 触发与版本

由 `.github/workflows/pocketbase.yml` 触发：相关 main push、`pocketbase/v*` Git tag、每天 UTC 00:17 定时检测或手动执行。

定时任务通过 Atom feed 获取默认频道最新 release，再查询 Docker Hub：版本不存在则构建，存在则跳过，查询异常时交由共享工作流的发布前检查防止误覆盖。

手动触发可指定 `pocketbase_version`；留空则使用最新 release。`force_rebuild` 仅在确需覆盖已有版本时启用。

## 镜像 Tag 规则

| 场景 | 生成的镜像 Tag |
|------|----------------|
| main push | 最新 release 二进制，标签为 `latest` + `main` + `sha-<short-sha>` |
| Git tag `pocketbase/v1.2.3` | `1.2.3` + `1.2` + `latest` + `sha-<short-sha>`，不生成 `main` |
| 手动构建稳定版本 `0.43.1` | `0.43.1` + `latest` + `main` + `sha-<short-sha>` |
| 定时发布稳定版本 `0.43.1` | `0.43.1` + `latest` + `main` + `sha-<short-sha>` |
| 手动预发布版本 | 完整预发布版本 + `main` + SHA，不更新 `latest` |
| 版本已存在 | 默认跳过；显式 `force_rebuild` 才覆盖 |

## 本地构建与运行

```bash
docker build \
  --build-arg PB_VERSION=0.43.1 \
  -t pocketbase:test \
  -f pocketbase/Dockerfile pocketbase/

docker run -d \
  --name pocketbase \
  -p 8080:8080 \
  -v pocketbase-data:/pb/pb_data \
  pocketbase:test

curl --fail http://localhost:8080/api/health
```

访问 `http://localhost:8080/_/` 打开管理界面。首次创建超级用户：

```bash
docker exec -it pocketbase \
  /pb/pocketbase superuser create EMAIL PASS
```

## Docker Compose

本目录提供基于发布镜像 `openkube/pocketbase` 的 `docker-compose.yml`:

```bash
cd pocketbase
docker compose up -d
docker compose exec pocketbase /pb/pocketbase superuser create EMAIL PASS
```

## 自定义迁移和 Hooks

将 `pb_migrations` 或 `pb_hooks` 放入 `pocketbase/`，并在 Dockerfile 的 `WORKDIR /pb` 前添加：

```dockerfile
COPY pb_migrations /pb/pb_migrations
COPY pb_hooks /pb/pb_hooks
```

## 生产部署

- 必须持久化 `/pb/pb_data`，并定期备份。
- 在反向代理后配置真实客户端 IP 所需的代理请求头。
- 公网部署按官方文档启用 SMTP、超级用户 MFA 和限流。
- 备份前停止容器，再备份 `pb_data`；也可使用管理界面的 Backups 功能。

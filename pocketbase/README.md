# PocketBase 镜像

基于 [PocketBase 官方生产部署文档](https://pocketbase.io/docs/going-to-production/#using-docker)中的 Docker 示例构建。镜像使用 Alpine，并从上游 [PocketBase Release 站点](https://ganigeorgiev.com/pocketbase/pocketbase/releases)下载指定版本的预编译二进制文件，支持 `linux/amd64` 和 `linux/arm64`。

## 目录结构

```text
pocketbase/
├── Dockerfile
└── README.md
```

## 镜像行为

- 暴露端口：`8080`
- 数据目录：`/pb/pb_data`，已声明为数据卷
- 工作目录：`/pb`
- 以非 root 用户 `pocketbase` 运行
- 启动命令：`/pb/pocketbase serve --http=0.0.0.0:8080`
- 可通过 build-arg `PB_VERSION` 指定 PocketBase 版本；Dockerfile 默认版本为 `0.43.1`，CI 会显式传入解析后的版本

## 触发条件

由 `.github/workflows/pocketbase.yml` 调用共享工作流 `docker-publish.yml`：

- 推送到 `main` 分支且修改了 `pocketbase/**`、`pocketbase.yml` 或 `docker-publish.yml`
- 推送 `pocketbase/v*` 格式的 tag
- 手动触发（`workflow_dispatch`），可输入 `pocketbase_version` 指定版本，留空则使用最新 release
- 每天 UTC 00:17 定时检测上游最新正式 release

定时任务通过上游 Atom feed 获取 `pocketbase/pocketbase` 默认频道的最新 release，再查询 Docker Hub 是否已有对应版本 tag：

- 对应 tag 不存在：构建并推送新版本及 `latest`
- 对应 tag 已存在：跳过构建
- Docker Hub API 返回其他状态：保守触发构建，避免因查询异常漏发版本

## 镜像 Tag 规则

| 触发场景 | 生成的镜像 Tag |
|----------|---------------|
| push 到默认分支 | 最新 release 版本 + `latest` + `main` + `<short-sha>` |
| 推送 tag `pocketbase/v1.2.3` | 最新 release 版本 + `latest` + `main` + `1.2.3` + `1.2` + `<short-sha>` |
| 手动触发 | 指定或最新 release 版本 + `latest` + `main` + `<short-sha>` |
| 定时检测到新版本 `0.43.1` | `0.43.1` + `latest` + `<short-sha>` |
| 定时检测，无新版本 | 跳过，不构建 |

目标镜像名为 `<DOCKERHUB_USERNAME>/pocketbase`。

## 本地构建与运行

```bash
# 在仓库根目录执行；可按需修改版本
docker build \
  --build-arg PB_VERSION=0.43.1 \
  -t pocketbase:test \
  -f pocketbase/Dockerfile pocketbase/

# 启动并持久化数据
docker run -d \
  --name pocketbase \
  -p 8080:8080 \
  -v pocketbase-data:/pb/pb_data \
  pocketbase:test
```

访问 `http://localhost:8080/_/` 打开管理界面，访问 `http://localhost:8080/api/health` 检查服务状态。

首次创建超级用户可执行：

```bash
docker exec -it pocketbase \
  /pb/pocketbase superuser create EMAIL PASS
```

## 自定义迁移和 Hooks

如需把项目的 `pb_migrations` 或 `pb_hooks` 打包进镜像，将目录放在 `pocketbase/` 下，并在 Dockerfile 的 `WORKDIR /pb` 前添加：

```dockerfile
COPY pb_migrations /pb/pb_migrations
COPY pb_hooks /pb/pb_hooks
```

构建上下文中不存在的目录不能直接复制，因此默认镜像不包含这两项。

## 生产部署

- 必须挂载 `/pb/pb_data` 以保留数据库、上传文件和设置。
- 反向代理后，在 PocketBase 设置中配置真实客户端 IP 所需的代理请求头。
- 公网部署建议按官方文档启用 SMTP、超级用户 MFA 和限流。
- 备份前停止容器，再备份 `pb_data`；也可使用 PocketBase 管理界面的 Backups 功能。

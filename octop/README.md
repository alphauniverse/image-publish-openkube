# Octop 镜像

基于 [TencentCloud/Octop](https://github.com/TencentCloud/Octop) 上游源码，使用其 `deploy/docker/Dockerfile` 构建多架构镜像。本目录不保存上游源码或 Dockerfile。

## 镜像行为

- 前端 Node 20、运行时 Python 3.12，包含 Playwright Chromium
- 支持 `linux/amd64`、`linux/arm64`
- 暴露端口 `8088`，数据卷 `/data/.octop`
- 健康检查 `GET /api/health`
- 默认账号 `admin`，密码通过 `OCTOP_DEFAULT_PASSWORD` 设置，首次启动后应立即修改
- OCI `source`、`revision` 和 `src-<short-sha>` 标签记录上游源码，不再误用本仓库 SHA

## 上游版本与触发

源码 ref 优先级：手动 `octop_ref` > `vars.OCTOP_REF` > `main`。

定时任务每小时第 15 分钟（UTC）执行：

1. 通过 `git ls-remote --tags --refs --sort=-v:refname` 获取上游版本 tag。
2. 查询 Docker Hub 是否已有去 `v` 的对应版本。
3. 不存在则构建；存在则跳过。
4. 上游访问失败时任务失败；无版本 tag 时明确跳过。

## 镜像 Tag 规则

| 场景 | source_ref | 生成的镜像 Tag |
|------|------------|----------------|
| main push | `main` | `latest` + `main` + `src-<short-sha>` |
| Git tag `octop/v1.2.3` | 按上述优先级 | `1.2.3` + `1.2` + `latest` + `src-<short-sha>` |
| 手动输入稳定版本 `v0.9.19` | `v0.9.19` | `0.9.19` + `latest` + `main` + `src-<short-sha>` |
| 手动/定时预发布版本 `v1.0.3b12` | `v1.0.3b12` | `1.0.3b12` + `main` + `src-<short-sha>`，不更新 `latest` |
| 手动输入非版本 branch/commit | 对应 ref | `main` + `src-<short-sha>`，不生成伪版本标签 |
| 定时检测无新版本 | - | 跳过 |

上述 `latest` 以工作流运行在默认分支为前提。已有上游版本或 Git release 版本默认跳过；手动触发可启用 `force_rebuild` 覆盖。相同镜像的构建串行执行。

## 本地验证

```bash
git clone --depth 1 https://github.com/TencentCloud/Octop.git /tmp/octop
cd /tmp/octop
docker build -f deploy/docker/Dockerfile -t octop:test .

docker run -d --name octop \
  -p 8088:8088 \
  -v octop-data:/data/.octop \
  -e HOME=/data \
  -e OCTOP_DEFAULT_PASSWORD='replace-with-a-strong-password' \
  octop:test

curl --fail http://localhost:8088/api/health
```

## Docker Compose

本目录提供基于发布镜像 `openkube/octop` 的 `docker-compose.yml`（默认通过环境变量强制设置 `OCTOP_DEFAULT_PASSWORD`):

```bash
cd octop
OCTOP_DEFAULT_PASSWORD='replace-with-a-strong-password' docker compose up -d
```

## 运行配置

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `OCTOP_PORT` | `8088` | HTTP 端口 |
| `OCTOP_ADMIN_USERNAME` | `admin` | 首次启动管理员用户名 |
| `OCTOP_DEFAULT_PASSWORD` | `octop` | 首次启动管理员密码，部署时必须修改 |
| `OCTOP_ADMIN_DISPLAY_NAME` | `Admin` | 管理员显示名 |
| `HOME` | `/data` | 使 `~/.octop` 落入数据卷 |
| `OCTOP_LOG_LEVEL` | `info` | 日志级别 |

数据目录 `/data/.octop` 包含 SQLite、secrets、agents 工作区、日志和 venv，必须持久化。

## 构建注意事项

- Playwright Chromium 使多架构构建耗时较长；共享工作流为每个架构设置 90 分钟超时，并按 `octop`-架构 隔离 GHA 缓存。
- arm64 在 `ubuntu-24.04-arm` 原生构建，兼容性由真实发布构建验证；若上游不兼容，可在 caller 临时改为 `linux/amd64`。
- 上游 Dockerfile 支持 `PIP_INDEX_URL`、`NPM_REGISTRY`、`APT_MIRROR`，可通过共享工作流的 `build_args` 按需传入。

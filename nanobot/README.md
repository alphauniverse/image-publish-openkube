# nanobot 镜像

基于 [HKUDS/nanobot](https://github.com/HKUDS/nanobot) 上游源码，使用其仓库根目录的 `Dockerfile` 构建多架构镜像。本目录不保存上游源码或 Dockerfile。

## 镜像行为

- 多阶段构建：Node 24 构建 WebUI，运行时 Python 3.12(uv 管理 venv)
- 支持 `linux/amd64`、`linux/arm64`
- 暴露端口 `18790`(gateway)和 `8765`(WebUI)
- 数据目录 `/home/nanobot/.nanobot`,需持久化
- 默认 `CMD status`(打印状态后退出);常驻服务使用 `gateway` 命令，WebUI 使用 `webui` 命令
- 非 root 用户 `nanobot`(uid 1000)运行，entrypoint 修复挂载卷属主后降权
- OCI `source`、`revision` 和 `src-<short-sha>` 标签记录上游源码，不再误用本仓库 SHA

## 上游版本与触发

源码 ref 优先级：手动 `nanobot_ref` > `vars.NANOBOT_REF` > `main`。

定时任务每小时第 47 分钟（UTC）执行：

1. 通过 `git ls-remote --tags --refs --sort=-v:refname` 获取上游版本 tag。
2. 查询 Docker Hub 是否已有去 `v` 的对应版本。
3. 不存在则构建；存在则跳过。
4. 上游访问失败时任务失败；无版本 tag 时明确跳过。

## 镜像 Tag 规则

| 场景 | source_ref | 生成的镜像 Tag |
|------|------------|----------------|
| main push | `main` | `latest` + `main` + `src-<short-sha>` |
| Git tag `nanobot/v1.2.3` | 按上述优先级 | `1.2.3` + `1.2` + `latest` + `src-<short-sha>` |
| 手动输入稳定版本 `v0.5.1` | `v0.5.1` | `0.5.1` + `latest` + `main` + `src-<short-sha>` |
| 手动/定时预发布版本 | 对应 ref | 去 `v` 的预发布版本 + `main` + `src-<short-sha>`，不更新 `latest` |
| 手动输入非版本 branch/commit | 对应 ref | `main` + `src-<short-sha>`，不生成伪版本标签 |
| 定时检测无新版本 | - | 跳过 |

上述 `latest` 以工作流运行在默认分支为前提。已有上游版本或 Git release 版本默认跳过；手动触发可启用 `force_rebuild` 覆盖。相同镜像的构建串行执行。

## 本地验证

```bash
git clone --depth 1 https://github.com/HKUDS/nanobot.git /tmp/nanobot
cd /tmp/nanobot
docker build -t nanobot:test .

docker run -d --name nanobot \
  -p 18790:18790 \
  -v nanobot-data:/home/nanobot/.nanobot \
  nanobot:test gateway
```

## Docker Compose

本目录提供基于发布镜像 `openkube/nanobot` 的 `docker-compose.yml`（改编自上游，bind mount 改为命名卷）：

```bash
cd nanobot
docker compose up -d          # gateway + WebUI
docker compose --profile cli run --rm nanobot-cli   # 一次性 CLI
```

gateway 监听 `127.0.0.1:18790`,WebUI 端口 `8765`,数据保存在 `nanobot-data` 命名卷。公网部署时设置 `NANOBOT_WEB_TOKEN`。

## 运行配置

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `NANOBOT_WEB_TOKEN` | 空 | WebUI 访问令牌，公网部署时应设置 |
| `NANOBOT_DOCKER_BOOTSTRAP` | - | compose 中置 `1`，标记容器内引导流程 |
| `HOME` | `/home/nanobot` | 使 `~/.nanobot` 落入数据目录 |

模型提供方（OpenRouter、Anthropic、OpenAI、Gemini、DeepSeek、Ollama 等）在 WebUI 的 Settings → Models 中配置，凭据保存在数据目录。

## 构建注意事项

- 上游 Dockerfile 提供 `NANOBOT_CHANNELS`（默认 `whatsapp`）和 `NANOBOT_EXTRAS` build arg，可通过共享工作流的 `build_args` 按需传入。
- WebUI 前端 `npm ci` 构建使多架构耗时中等；共享工作流为每个架构设置 90 分钟超时，并按 `nanobot`-架构 隔离 GHA 缓存。
- arm64 在 `ubuntu-24.04-arm` 原生构建，兼容性由真实发布构建验证；若上游不兼容，可在 caller 临时改为 `linux/amd64`。
- 上游 Dockerfile 使用浮动基础镜像 tag(`node:24-bookworm-slim`、`ghcr.io/astral-sh/uv:python3.12-bookworm-slim`)，由上游维护；重建同版本需 `force_rebuild`。

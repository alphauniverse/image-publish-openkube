# AGENTS.md — 面向 AI Agent 的协作指南

> 本文件为 AI Agent 协作而生，已纳入版本管理。阅读本文前请先扫一眼仓库根目录 `README.md`。历史决策日志见 `.workbuddy/memory/`（该目录被 gitignore 忽略）。

## 1. 项目定位

本仓库是 Docker 镜像集中构建工厂：每个镜像由轻量 caller 调用 `.github/workflows/docker-publish.yml`，共享 checkout、多架构、标签、查重、缓存和推送逻辑。`validate.yml` 负责 PR 静态检查、标签断言和本地镜像冒烟测试。

## 2. 共享工作流约定

### 2.1 `docker-publish.yml` 输入

| input | 含义 | 示例 |
|-------|------|------|
| `image_repo` | 镜像仓库名，不含用户名 | `mirror-hub` / `octop` |
| `context` | 构建上下文 | `mirror-hub/` / `_external` |
| `dockerfile` | 相对仓库根的 Dockerfile 路径 | `mirror-hub/Dockerfile` |
| `base_image` | 可选 `BASE_IMAGE` build arg | 固定版本及 digest |
| `build_args` | 每行一个额外 `KEY=VALUE` | `PB_VERSION=0.43.1` |
| `release_tag` | 不可变上游版本；稳定版同时更新 `latest` | `0.43.1` |
| `force_rebuild` | 是否覆盖已有不可变标签，默认 `false` | `true` |
| `tag_prefix` | 用 `match=` 剥离的 Git tag 前缀 | `mirror-hub/` |
| `platforms` | 目标平台 | `linux/amd64,linux/arm64` |
| `source_repo` | 可选外部源码仓库 | `TencentCloud/Octop` |
| `source_ref` | 外部源码 ref | `main` / `v1.0.3b12` / commit |
| `source_path` | 外部源码 checkout 目录 | `_external` |

镜像名在共享工作流内部拼接为 `${{ secrets.DOCKERHUB_USERNAME }}/${{ inputs.image_repo }}`。caller 的 `with` 不能引用 `secrets`。

发布前检查 `release_tag`、非 push 事件的上游版本及 Git release 版本。已存在则跳过，查询异常则失败；`force_rebuild: true` 才绕过。串行发布（`cancel-in-progress: false`）由 caller 工作流级 concurrency（`docker-publish-<image>`）保证；可复用工作流内部不设 job 级 concurrency，否则矩阵腿共享同组会互相取消。

外部源码只有在 ref 符合版本格式时才生成去 `v` 的版本标签，且 push 事件不发布该版本标签。branch/commit 只生成 `src-<short-sha>`。外部镜像 OCI `source`、`revision` 指向上游。

### 2.2 Caller

- 文件为 `.github/workflows/<image>.yml`，负责触发条件、上游版本解析和传参。
- 顶层必须有 `concurrency: { group: docker-publish-<image>, cancel-in-progress: false }` 保证串行发布。
- 权限仅需 `contents: read`；Docker Hub 登录不使用 `packages: write`。
- 通过 `secrets: inherit` 共享 `DOCKERHUB_USERNAME` / `DOCKERHUB_TOKEN`。
- 手动输入提供 `force_rebuild`，传值为 `${{ inputs.force_rebuild || false }}`。

## 3. 新增镜像模式

### 模式 A：本仓库源码

参考 `mirror-hub/` 或 `pocketbase/`：

```yaml
name: <image>
on:
  push:
    branches: [main]
    paths: ['<image>/**', '.github/workflows/<image>.yml', '.github/workflows/docker-publish.yml']
    tags: ['<image>/v*']
  workflow_dispatch:
    inputs:
      force_rebuild:
        type: boolean
        default: false

permissions:
  contents: read

concurrency:
  group: docker-publish-<image>
  cancel-in-progress: false

jobs:
  build:
    uses: ./.github/workflows/docker-publish.yml
    secrets: inherit
    with:
      image_repo: <image>
      context: <image>/
      dockerfile: <image>/Dockerfile
      tag_prefix: '<image>/'
      platforms: linux/amd64,linux/arm64
      force_rebuild: ${{ inputs.force_rebuild || false }}
```

同步更新根 README，并在 `validate.yml` 增加构建与健康检查。

### 模式 B：外部仓库源码

以完整 `octop.yml` 为底，保留 `check-upstream` 两阶段 job。除 caller 参数外，必须替换检测脚本中的上游仓库、Docker Hub URL 中的镜像名、手动输入和 Variable 名称。只修改 `source_repo` 会让定时检测仍查询 Octop。

## 4. Secrets / Variables

| 类型 | 名称 | 用途 |
|------|------|------|
| Secret | `DOCKERHUB_USERNAME` | 镜像名前缀及 Docker Hub 登录 |
| Secret | `DOCKERHUB_TOKEN` | Access Token 及发布查重 |
| Variable | `OCTOP_REF` | 可选 Octop 固定 ref，默认 `main` |
| Variable | `NANOBOT_REF` | 可选 nanobot 固定 ref，默认 `main` |

## 5. Tag 规则

- 默认分支 push：`latest`、`main`、`sha-<short-sha>`；外部源码使用 `src-<short-sha>`。
- 稳定 Git tag `<image>/v1.2.3`：`1.2.3`、`1.2`、`latest` 和 SHA，不生成 `main`。
- 预发布 Git tag：完整预发布版本和 SHA，不更新 `latest`。
- 稳定 `release_tag` 或上游版本：去 `v` 版本并更新 `latest`；预发布版不更新。
- 外部非版本 branch/commit 不生成版本标签。
- PocketBase main push 不生成上游 release 版本，只有 schedule/workflow_dispatch 设置 `release_tag`。
- `metadata-action` 的 `prefix=` 是输出前缀；剥离 `<image>/` 必须使用当前的 `match=`，不要改回 `prefix=`。

## 6. 修改注意事项

### 6.1 镜像名与权限

只修改 GitHub Secret `DOCKERHUB_USERNAME` 即可改变所有镜像名。不要给 Docker Hub 发布添加 GHCR 专用权限。

### 6.2 Actions 与基础镜像

Actions 固定完整 commit SHA，行尾注释保留主版本，Dependabot 配置在 `.github/dependabot.yml`。当前主版本：checkout v7、setup-qemu v4、setup-buildx v4、login-action v4、metadata-action v6、build-push-action v7、upload-artifact v4、download-artifact v4。升级需验证 tag 与对应 commit。

mirror-hub 使用官方 `registry:3.1.4` 固定 digest；PocketBase 使用 `alpine:3.24` 固定 digest。基础镜像更新应通过 PR 验证，不使用浮动 `latest`。

### 6.3 多架构

四个发布镜像默认 `linux/amd64,linux/arm64`。共享工作流将 `platforms` 拆成按架构并行的矩阵 job：amd64 在 `ubuntu-latest`、arm64 在 `ubuntu-24.04-arm`（公开仓库免费）原生构建，各架构按 digest 推送后由 merge job 用 `imagetools create` 合并 manifest 并统一打标签；未知架构回退 `ubuntu-latest` + QEMU。GHA 缓存按 `image_repo`-架构 隔离。Octop 含 Playwright Chromium，arm64 由真实 CI 构建验证。`validate.yml` 为控制 PR 耗时，仅构建本地镜像的 amd64 版本。

### 6.4 BASE_IMAGE build-arg 警告

共享工作流始终传入 `BASE_IMAGE`。未声明该 ARG 的 Dockerfile 会产生低风险未消费警告，保持现状即可。

### 6.5 外部源码定时触发

Octop 每小时检查上游版本 tag 和 Docker Hub。网络失败与“无版本”分开处理：前者失败，后者跳过。Docker Hub 查询异常时保守进入共享发布检查，最终发布检查对不可变标签查询异常会失败。

### 6.6 PocketBase release

每天 UTC 00:17 通过 `https://ganigeorgiev.com/meta/pocketbase/pocketbase/releases.atom` 获取默认频道版本。镜像从同一新主机下载 zip 和 `checksums.txt`，必须验证目标架构 SHA256。普通 main push 不覆盖上游版本标签；手动已有版本默认跳过，`force_rebuild` 才覆盖。

### 6.7 mirror-hub 运行安全

默认使用官方 Registry，关闭删除 API 和宽松 CORS，提供 `/v2/` HEALTHCHECK。公网认证通过挂载 htpasswd 和 `REGISTRY_AUTH_HTPASSWD_*` 环境变量配置，不在仓库写入凭据。

## 7. 本地验证

```bash
go run github.com/rhysd/actionlint/cmd/actionlint@v1.7.10 .github/workflows/*.yml

docker build -t mirror-hub:test -f mirror-hub/Dockerfile mirror-hub/
docker build --build-arg PB_VERSION=0.43.1 -t pocketbase:test -f pocketbase/Dockerfile pocketbase/

# 外部源码
git clone --depth 1 https://github.com/owner/repo.git _external
docker build -t octop:test -f _external/deploy/docker/Dockerfile _external
```

`validate.yml` 还执行 ShellCheck、hadolint、四个前缀的标签断言，以及 mirror-hub、PocketBase 的真实健康端点检查。

## 8. 调试 CI

- release 没有预期版本：检查 Git tag 是否符合 `<image>/vX.Y.Z` 及 `match=` 规则。
- 发布显示 skipped：版本已存在；确认后用手动 `force_rebuild`。
- Docker Hub 401/403：检查用户名、Token 和仓库权限。
- 定时检测失败：区分上游网络故障、无版本 tag 和 Docker Hub API 异常。
- arm64 失败：确认上游支持后，再考虑 caller 临时改为 amd64。

## 9. Agent 操作 checklist

- 新增镜像时选择模式 A/B，同步根 README 和 `validate.yml`。
- 修改共享 input 时检查全部 caller。
- 修改 Actions 时验证完整 SHA，不引入浮动标签。
- 不在 caller `with` 中引用 secrets，不把外部输入直接插入 shell。
- 修改标签规则时同步 README、镜像文档和标签断言。
- 提交前执行 `git status`、`git diff --stat`、`git diff --check` 和 actionlint；用户要求提交推送时再执行 git commit/push。

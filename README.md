# Docker 镜像构建仓库

集中管理多个 Docker 镜像的构建配置，通过 GitHub Actions 构建多架构镜像并推送到 Docker Hub。共享工作流统一处理源码 checkout、版本标签、发布查重、缓存和 OCI 元数据。

## 目录结构

```text
.
├── .github/
│   ├── dependabot.yml          # Actions 与 Docker 基础镜像更新
│   └── workflows/
│       ├── docker-publish.yml  # 可复用发布工作流
│       ├── validate.yml        # PR 静态检查、标签测试和容器冒烟测试
│       ├── mirror-hub.yml
│       ├── nanobot.yml
│       ├── octop.yml
│       └── pocketbase.yml
├── mirror-hub/                 # 官方 Registry + Docker Hub 代理配置
├── nanobot/                    # 外部源码 HKUDS/nanobot 的构建说明
├── octop/                      # 外部源码 TencentCloud/Octop 的构建说明
└── pocketbase/                 # 带 SHA256 校验的 PocketBase 二进制镜像
```

## 共享 Secrets / Variables

在仓库 **Settings → Secrets and variables → Actions** 中配置。

### Secrets

| 名称 | 说明 |
|------|------|
| `DOCKERHUB_USERNAME` | Docker Hub 用户名，同时用于拼接镜像名 `<USERNAME>/<repo>` |
| `DOCKERHUB_TOKEN` | Docker Hub Access Token，用于登录及查询已有版本标签 |

### Variables

| 名称 | 说明 | 示例 |
|------|------|------|
| `OCTOP_REF` | 可选的 Octop 上游 ref，优先级低于手动输入，未配置则为 `main` | `v1.0.3b12` |
| `NANOBOT_REF` | 可选的 nanobot 上游 ref，优先级低于手动输入，未配置则为 `main` | `v0.5.1` |

## 新增镜像

### 模式 A：本仓库源码

参考 `mirror-hub/` 和 `.github/workflows/mirror-hub.yml`：

1. 创建 `<image>/Dockerfile`、构建所需文件和 README。
2. 复制 caller 工作流，修改 `name`、路径监听、Git tag 前缀、`image_repo`、`context`、`dockerfile` 和 `tag_prefix`。
3. 如需自动更新 `latest` 之外的上游版本标签，参考 PocketBase 的 `release_tag`。
4. 在 `validate.yml` 的构建矩阵中加入镜像和健康检查。
5. 提交到 PR，确认 `validate` 通过后合并。

### 模式 B：外部仓库源码

参考 `octop/` 和 `.github/workflows/octop.yml`。复制后除常规参数外，还必须替换：

- `source_repo` 和 check-upstream 中的 `TencentCloud/Octop`
- Docker Hub 查询 URL 中的 `/octop/`
- 手动输入 `octop_ref`、Variable `OCTOP_REF` 及其表达式
- Git tag 前缀、路径监听和 `tag_prefix`

定时任务依赖 `check-upstream` 两阶段 job，不能只保留 `call-docker-publish`。上游没有版本 tag 时跳过；访问上游失败则任务失败，避免把网络故障误判为无版本。

## 发布与标签规则

共享工作流通过 `match=` 从 `<image>/v1.2.3` 提取 semver，不再使用 `prefix=` 剥离前缀。

| 触发场景 | 主要镜像 Tag |
|----------|--------------|
| push 到默认分支 | `latest` + `main` + `sha-<short-sha>`；外部源码使用 `src-<short-sha>` |
| 推送稳定 Git tag `<image>/v1.2.3` | `1.2.3` + `1.2` + `latest` + SHA 标签，不生成 `main` |
| 推送预发布 Git tag | 完整预发布版本 + SHA 标签，不更新 `latest` |
| 手动/定时构建稳定上游版本 | 去 `v` 的上游版本 + `latest` + `main` + SHA 标签 |
| 手动/定时构建预发布上游版本 | 去 `v` 的上游版本 + `main` + SHA 标签，不更新 `latest` |
| 外部源码使用非版本 branch/commit | `main` + `src-<short-sha>`，不生成伪版本标签 |

补充规则：

- PocketBase 普通 main push 只更新 `latest`、`main` 和 SHA 标签；定时或手动 release 才发布上游版本标签。
- 外部镜像的 SHA 标签和 OCI `source`、`revision` 均指向上游源码；本仓库镜像使用本仓库 commit。
- `release_tag`、上游版本和 Git release 版本视为不可变标签。已存在时默认跳过构建，Docker Hub 查询异常时发布失败。
- 四个镜像的手动触发都提供 `force_rebuild`，只有显式启用才覆盖不可变标签。
- 同一镜像的发布串行执行且不自动取消，避免并发覆盖 `latest` 或重复发布。
- 预发布版本不更新 `latest`。

## 安全与可复现性

- GitHub Actions 固定完整 commit SHA，由 Dependabot 定期更新。
- mirror-hub 使用固定 digest 的官方 `registry:3.1.4`；PocketBase 使用固定 digest 的 Alpine。
- PocketBase 下载 zip 后必须匹配同版本 `checksums.txt` 中的 SHA256。
- checkout 不保留 GitHub 凭据，发布权限仅保留 `contents: read`。
- GHA 构建缓存按 `image_repo` 与架构隔离；各架构在原生 runner 构建（amd64 用 `ubuntu-latest`，arm64 用 `ubuntu-24.04-arm`），按 digest 推送后合并 manifest。
- mirror-hub 默认关闭删除 API 和宽松 CORS；公网部署应按其 README 启用认证。

## 本地与 CI 验证

```bash
# 工作流及内嵌 shell 静态检查
go run github.com/rhysd/actionlint/cmd/actionlint@v1.7.10 .github/workflows/*.yml

# 本仓库镜像构建
docker build -t mirror-hub:test -f mirror-hub/Dockerfile mirror-hub/
docker build --build-arg PB_VERSION=0.43.1 -t pocketbase:test -f pocketbase/Dockerfile pocketbase/
```

`validate.yml` 在相关 PR 上自动执行 actionlint、ShellCheck、hadolint、四个镜像前缀的标签生成断言，以及 mirror-hub、PocketBase 的 amd64 构建和真实健康端点检查。Octop 与 nanobot 的多架构构建由发布工作流验证。

---
name: lazycat-app-publisher
disable-model-invocation: true
description: Use when converting Docker Compose or Docker Run apps to LazyCat LPK v2, publishing or updating LazyCat apps, deciding between private/community store (喵喵商店) and official app store publication for incentive-excluded apps, copying Docker images to the LazyCat registry, selecting images in multi-service manifests, using lzc-publish, or configuring permissions, passwordless login, app interconnect, resources, run_as, FUSE, physical-display VT, dynamic launcher icons, client platform support, L4 ingress, and file picker integration.
---

# LazyCat 应用发布助手

将 Docker Compose / Docker Run 转为可构建、可验证的 LazyCat LPK，并维护已有应用的版本发布。

## 按任务读取

先确定交付目标与所用特性，再读取对应参考。已有明确选择直接沿用，只有缺少影响配置的信息时才询问。

| 任务 / 症状 | 下一步 |
|-------------|--------|
| 社区 / 自用 Docker 管理应用需要 `docker.sock` | 保留必需挂载；按 [architecture.md](references/architecture.md) 核实 daemon 路径与权限后继续转换，不强制迁移 LightOS |
| 上架商店或申请激励 | 查 [store-rule.md](references/store-rule.md)；将审核、激励与自用配置分别判断，不能推导 socket 全面禁令 |
| 决定发布目标（社区商店 vs 官方商店） | **发布目标由用户确认，默认推荐官方商店（2026-10 起激励不分应用类型：下载破 100 即 100 元 + 打赏）。** 配置与机制见 [publish-workflow.md](references/publish-workflow.md)「发布目标决策」及 lazycat-github-action skill |
| 按用户更新启动器图标 | 查 [dynamic-icon.md](references/dynamic-icon.md)：v1.6.2+，运行时 PNG 文件，不新增 manifest 图标字段 |
| 升级 v1.6.2 后 `exec://` 不健康 | 查 [healthcheck.md](references/healthcheck.md)：声明的本地端口已纳入自动监测，必须与实际监听一致 |
| 升级 v1.6.1 后 FUSE 失效 | 默认 `/dev/fuse` 挂载已取消；声明 `fuse.mount` 并使用系统注入的 `/lzcinit/fusermount3` |
| 限制 iPad 等客户端平台 | 查 [platform-support.md](references/platform-support.md)：v2 元数据在 `package.yml`，不混同 CPU 架构 |
| request/response 注入、客户端 ID 或路径匹配 | 查 [injects.md](references/injects.md)：严格前缀匹配与各阶段 ctx API |

## Reference Documents

| Document | Content |
|----------|---------|
| [references/strict-constraints.md](references/strict-constraints.md) | **严格约束 - 各配置文件允许/禁止字段** ⭐ |
| [references/architecture.md](references/architecture.md) | **LPK / LightOS / Docker 选择边界** ⭐ |
| [references/passwordless-login.md](references/passwordless-login.md) | **免密登录配置 - 所有应用必备** ⭐ |
| [references/go-template-conditional.md](references/go-template-conditional.md) | **Go Template 完整参考 - 上下文、条件、循环、函数与 YAML 安全** ⭐ |
| [references/version-features.md](references/version-features.md) | OS版本与特性对照表 - min_os_version 设置 |
| [references/advanced-features.md](references/advanced-features.md) | 高级功能 - 多入口、compose_override、资源限制、网络等 ⭐ |
| [references/quick-reference.md](references/quick-reference.md) | 快速参考 - 常用转换规则和命令 |
| [references/healthcheck.md](references/healthcheck.md) | 健康检查配置 - v1.4.1+ 格式 |
| [references/manifest.md](references/manifest.md) | Manifest 完整格式规范 |
| [references/intelligent-analysis.md](references/intelligent-analysis.md) | 智能分析逻辑 - 服务分类, 参数优化 |
| [references/publish-workflow.md](references/publish-workflow.md) | 发布流程 - 镜像复制, 应用商店发布 |
| [references/dev-workflow.md](references/dev-workflow.md) | 开发工作流 - 前后端开发, 构建配置 |
| [references/injects.md](references/injects.md) | Script Injection - ctx API, 开发代理 |
| [references/app-interconnect.md](references/app-interconnect.md) | ⭐ 应用间访问 - `.lzcx` 地址、`X-HC-USER-TICKET`、委托权限 (v1.5.2+) |
| [references/resource-export.md](references/resource-export.md) | ⭐ 资源导出 - Skill/MCP 导出与导入 (v1.5.2+) |
| [references/file-picker-intercept.md](references/file-picker-intercept.md) | ⭐ 文件选择器拦截 - 应用商店强制要求 (v1.5.0+) |
| [references/dynamic-icon.md](references/dynamic-icon.md) | 动态启动器图标：路径、用户优先级、恢复与版本限制 |
| [references/platform-support.md](references/platform-support.md) | 客户端平台限制：LPK v1/v2 字段位置 |
| [references/physical-display.md](references/physical-display.md) | ⭐ 物理显示器 VT - `vt.display`、`application.vt`、`/lzcinit/vt.active` (v1.6.1+) |
| [references/cli-reference.md](references/cli-reference.md) | lzc-cli 命令参考 |
| [references/spec.md](references/spec.md) | 官方规范参考 |
| [references/docker-compose-examples.md](references/docker-compose-examples.md) | Docker Compose 转换示例 |
| [references/docker-run-examples.md](references/docker-run-examples.md) | Docker Run 转换示例 |
| [references/real-world-examples.md](references/real-world-examples.md) | 真实项目示例 |
| [references/store-rule.md](references/store-rule.md) | ⭐ 应用商店审核规则 - 激励标准、禁止类型、上架要求 |
| [references/developer-guide.md](references/developer-guide.md) | 社区开发指南 - Go SDK、裸应用、网络配置、调试技巧 |
| [scripts/lzc-release-update.sh](scripts/lzc-release-update.sh) | 既有项目版本更新脚本 - 复制镜像、更新 version/manifest、构建、可选 `lzc-publish` |

---

## OS Version Requirements

**⚠️ LPK v2 格式强制要求：`min_os_version: 1.5.0`**

LPK v2（tar 格式，包含 `package.yml`）是 lzcos v1.5.0+ 才支持的特性。如果使用 LPK v2 格式，必须设置 `min_os_version: 1.5.0` 或更高版本。

| Feature | Minimum Version | Notes |
|---------|----------------|-------|
| **LPK v2 / `package.yml`** | **v1.5.0** | **强制要求！新项目默认使用** |
| **多入口 `application.entries`** | **v1.4.3** | 多入口支持 - 主界面+管理后台等 ⭐ |
| `/lzcapp/documents` (新路径) | v1.5.0 | 替代旧路径 `/lzcapp/document` |
| `permissions` 声明 | v1.5.0 | 权限系统 |
| `services.[].healthcheck` | v1.4.1 | 100% Docker 兼容，详见下方映射表 |
| `compose_override` | v1.3.0 | For unsupported docker-compose params |
| `application.upstreams` | v1.3.8 | Recommended over `routes` |
| `services.[].mem_limit`, `shm_size` | v1.3.8 | Memory limits |
| `lzc-cli project` workflow | lzc-cli v2.0.0+ | Required for LPK v2 |
| **应用间访问 `.lzcx`** | **v1.5.2** | **`app.<pkg>.lzcx` 地址** ⭐ |
| **`import_resources` / `resource_exports`** | **v1.5.2** | **Skill/MCP 导入导出** |
| **`lzcapp.self_delegate` / `lzcapp.user_delegate`** | **v1.5.2** | **应用间访问权限** |
| **`run_as` (UID/GID + owner 映射)** | **v1.6.0+** | **容器数字 UID/GID + `/lzcapp` 持久目录 owner 映射** ⭐ |
| **`hidden_from_launcher`** | **v1.5.3** | **从启动器隐藏应用入口** |
| **`user.notify` 权限** | **v1.6.0** | **向用户发送通知** |
| **`fuse.mount` 权限** | **v1.6.1** | 注入 `/lzcinit/fusermount3`，`/lzcinit` 自动加入 `PATH` |
| **动态启动器图标** | **v1.6.2** | `/lzcapp/run/launcher-icon/`；按用户覆盖、重启重新生成 |
| **`X-HC-User-Groups` 请求头** | **v1.6.3** | 用户组 JSON 数组（组 UUID + Base64 组名），组级权限判断 ⭐ |
| **物理显示器 VT** | **v1.6.1** | `vt.display` + `application.vt: true`，不支持 `sysbox-runc` |
| **文件选择器拦截** | **v1.5.0+** | **应用商店强制：有上传/下载必须接入** ⭐ |

**版本决策表：**

| 格式/特性 | 设置 min_os_version |
|-----------|-------------------|
| LPK v2 (tar, package.yml) | **1.5.0** (强制) |
| LPK v1 (zip) | 无限制 |
| 使用 `/lzcapp/documents` | 1.5.0 |
| 使用 `permissions` | 1.5.0 |
| 使用 **多入口 `entries`** | **1.4.3** ⭐ |
| 使用 `upstreams`, `mem_limit` | 1.3.8 |
| 使用 **应用间访问 `.lzcx`** | **1.5.2** ⭐ |
| 使用 **Skill/MCP 导入导出** | **1.5.2** ⭐ |
| 使用 **`run_as` (UID/GID owner 映射)** | **1.6.0+** ⭐ |
| 使用 **`hidden_from_launcher`** | **1.5.3** |
| 使用 **`user.notify` 权限** | **1.6.0** |
| 使用 **`fuse.mount` 权限** | **1.6.1** |
| 使用 **物理显示器 VT** | **1.6.1** |
| 使用 **动态启动器图标** | **1.6.2** |
| 读取 **`X-HC-User-Groups`（组级权限）** | **1.6.3** ⭐ |
| **文件选择器拦截（应用商店强制）** | **1.5.0** ⭐ |

详见 [references/version-features.md](references/version-features.md) 和 [references/strict-constraints.md](references/strict-constraints.md)

---

## Conversion Workflow

### Phase 1: 输入分析

**输入**: Docker Compose 文件 或 Docker Run 命令
**输出**: 服务分类结果（Internal/External），参数需求清单

#### Step 1.0: 确认 LPK / LightOS 边界

- 面向普通用户交付独立、可分发、可复现的一键安装应用：继续制作 LPK。
- 需要长期维护完整 Linux 环境、通过包管理器安装软件、保存系统级配置/工具链、持续进入 shell，或主要目标是在环境中运行 Dockerd：推荐 LightOS；用户明确选择社区或自用 LPK 时保留所需 Docker socket 挂载，按 [references/architecture.md](references/architecture.md) 核实路径和权限后继续。
- lzcos 的 SSH 系统是只读系统，直接通过 SSH 安装或修改的系统内容重启后会丢失；需要持久 Linux 环境时迁移到 LightOS。
- LightOS 权限较高，只开放给可信用户或可信管理应用。

#### Step 1.1: 解析源文件

```
用户提供 docker-compose.yml 或 docker run 命令
→ 解析 services、ports、volumes、environment、depends_on 等
```

**⚠️ 检查点 - 源文件有效性验证**:

| 验证项 | 验证方法 | 失败处理 |
|--------|---------|---------|
| YAML 语法 | 尝试 YAML 解析 | 提示 YAML 格式错误及具体行号 |
| Dockerfile/image 有效性 | 检查 image 字段是否为空 | 要求用户提供有效镜像名称 |
| 端口格式 | ports 是否为数字端口 | 提示修正格式（非数字/范围超出） |
| volumes 路径 | 检查 volumes 格式 | 提示正确格式 `/host:/container` |
| depends_on 循环依赖 | 依赖图检测 | 提示循环依赖的服务列表 |

**Fallback**：如果输入无法解析，引导用户使用[交互式 CLI 模式](https://docs.lazycat.cloud/cli/interactive)逐步配置。

#### Step 1.2: 服务分类

使用智能分析逻辑判断服务类型：

| 判断条件 | 类型 | 处理方式 |
|---------|------|---------|
| 有 healthcheck + 无外部端口 | **Internal** | 自动配置密码 |
| 有外部端口 | **External** | 用户配置 upstreams |
| 有密码体系 | **密码应用** | ⚠️ 检查点：确认是否配置免密登录 |

#### Step 1.3: 检查应用商店

**⚠️ 检查点**: 自动搜索应用商店，确认同名应用是否已存在

```bash
GET https://search.lazycat.cloud/api/v1/app?keyword={app_name}&size=48
```

如果找到匹配：
- 提示用户：「应用商店已存在同名应用 XXX，是否继续创建？」
- 用户确认后继续，否则终止

详见 [references/intelligent-analysis.md](references/intelligent-analysis.md)

### Phase 2: 配置生成

**输入**: 服务分类结果
**输出**: package.yml + lzc-manifest.yml + lzc-build.yml（LPK v2 格式）
**前置检查**:

```bash
# 检查 lzc-cli 是否已安装
lzc-cli --version || echo "lzc-cli 未安装，请参考 https://docs.lazycat.cloud/cli/install"
# 检查 Docker CLI（如需镜像分析）
docker --version || echo "Docker CLI 未安装，手动提供镜像名称即可"
```

#### Step 2.1: 生成 package.yml（静态元数据）

**🔴 CHECKPOINT**: 确认包名前缀（新应用默认 `community.lazycat.app`）

包名前缀按以下规则决策：

| 场景 | 使用的前缀 | 处理方式 |
|------|------------|----------|
| 新应用，用户未指定前缀 | `community.lazycat.app` | 直接使用默认值，不因历史示例使用 `cloud.lazycat.app` 而改用 cloud |
| 用户明确选择 cloud 前缀 | `cloud.lazycat.app` | 按用户选择生成，并在结果中标明这是非默认选项 |
| 用户明确指定完整包名 | 用户给出的包名 | 原样保留并校验合法性 |
| 已有应用或升级发布 | 已有包名 | 必须保持原包名，不能为了统一前缀而更换应用身份 |

生成前向用户展示可选项：`community.lazycat.app.<app-id>`（默认）或 `cloud.lazycat.app.<app-id>`。用户要求直接生成且没有指定时，使用 `community.lazycat.app`，不阻塞在重复确认上。包名一旦发布会影响应用身份、升级匹配、`.lzcapp`/`.lzcx` 地址和应用间访问，不能在后续版本中随意切换。

**包名输出要求**：生成 `package.yml` 前先报告完整 `package`、选择的前缀和前缀来源（`default`、`user-selected`、`explicit-package` 或 `existing-app`）。`existing-app` 必须原样复用已有包名；不得只报告短应用名或省略前缀来源。

**⚠️ 检查点**: 自动分析权限需求（根据 binds 路径自动声明）

**权限自动分析逻辑**：当应用使用受权限控制的 `/lzcapp` 路径时，**必须**在 `package.yml.permissions` 中声明对应权限：

| 使用路径 | 必需权限 id | 说明 |
|-----------|------------|------|
| `/lzcapp/documents` | `document.private` | 应用文稿根目录；实际文件必须位于 `<uid>` 子目录 |
| `/lzcapp/documents/${uid}` | `document.private` | 用户隔离的应用文稿目录 |
| `/lzcapp/run/mnt/home` | `document.read` + `document.write` | 兼容旧路径（v1.7.0+ 需授权） |
| `/lzcapp/media` | `media.read` 或 `media.write` | 媒体目录访问 |

**检测流程**：
```
解析 services.*.binds 列表
→ 匹配路径前缀
→ 自动生成 permissions.required 或 permissions.optional
→ 提示用户确认权限声明
```

**⚠️ 检查点**: 如果检测到 `/lzcapp/documents` 挂载，必须暂停并告知用户：
- 「检测到应用文稿目录 `/lzcapp/documents` 挂载，需要声明 `document.private` 权限」
- 「该权限只适合用户能理解、打开、迁移或管理的文件；数据库、索引、配置、缩略图、缓存和运行状态必须放到 `/lzcapp/var` 或 `/lzcapp/cache`」
- 「实际文稿数据必须按用户写入 `/lzcapp/documents/<uid>`，应用卸载时默认不会删除」

**⚠️ 检查点**: 确认 author 来源（按以下优先级）：

| 优先级 | 来源 | 规则 |
|--------|------|------|
| 1 | 用户明确指定 | 使用用户输入的作者名 |
| 2 | GitHub URL | 从 homepage 提取 GitHub 用户名/组织名 |
| 3 | 默认生成 | 使用 `应用名 + Team` |

**Author 自动填入示例：**

| homepage | 提取结果 |
|----------|---------|
| `https://github.com/dani-garcia/vaultwarden` | `dani-garcia` |
| `https://github.com/blinkospace/blinko` | `blinkospace` |
| `https://nextcloud.com` (非 GitHub) | `Nextcloud Team` |

详见 [references/intelligent-analysis.md](references/intelligent-analysis.md) 的 Author Auto-Fill Logic 章节

```yaml
package: community.lazycat.app.myapp  # 如用户明确选择 cloud，可改为 cloud.lazycat.app.myapp
version: 1.0.0
name: MyApp
description: "应用描述"
min_os_version: 1.5.0  # ✅ LPK v2 强制要求
homepage: https://github.com/user/repo
author: user  # ✅ 从 GitHub URL 自动提取，或使用 "MyApp Team"
```

#### Step 2.2: 生成 lzc-manifest.yml（运行结构）

**⚠️ 检查点**: 确认路由方式（upstreams 或 ingress）

```yaml
application:
  subdomain: myapp
  upstreams:  # HTTP 服务推荐
    - location: /
      backend: http://web:8080/
  # 或 ingress（TCP/UDP 服务）
  # ingress:
  #   - port: 5432
  #     protocol: tcp

services:
  db:
    image: postgres:15
    environment:
      - POSTGRES_PASSWORD={{ stable_secret "db_password" }}  # 内部服务使用稳定密钥
```

#### Step 2.3: 生成 lzc-build.yml（构建配置）

```yaml
manifest: ./lzc-manifest.yml
pkgout: ./
icon: ./icon.png
# compose_override 用于不支持的字段（可选）
```

#### Step 2.4: 配置免密登录（密码应用必须）

**⚠️ 检查点**: 如果应用有密码体系，必须询问用户免密登录方案

| 方案 | 适用场景 | 配置复杂度 |
|------|---------|-----------|
| simple-inject-password | 固定账号/部署参数提供 | 简单 |
| 三阶段联动 | 用户首次创建账号 | 中等 |
| Basic Auth Header | 上游服务验证 | 简单 |

详见 [references/passwordless-login.md](references/passwordless-login.md)

#### Step 2.5: 配置资源导出（可选，v1.5.2+）

如果应用需要向微服提供 Skill 或 MCP 资源，在 `lzc-build.yml` 中配置 `resource_exports`：

```yaml
# lzc-build.yml
resource_exports:
  - kind: skills
    source: ./resources/skills
  - kind: mcp-providers
    source: ./resources/mcp-providers
```

**检查点**: 如果应用提供 Skill/MCP，需确认 permissions 声明：
- 应用需访问其他应用 → `lzcapp.user_delegate`
- 应用只访问自己 → `lzcapp.self_delegate`

使用 `.lzcx` 地址访问：

```
http://app.<目标包名>.lzcx<endpoint>
```

详见 [references/resource-export.md](references/resource-export.md) 和 [references/app-interconnect.md](references/app-interconnect.md)

### Phase 3: 打包发布

**输入**: 配置文件已生成
**输出**: LPK 包 + 发布到应用商店

#### Step 3.0: 既有项目版本更新（推荐脚本）

已有 LPK 项目升级版本时，优先使用通用脚本。先按 manifest 镜像数量选模式：

| 场景 | 命令 | 结果 |
|------|------|------|
| 单镜像 | `scripts/lzc-release-update.sh 1.2.3 --source-template 'ghcr.io/acme/app:{version}'` | 自动更新唯一 service |
| 多镜像 | `scripts/lzc-release-update.sh 1.2.3 --service web --source-template 'ghcr.io/acme/web:{version}'` | 只更新 `web` |
| 发布审核 | `scripts/lzc-release-update.sh 1.2.3 --service web --publish --changelog '更新到 1.2.3'` | 构建后调用 `lzc-publish` |

```bash
# 不确定源镜像时直接指定完整镜像
scripts/lzc-release-update.sh 1.2.3 --service web --source-image ghcr.io/acme/web:1.2.3
```

多镜像规则：
- 如果 `lzc-manifest.yml` 只有一个 `services.*.image`，脚本可以自动更新。
- 如果有多个镜像，必须通过 `--service <name>` 指明要更新哪个服务。
- 脚本会把选择记到 `.lazycat-release.env`；下次使用记忆值时仍会显式打印正在更新的 service。
- 镜像复制优先调用 fish 中的 `lzc-copy-image`，不存在时回退到 `lzc-cli appstore copy-image`。
- 发布是显式动作：只有 `--publish` 或配置 `publish=1` 时才调用 `lzc-publish <lpk> <changelog> [lang]`。
- 如果 `copy-image` 没有返回 `registry.lazycat.cloud/...`，停止并保留原 manifest，不要猜测镜像地址。

#### Step 3.1: 本地验证

```bash
# 构建 LPK 包（默认 LPK v2）
lzc-cli project release -o app.lpk

# 查看包信息
lzc-cli lpk info app.lpk
```

**⚠️ 检查点**: 确认包内容正确后再发布

#### Step 3.2: 发布目标决策（发布前必做）

**规则：发布目标由用户确认，默认推荐官方商店；提交官方商店必须先获得用户明确确认，未经确认不提交审核。**

1. 说明当前激励政策（[store-rule.md](references/store-rule.md)）：**2026-10 改版后激励不再按应用类型区分**——所有上架应用累计下载 100 次即获 100 元 + 用户打赏通道；旧版"不激励类型清单"已取消。因此**不存在"非激励应用"这一判断维度**，发布目标纯由用户意图决定。
2. **官方商店**（默认推荐，享受下载量激励 + 打赏 + 更大曝光）：
   - 使用 `lzc-cli appstore publish` 或 [ca-x/lazycat-github-action](https://github.com/ca-x/lazycat-github-action) 的 `stores.official`（要求 LazyCat 交付模式）。
   - 提交前向用户说明审核预期（1-3 个工作日）；强制要求：免密登录（[passwordless-login.md](references/passwordless-login.md)）、上传/下载必须接入文件选择器拦截（[file-picker-intercept.md](references/file-picker-intercept.md)）。
3. **私有/社区商店（喵喵商店）**（自用 / 不想走官方审核时）：
   - 默认发布到 [github.com/lazycat-contrib](https://github.com/lazycat-contrib) 组织；用户可自建服务端。
   - 使用 ca-x/lazycat-github-action 的 `stores.private`，**社区发布默认推荐镜像模式**；交付模式、Secrets 等配置细节查单独安装的 lazycat-github-action skill。
   - **不执行** `lzc-cli appstore publish`，不启用 `stores.official`。
4. 🔴 **CHECKPOINT：** 向用户确认发布目标。用户未明确表态时不擅自提交官方商店审核；选择社区商店时不执行任何官方发布动作。
5. **边界情况：**
   - 社区商店凭据缺失（`APPSTORE_URL`/`APPSTORE_TOKEN` 不可用）→ 停止并列缺失项，**不要静默回退到官方商店**。
   - 应用触及禁止上架类型（黄赌毒、破解、违法）→ 官方商店一律不可提交，说明原因。

```bash
# 官方商店发布（用户确认后）
lzc-cli appstore publish app.lpk
```

---

## Quick Start

### Convert Docker Compose

**输入格式**: Docker Compose YAML 文件路径或内容
**输出格式**: LPK v2 包目录（package.yml + lzc-manifest.yml + lzc-build.yml）

```
Convert this docker-compose.yml to LazyCat app format:
[provide docker-compose.yml content or file path]

示例输入：
services:
  web:
    image: nginx:latest
    ports:
      - "80:80"
  db:
    image: postgres:15
    environment:
      POSTGRES_PASSWORD: mypassword

预期输出：
├── package.yml       # 包元数据
├── lzc-manifest.yml  # 运行配置
├── lzc-build.yml     # 构建配置
└── icon.png          # 应用图标（需用户提供）
```

### Convert Docker Run

**输入格式**: Docker Run 命令字符串
**输出格式**: 同上（LPK v2）

```
Convert this docker run command to LazyCat app:
docker run -d -p 8080:80 -e APP_ENV=production --name myapp nginx:latest

解析规则：
- -p → application.upstreams 或 ingress
- -e → services.*.environment
- -v → services.*.binds
- --name → application.subdomain
```

### Publish to Store

**输入格式**: LPK 包文件路径
**输出**: 发布到应用商店，返回应用 ID

```
Help me publish this application to LazyCat Cloud:
[provide LPK package path or directory]

步骤：
1. 验证 LPK 包结构
2. 确认应用商店无同名应用
3. 执行 lzc-cli appstore publish
4. 返回发布结果
```

### Update Existing App Version

**输入格式**: 版本号 + 上游镜像（或镜像模板）
**输出**: 更新后的 `package.yml`、`lzc-manifest.yml`、LPK 包，可选发布

#### 从注释自动推导（推荐）

在 `lzc-manifest.yml` 的 `image:` 行上方添加注释，记录上游镜像：

```yaml
services:
  web:
    # ghcr.io/acme/web:v1.0.0  ← 脚本会读取这个注释
    image: registry.lazycat.cloud/xxx/yyy:hash123
```

然后只需指定版本号：

```bash
# 自动从注释推导上游镜像
scripts/lzc-release-update.sh 1.2.3

# 多镜像时指定 service
scripts/lzc-release-update.sh 1.2.3 --service web
```

**推导逻辑**：
1. 优先使用 `--source-image` 或 `--source-template`
2. 如果都没有，尝试从 `image:` 行上方的注释推导
3. 注释格式必须是 `# org/repo:tag` 或 `# registry/org/repo:tag`
4. 版本号会被替换为指定的新版本

#### 其他方式

```bash
# 推荐：记录源镜像模板，后续只传版本
scripts/lzc-release-update.sh 1.2.3 --service web --source-template 'ghcr.io/acme/web:{version}'

# 如果项目只有一个镜像，可省略 --service
scripts/lzc-release-update.sh 1.2.3 --source-image ghcr.io/acme/web:1.2.3

# 发布更新到应用商店审核
scripts/lzc-release-update.sh 1.2.3 --service web --publish --changelog '更新到 1.2.3'
```

当 manifest 中有多个镜像时，先列出所有候选镜像并要求明确选择 service；不要静默批量替换，也不要默认替换第一个镜像。

### Configure Multi-Entry Points

**使用场景**: 应用需要多个入口（如主界面 + 管理后台）

**⚠️ 版本要求**: lzcos v1.4.3+，需设置 `min_os_version: 1.4.3`

```yaml
# lzc-manifest.yml
application:
  subdomain: myblog
  entries:
    - id: main
      title: "Blog"
      path: /
    - id: admin
      title: "Admin"
      path: /admin

# package.yml - 多语言本地化
locales:
  en:
    entries.main.title: "Blog"
    entries.admin.title: "Admin Console"
  zh:
    entries.main.title: "博客"
    entries.admin.title: "管理后台"
```

**字段说明**:
- `id`: 入口唯一标识
- `title`: 显示名称（支持 locales）
- `path`: 入口路径（如 `/`、`/admin`）
- `prefix_domain`: 可选，域名前缀（如 `admin` → `admin-myblog.xxx.lzcapp`）

详细说明见 [references/advanced-features.md](references/advanced-features.md)

---

## 智能分析逻辑

### 服务分类

```python
def classify_service(service_config):
    has_healthcheck = 'healthcheck' in service_config
    has_external_ports = 'ports' in service_config

    # Internal 服务 = 有 healthcheck + 无外部端口
    if has_healthcheck and not has_external_ports:
        return 'INTERNAL'  # 自动配置
    else:
        return 'EXTERNAL'  # 用户配置
```

| 服务 | 健康检查 | 外部端口 | 类型 | 配置方式 |
|------|---------|---------|------|---------|
| PostgreSQL | ✅ | ❌ | Internal | 自动生成密码 |
| Redis | ✅ | ❌ | Internal | 自动生成密码 |
| Web App | ❌ | ✅ | External | 用户配置 |

### 参数模板

| 场景 | 推荐函数 | 示例 |
|------|---------|------|
| 内部服务密码 | `{{ stable_secret "seed" }}` | `{{ stable_secret "db_password" }}` |
| 用户必须配置 | `{{.U.xxx}}` | `{{.U.jwt_secret_key}}` |
| 系统域名 | `{{.S.AppDomain}}` | `{{.S.AppDomain}}` (不含协议) |
| 稳定密钥 | `{{ stable_secret "seed"}}` | `{{ stable_secret "api_key"}}` |
| 运行时变量 | `${LAZYCAT_*}` | `${LAZYCAT_APP_ID}` |
| 条件渲染 | `{{if}}/{{else}}/{{end}}` | 根据参数动态配置 |

#### ⚠️ 模板语法规范（重要）

**简单字段名优先使用点语法；包含特殊字符时必须使用 `index`：**

```yaml
# ✅ 简洁写法：简单字段名（无特殊字符）使用点语法
{{ .U.login_user }}
{{ .U.target }}
{{ stable_secret "db_password" }}

# ✅ 正确：字段名包含 "." 等特殊字符时使用 index 语法
{{ index .U "listen.port" }}
{{ index .U "api.endpoint" }}

# ✅ 也合法：index 同样可以访问简单字段名
{{ index .U "login_user" }}
{{ index .U "target" }}
```

**规则总结：**
- 字段名不含特殊字符 → 优先使用 `{{ .U.xxx }}` 点语法；`index` 仍合法
- 字段名含 `.`、`-` 等特殊字符 → 必须使用 `{{ index .U "xxx" }}`

详见 [references/intelligent-analysis.md](references/intelligent-analysis.md) 和 **[references/go-template-conditional.md](references/go-template-conditional.md)** ⭐

### Setup Wizard 约束

生成 `lzc-deploy-params.yml` 时，**严格按照官方规范**：

#### 允许的字段（完整列表）

- ✅ `id` - 参数 ID（推荐小写英文+下划线）
- ✅ `type` - 仅支持 `bool`、`lzc_uid`、`string`、`secret`
- ✅ `name` - 参数名称（英文）
- ✅ `description` - 参数描述（英文）
- ✅ `optional` - 是否可选
- ✅ `default_value` - 默认值，支持 `$random(len=5)`
- ✅ `hidden` - 字段生效但不在界面中渲染

#### ❌ 禁止使用的字段

**以下字段不存在，禁止生成：**

- ❌ `placeholder` - 不存在
- ❌ `regex` - 不存在
- ❌ `regex_message` - 不存在
- ❌ `min` - 不存在
- ❌ `max` - 不存在
- ❌ `type: number` - 不支持
- ❌ `type: integer` - 不支持
- ❌ `type: email` - 不支持
- ❌ `type: url` - 不支持
- ❌ `required` - 应使用 `optional: false`
- ❌ `value` - 应使用 `default_value`

#### 约束输入的正确做法

需要约束输入格式时，在 `description` 中说明：

```yaml
# ✅ 正确做法
params:
  - id: port_number
    type: string  # 使用 string 类型
    name: "Port Number"
    description: "Service port number (1-65535, default 8080)"
    default_value: "8080"
```

详见 [references/strict-constraints.md](references/strict-constraints.md)

### Package Layout Constraints

生成应用文件时，**默认使用 LPK v2 格式**（需要 lzcos v1.5.0+ 和 lzc-cli v2.0.0+）：

#### lzc-build.yml 允许的字段

- ✅ `manifest` - manifest.yml 文件路径（必需）
- ✅ `pkgout` - LPK 输出路径（必需）
- ✅ `icon` - 应用图标路径（必需，512x512 PNG）
- ✅ `contentdir` - 内容目录（可选）
- ✅ `pkg_id` - 覆盖 package.yml.package（可选）
- ✅ `pkg_name` - 覆盖 package.yml.name（可选）
- ✅ `envs` - 构建期变量（可选，`KEY=VALUE` 数组）
- ✅ `buildscript` - 构建脚本（可选）
- ✅ `images` - 内嵌镜像构建（可选）
- ✅ `compose_override` - compose 覆盖（可选）

#### ❌ lzc-build.yml 禁止的字段

**以下字段应放在其他文件：**

- ❌ `package`, `version`, `name`, `description`, `min_os_version`, `locales`, `author`, `license`, `homepage` → 应在 `package.yml`
- ❌ `application`, `services`, `subdomain` → 应在 `lzc-manifest.yml`
- ❌ `dockerfile`, `context` → 应在 `images` 配置内部

#### LPK v2 默认布局（推荐）

```
.
├── lzc-build.yml          # 构建配置
├── lzc-build.dev.yml      # 开发态覆盖（可选）
├── package.yml            # 静态包元数据（LPK v2 必需）
├── lzc-manifest.yml       # 运行结构定义
└── icon.png               # 应用图标
```

**package.yml 必须包含**：
- `package` - 包 ID
- `version` - 版本
- `name`, `description` - 名称和描述
- `min_os_version: 1.5.0` - **LPK v2 格式强制要求**

**lzc-manifest.yml 只保留运行结构**：
- `application` - 应用配置
- `services` - 服务配置
- `ext_config` - 扩展配置
- `usage` - 使用说明

详见 [references/strict-constraints.md](references/strict-constraints.md)

---

## Docker → LazyCat Mapping

| Docker Feature | LazyCat Equivalent |
|----------------|-------------------|
| `ports` (HTTP) | `application.upstreams` ⭐ |
| `ports` (TCP/UDP) | `application.ingress` |
| `volumes` | `services.*.binds` |
| `environment` | `services.*.environment` |
| `depends_on` | `services.*.depends_on` |
| `command` | `services.*.command` (必须是字符串!) |
| `shm_size` | `services.*.shm_size` |
| `healthcheck` | `services.*.healthcheck` (v1.4.1+, 100%兼容) ⭐ |

### Healthcheck 快速参考

**v1.4.1+ 关键变更**：
- ✅ `healthcheck`（无下划线）- 100% Docker Compose 兼容
- ❌ `health_check`（带下划线）- 已废弃，迁移时需改字段名并添加时间单位

```yaml
# Docker Compose → LazyCat 完全兼容
services:
  postgres:
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 30s  # 必须带单位（旧格式可能无单位）
```

**⚠️ Rule 1**: 不要自动添加 healthcheck（容器可能缺少 curl/wget）

详见 [references/healthcheck.md](references/healthcheck.md)

### Volume Path Mapping

- **Docker**: `/some/path:/container/path`
- **LazyCat**: `/lzcapp/var/...:/container/path` 或 `/lzcapp/cache/...:/container/path`

先按数据归属分类，不能把所有持久化目录都映射到应用文稿：

| 数据类型 | 稳定路径 | 规则 |
|---------|---------|------|
| 应用内部数据 | `/lzcapp/var` | 数据库、索引、配置、任务状态等；随应用生命周期管理 |
| 可清理缓存 | `/lzcapp/cache` | 日志、缩略图、可重建文件 |
| 用户可管理文稿 | `/lzcapp/documents/<uid>` | 需 `document.private`；按用户隔离，卸载应用时默认保留 |

若目录中可能出现用户无法理解的文件，就不要放入应用文稿。单实例应用可能看到多个 UID 子目录，必须根据真实用户上下文选择目标 `<uid>`；多实例应用只会看到当前实例所属用户的 UID 子目录。

**文档路径变更（v1.5.0+）**：

| 版本 | 路径 | 说明 |
|------|------|------|
| v1.5.0+ | `/lzcapp/documents` | 新路径，推荐 |
| < v1.5.0 | `/lzcapp/document` | 废弃，仅兼容 |

`ext_config.enable_document_access` 只控制废弃兼容路径 `/lzcapp/run/mnt/home`，不是启用私有应用文稿的方式。需要兼容旧用户文稿时才声明：
```yaml
ext_config:
  enable_document_access: true
```

从 lzcos v1.7.0 起，该兼容路径还需要管理员明确授权。新应用应使用 `document.private` + `/lzcapp/documents/<uid>`。

### L4 ingress 端口语义

- `publish_port` 是原始入站端口，可为单端口或范围；默认等于 `port`。
- `service` 为空时目标为 `app`。
- `port` 为空时，目标端口沿用实际入站端口；设置后，范围内所有入站端口都转发到这个固定目标端口。
- `send_port_info` 仅支持 TCP。启用后，系统先写入 2 字节 little-endian `uint16` 原始入站端口，再写业务数据；现有协议若不能消费这个前缀则禁止启用。
- L4 ingress 不提供 HTTP 层鉴权；应用必须自行鉴权。

详见 [references/quick-reference.md](references/quick-reference.md)

---

## Passwordless Login Configuration

**⚠️ 重要：所有自带密码体系的应用都必须配置免密登录！**

LazyCat 微服要求应用提供良好的用户体验，用户不应该每次都手动输入密码。

### 三种常用方案

#### 方案一：部署参数 + simple-inject-password（简单场景）

适用于登录账号固定或由部署参数提供的场景：

```yaml
# lzc-deploy-params.yml
params:
  - id: login_user
    type: string
    name: "Login User"
    description: "Default login username"
    default_value: "admin"

  - id: login_password
    type: secret
    name: "Login Password"
    description: "Default login password"
    default_value: "$random(len=20)"

# lzc-manifest.yml
application:
  injects:
    - id: login-autofill
      when:
        - /login
        - /signin
      do:
        - src: builtin://simple-inject-password
          params:
            # 简单字段名优先使用点语法；index 也合法
            # 字段名包含特殊字符（如 "."）时必须使用 index
            user: "{{ .U.login_user }}"
            password: "{{ .U.login_password }}"
```

#### 方案二：三阶段联动（高级场景）

适用于用户首次创建账号、后续可能修改密码的场景：

```yaml
# request 阶段：捕获用户名/密码
injects:
  - id: capture-password
    on: request
    when:
      - /api/login
      - /api/setup
    do: |
      const payload = ctx.body.getJSON();
      ctx.flow.set("pending_user", payload.username);
      ctx.flow.set("pending_pass", payload.password);

# response 阶段：成功后持久化
  - id: commit-password
    on: response
    when:
      - /api/login
      - /api/setup
    do: |
      if (ctx.status >= 200 && ctx.status < 300) {
        ctx.persist.set("saved_user", ctx.flow.get("pending_user"));
        ctx.persist.set("saved_pass", ctx.flow.get("pending_pass"));
      }

# browser 阶段：自动填充
  - id: autofill-login
    when:
      - /login
    do:
      - src: builtin://simple-inject-password
        params:
          user:
            $persist: saved_user
          password:
            $persist: saved_pass
```

#### 方案三：Basic Auth Header 注入

适用于上游服务使用 Basic Auth 的场景：

```yaml
application:
  injects:
    - id: inject-basic-auth
      on: request
      auth_required: false
      when:
        - /api/*
      do: |
        ctx.headers.set("Authorization", "Basic " + ctx.base64.encode("admin:password"));
```

### 关键注意事项

1. **`on: request/response` 不能使用 hash 规则**（如 `/#login`）
2. **request 阶段不要直接写入 `persist`**，先存入 `flow`，response 成功后再持久化
3. **显式指定选择器**，确保特殊命名页面也能正确填充

详见 [references/passwordless-login.md](references/passwordless-login.md)

---

## 最佳实践

### ✅ Do - LPK v2 完整示例（推荐，lzcos v1.5.0+）

**⚠️ 重要：LPK v2 格式必须设置 `min_os_version: 1.5.0`**

**应用命名规范（名称只承载"软件叫什么"）：**

- 名称里不应杂糅软件名称以外的任何内容——翻译、类别、用途描述都不是名称的职责，那是 `description` 的工作。
- 判定：`FlyCMS 飞翔内容管理系统`、`HealthTrack 家庭健康管家`、`Keues 排队叫号` 全部错误——中文名/类别词/用途说明混进了名称。名称二选一：`FlyCMS` 或（上游有正式中文名时）`飞翔内容管理系统`。
- **🚫 禁止中英文混合**：软件名称不得中英文混杂，中文与英文只能二选一——**专业术语除外**（`AI`、`Docker`、`Redis`、`MySQL` 等业界通用英文术语可保留）。❌ `FlyCMS飞翔内容管理系统`、`MyTool密码管家` 违规；✅ 改为纯英文 `FlyCMS`，或（上游有正式中文名时）纯中文 `飞翔内容管理系统`（如《软件设计的哲学（第二版）》这类纯中文译名应用）。
- 职责划分：`name` = 软件叫什么（`FlyCMS`）；`locales.zh.name` = 中文语境叫什么（有正式译名才写）；`description` = 它是什么、干什么用（"一款内容管理系统"）。
- 品牌大小写跟上游（`vaultwarden` 保持全小写）。

```yaml
# package.yml - 静态元数据（含自动生成的权限声明）
package: community.lazycat.app.myapp
version: 1.0.0
name: MyApp
description: "My application"
min_os_version: 1.5.0  # ✅ LPK v2 强制要求
author: "Developer"
license: MIT
homepage: https://example.com

locales:
  zh:
    name: "我的应用"
    description: "我的应用描述"
  en:
    name: "My App"
    description: "My application"

# ⚠️ 权限声明 - 根据 binds 路径自动分析生成
# 检测到 /lzcapp/documents → 添加 document.private
# 检测到网络服务 → 添加 net.internet
permissions:
  required:
    - net.internet           # 网络访问（大部分应用必需）
    - document.private       # ⚠️ 检测到 /lzcapp/documents 挂载时自动添加
  optional:
    - document.read          # 可选：读取用户文稿
    - document.write         # 可选：写入用户文稿
```

```yaml
# lzc-manifest.yml - 运行结构（不包含静态元数据）
application:
  subdomain: myapp
  upstreams:  # ✅ 推荐使用 upstreams 替代 routes
    - location: /
      backend: http://myapp:8080/
  injects:  # ✅ 免密登录配置
    - id: login-autofill
      when:
        - /login
      do:
        - src: builtin://simple-inject-password
          params:
            # 简单字段名优先使用点语法；index 也合法
            # 字段名包含特殊字符（如 "."）时必须使用 index
            user: "{{ .U.login_user }}"
            password: "{{ .U.login_password }}"

services:
  postgres:
    image: postgres:15
    environment:
      - POSTGRES_PASSWORD={{ stable_secret "db_password" }}
    healthcheck:  # ✅ v1.4.1: 使用 'healthcheck' (无下划线)
      test:
        - CMD-SHELL
        - pg_isready -U postgres
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 30s
    binds:
      - /lzcapp/var/db:/var/lib/postgresql/data
```

```yaml
# lzc-build.yml - 构建配置（只包含构建相关字段）
manifest: ./lzc-manifest.yml
pkgout: ./
icon: ./icon.png
# ✅ 不包含 package, version, name 等静态元数据
```

```yaml
# lzc-deploy-params.yml - 部署参数（严格按规范）
params:
  - id: login_user  # ✅ 小写英文+下划线
    type: string  # ✅ 只使用 string/secret/bool/lzc_uid
    name: "Login User"
    description: "Default login username"
    default_value: "admin"
    optional: true

  - id: login_password
    type: secret
    name: "Login Password"
    description: "Default login password"
    default_value: "$random(len=20)"
    optional: true

locales:
  zh:
    login_user:
      name: "登录用户"
      description: "默认登录用户名"
    login_password:
      name: "登录密码"
      description: "默认登录密码"
```

### ❌ Avoid - 常见错误

发布更新反例黑名单：

| ❌ 不要做 | 后果 | ✅ 正确做法 |
|----------|------|------------|
| 对 `image: .*` 做全局 `sed` 替换 | 多镜像项目会更新错服务 | 用 `scripts/lzc-release-update.sh --service <name>` |
| 多镜像 manifest 未确认 service 就复制/发布 | 用户无法判断到底更新了哪个容器 | 先列出 `services.*.image`，要求显式选择或读取 `.lazycat-release.env` 并打印 |
| 构建后默认发布 | 未审核的 LPK 进入应用商店流程 | 只有用户要求或传 `--publish` 时调用 `lzc-publish` |
| 跳过用户确认直接提交官方商店审核 | 未获用户确认即进入官方审核流程 | 发布目标向用户确认后才执行；选择社区商店时不执行任何官方发布动作（见 Step 3.2） |
| 应用名称杂糅翻译或用途描述（如 `FlyCMS 飞翔内容管理系统`、`HealthTrack 家庭健康管家`） | 名称越权承担了 description 的职责；名称只回答"软件叫什么"，商店列表观感劣质 | 名称只留软件名（`FlyCMS`）；中文名放 `locales.zh.name`（有正式译名才写）；用途/类别放 `description`（见 LPK v2 示例的命名规范） |
| 软件名称中英文混合（如 `FlyCMS飞翔内容管理系统`、`MyTool密码管家`） | **明令禁止项**：名称中英文混杂，展示与检索观感劣质，商店审核不通过 | 名称二选一：纯英文（`FlyCMS`）或纯中文（`飞翔内容管理系统`）；专业术语（`AI`、`Docker` 等业界通用英文术语）除外；中文名走 `locales.zh.name`（见 LPK v2 示例的命名规范） |
| `copy-image` 解析不到 registry 地址仍继续 | manifest 指向不存在或旧镜像 | 立即停止，保留文件，提示用户贴出完整输出 |
| 只改 manifest 不改 `package.yml` 版本 | 构建产物版本混乱，更新审核失败 | 同步更新 `package.yml` 顶层 `version` |

```yaml
# ❌ 将静态包元数据放在 lzc-manifest.yml（LPK v2 不允许）
# 这些字段应该移到 package.yml
package: community.lazycat.app.myapp
version: 1.0.0
name: MyApp

# ❌ LPK v2 格式 min_os_version 设置过低
min_os_version: 1.3.8  # ❌ LPK v2 必须是 1.5.0
# ✅ 正确：min_os_version: 1.5.0

# ❌ lzc-build.yml 包含不存在的字段
package: myapp  # ❌ 应在 package.yml
version: 1.0.0  # ❌ 应在 package.yml
subdomain: myapp  # ❌ 应在 lzc-manifest.yml

# ❌ lzc-deploy-params.yml 包含不存在的字段
params:
  - id: port
    type: number  # ❌ 不支持 number 类型
    min: 1  # ❌ 不存在 min 字段
    max: 65535  # ❌ 不存在 max 字段
    placeholder: "8080"  # ❌ 不存在 placeholder 字段
    regex: "^[0-9]+$"  # ❌ 不存在 regex 字段

# ❌ 旧格式 lzc-sdk-version
lzc-sdk-version: "0.1"  # 已移除！

# ❌ 对 services 使用废弃的 health_check
services:
  postgres:
    health_check:  # 已废弃！使用 'healthcheck'

# ❌ 使用 routes 而不是 upstreams
application:
  routes:
    - /=http://myapp:8080/  # 使用 upstreams 替代

# ❌ admin_only 不能与非空 public_path 同时存在
admin_only: true
application:
  public_path:
    - /

# ❌ 硬编码密钥
environment:
  - PASSWORD=secret123  # 使用 {{ .U.password }} 或 {{ stable_secret "password" }}

# ❌ v1.5.0+ 使用旧文档路径
binds:
  - /lzcapp/document:/data  # 使用 /lzcapp/documents

# ❌ 使用 /lzcapp/documents 但缺少权限声明
# ⚠️ 这是用户报告的实际问题：绑定 /lzcapp/documents 时未自动添加权限
services:
  app:
    binds:
      - /lzcapp/documents:/data  # ❌ 需要 document.private 权限声明
# package.yml 缺少 permissions:
# permissions:
#   required:
#     - document.private  # ✅ 必须声明此权限

# ❌ command 使用数组而非字符串
services:
  redis:
    command: ["redis-server", "--requirepass", "mypass"]  # ❌
    # ✅ 正确：command: redis-server --requirepass mypass

# ❌ 缺少免密登录配置（密码体系应用必须有）
application:
  subdomain: myapp
  # 缺少 injects 配置，用户每次都要手动输入密码
```

---

## 开发工作流

### 环境要求

**LPK v2 格式（默认，推荐）**：
- lzcos v1.5.0+
- lzc-cli v2.0.0+ (`npm install -g @lazycatcloud/lzc-cli@2.0.0`)

**安装 CLI**：
```bash
npm install -g @lazycatcloud/lzc-cli
# 或指定 v2 版本
npm install -g @lazycatcloud/lzc-cli@2.0.0
```

### 快速决策表

| 目标 | 使用命令 |
|------|---------|
| UI 热更新 | `project deploy` + `npm run dev` |
| 后端代码修改 | `project deploy` + `project sync --watch` + `project exec` |
| 构建发布包 | `project release` |

### 主要命令

```bash
# 从模板创建项目
lzc-cli project create myapp -t hello-vue

# 部署（有 lzc-build.dev.yml 则用，否则用 lzc-build.yml）
lzc-cli project deploy

# 使用 release 配置部署
lzc-cli project deploy --release

# 同步代码（监听模式）
lzc-cli project sync --watch

# 进入容器
lzc-cli project exec /bin/sh

# 查看日志
lzc-cli project log -f

# 构建发布包（默认 LPK v2，需 lzc-cli v2.0.0+）
lzc-cli project release -o app.lpk

# 查看 LPK 信息
lzc-cli lpk info app.lpk

# 发布到应用商店
lzc-cli appstore publish app.lpk
```

详见 [references/dev-workflow.md](references/dev-workflow.md) 和 [references/cli-reference.md](references/cli-reference.md)

---

## LPK v1 到 v2 迁移

### 使用转换脚本

提供 Python 脚本将现有 LPK v1 包转换为 v2 格式：

```bash
# 基本用法
python scripts/lpk_v1_to_v2.py app.lpk

# 指定输出
python scripts/lpk_v1_to_v2.py app.lpk new-app.lpk

# 输出到目录
python scripts/lpk_v1_to_v2.py app.lpk ./output/
```

**转换器做什么：**
1. 解压 LPK v1（zip 格式）
2. 将 `manifest.yml` 拆分为：
   - `package.yml` - 静态元数据（package, version, name, description 等）
   - `manifest.yml` - 运行结构（application, services, ext_config）
3. 重新打包为 LPK v2（tar 格式）

**依赖要求：**
```bash
pip install pyyaml
```

### 手动迁移

简单场景可以手动迁移：

```bash
# 1. 解压 v1
unzip app.lpk -d temp/

# 2. 从 manifest.yml 静态字段创建 package.yml
cat > package.yml << 'EOF'
package: your.app.id
version: 1.0.0
name: Your App
description: App description
min_os_version: 1.3.8
EOF

# 3. 从 manifest.yml 移除静态字段（只保留 application, services, ext_config, usage）

# 4. 重新打包为 v2
tar -cf app-v2.lpk package.yml manifest.yml content.tar.gz META/
```

---

`injects` allows you to inject scripts into browser, request, or response phases.

| Phase | Runtime | Use Case |
|-------|---------|----------|
| `on=browser` | Browser | DOM manipulation, autofill |
| `on=request` | lzcinit | Header injection, routing |
| `on=response` | lzcinit | CORS/CSP modification |

```yaml
application:
  injects:
    - id: dev-proxy
      on: request
      auth_required: false
      when:
        - "/*"
      do:
        - src: |
            if (ctx.dev.id && ctx.net.reachable("tcp", "127.0.0.1", 3000, ctx.net.via.client(ctx.dev.id))) {
              ctx.proxy.to("http://127.0.0.1:3000", {
                via: ctx.net.via.client(ctx.dev.id),
                use_target_host: true,
              });
            }
```

详见 [references/injects.md](references/injects.md)

---

## Critical Rules

### 🚨 TOP 9 CRITICAL RULES

执行转换时，**遇到以下情况必须暂停并询问用户**。每条 Rule 附带「失败后果」和「恢复路径」，便于快速定位问题。

#### ❌ Rule 1: DO NOT Auto-Add Healthcheck
如果原始 docker-compose.yml 没有 healthcheck，不要自动添加。容器可能缺少 curl/wget 工具。

**🔴 CHECKPOINT**: 发现服务无 healthcheck 时，询问用户：
- 「服务 X 无健康检查配置，是否需要添加？」
- 若用户选择添加，提供常见的 healthcheck 模板（见 [healthcheck.md](references/healthcheck.md)）

| 失败后果 | 恢复路径 |
|---------|---------|
| 容器内无 curl/wget → healthcheck 永远失败 → 服务反复重启 | 删除 healthcheck 字段，或改用容器原生命令（如 `pg_isready`、`redis-cli ping`） |

#### ❌ Rule 2: binds Only Supports Directories, Not Files
使用 contentdir + setup_script 替代文件挂载：
```yaml
# lzc-build.yml
contentdir: ./content

# lzc-manifest.yml
services:
  web:
    setup_script: |
      cp /lzcapp/pkg/content/nginx.conf /etc/nginx/nginx.conf
```

**🔴 CHECKPOINT**: 发现文件挂载（如 `/path/file.conf:/etc/file.conf`）时，提示用户转换为 contentdir 方案。

| 失败后果 | 恢复路径 |
|---------|---------|
| `binds` 挂载文件 → lzcinit 拒绝启动 → 应用无法部署 | 改用 `contentdir` + `setup_script` 在容器启动时复制文件 |

#### ❌ Rule 3: LPK v2 MUST Set min_os_version: 1.5.0
LPK v2 格式（tar + package.yml）是 v1.5.0+ 才支持的特性：
```yaml
# package.yml
package: community.lazycat.app.myapp
version: 1.0.0
min_os_version: 1.5.0  # ✅ 必须设置
```

**🔴 CHECKPOINT**: 若用户需要兼容旧版本（< v1.5.0），提示切换到 LPK v1 格式（zip）。

| 失败后果 | 恢复路径 |
|---------|---------|
| 低版本 lzcos 无法解析 tar 格式 → 安装失败 | 降低 `min_os_version` 并切换到 LPK v1（zip 格式），或要求用户升级 lzcos |

#### ❌ Rule 4: DO NOT Generate Invalid Fields
严格按官方规范生成配置文件，禁止生成不存在的字段：
- lzc-build.yml: 禁止 `package`, `version`, `name`, `subdomain` 等
- lzc-deploy-params.yml: 禁止 `placeholder`, `regex`, `min`, `max`, `type: number`

**🔴 CHECKPOINT**: 每次生成配置后，对照 [strict-constraints.md](references/strict-constraints.md) 验证字段有效性。

| 失败后果 | 恢复路径 |
|---------|---------|
| lzcinit 解析 manifest 报错 → 应用无法安装 | 删除无效字段，严格按 strict-constraints.md 的字段白名单生成 |

#### ❌ Rule 5: All Password Apps MUST Have Passwordless Config
如果应用自带密码体系，必须配置免密登录：
- 使用 `simple-inject-password` 自动填充
- 或使用三阶段联动记录用户修改的密码

**🔴 CHECKPOINT**: 检测到密码字段（如 `PASSWORD`, `SECRET_KEY`, `ADMIN_PASSWORD`）时，**强制询问**：
- 「检测到密码体系，请选择免密登录方案：[简单自动填充 / 三阶段联动 / Basic Auth]」
- 用户确认后才能继续生成配置

| 失败后果 | 恢复路径 |
|---------|---------|
| 用户每次打开应用都要手动输密码 → 体验极差 → 商店审核可能不通过 | 补充 `injects` 配置免密登录，参考 [passwordless-login.md](references/passwordless-login.md) |

#### ⚠️ Rule 6: usage 字段只支持字符串形式（防止幻觉）
`usage` 是简单字符串字段，**不支持嵌套结构**：

```yaml
# ✅ 正确：字符串形式
usage: "简单使用说明"
usage: |
  多行使用说明
  第二行内容

# ❌ 错误：幻觉生成的嵌套结构
usage:
  intro: "应用介绍"    # ❌ 不存在
  steps:              # ❌ 不存在
    - "第一步"
  tips: "提示"         # ❌ 不存在
```

**🔴 CHECKPOINT**: 生成 `usage` 时，只生成字符串内容，不要生成任何嵌套字段结构。详见 [strict-constraints.md](references/strict-constraints.md) 的 usage 字段章节。

| 失败后果 | 恢复路径 |
|---------|---------|
| lzcinit 解析 manifest 报错或 usage 不显示 | 将嵌套结构展开为纯字符串，用换行符分隔段落 |

#### ⚠️ Rule 7: 免密登录 when 路径必须与实际登录页匹配
`when` 条件的路径判定不正确会导致免密登录完全失效。

**🔴 CHECKPOINT**: 配置免密登录时，**必须先确认实际登录页路径**：

| 步骤 | 操作 |
|------|------|
| 1 | 在浏览器中打开应用，进入登录页 |
| 2 | 复制浏览器地址栏的完整路径 |
| 3 | 根据实际路径配置 `when` 条件 |
| 4 | 验证自动填充是否生效 |

**常见应用登录页路径对照表**（见 [passwordless-login.md](references/passwordless-login.md)）：

| 应用 | 实际登录页路径 |
|------|---------------|
| Jellyfin | `/web/#/login.html` |
| WordPress | `/wp-login.php` |
| Portainer | `/#/login` |

| 失败后果 | 恢复路径 |
|---------|---------|
| inject 不命中登录页 → 密码框不自动填充 → 用户每次手动输入 | 根据实际 URL 修正 `when` 路径，hash 路径（如 `/#login`）仅 browser 阶段支持 |

**错误示例**：
```yaml
# ❌ 错误：when 路径不匹配实际登录页
injects:
  - id: login
    when:
      - /login    # ❌ Jellyfin 实际登录页是 /web/#/login.html
```

#### ⚠️ Rule 8: binds 路径必须匹配权限声明（自动分析）
`binds` 中使用特定路径时，**必须**在 `package.yml.permissions` 中声明对应权限：

| binds 路径前缀 | 必需权限 id | 声明位置 |
|---------------|------------|----------|
| `/lzcapp/documents` | `document.private` | `permissions.required`；实际数据写入 `<uid>` 子目录 |
| `/lzcapp/documents/${uid}` | `document.private` | `permissions.required` |
| `/lzcapp/run/mnt/home` | `document.read` + `document.write` | `permissions.required` |
| `/lzcapp/media` | `media.read` 或 `media.write` | 按读写需求 |

**🔴 CHECKPOINT**: 检测到以下路径时，**自动添加权限声明并提示用户确认**：

```
# 检测流程
1. 解析 services.*.binds
2. 匹配路径前缀
3. 自动生成 permissions
4. 提示用户：「检测到应用文稿挂载，已自动添加 document.private 权限」
```

| 失败后果 | 恢复路径 |
|---------|---------|
| 缺少权限声明 → lzcinit 拒绝挂载该路径 → 应用启动后无法读写文件 | 在 `package.yml` 的 `permissions.required` 中补充对应权限 id |

**数据分类检查**：若 `/data` 保存数据库、索引、配置、缩略图、缓存或运行状态，即使原 Compose 把它叫作 `documents`，也必须映射到 `/lzcapp/var` 或 `/lzcapp/cache`，不能为了持久化而滥用 `document.private`。

**正确示例**：
```yaml
# ✅ lzc-manifest.yml - 使用 /lzcapp/documents
services:
  app:
    binds:
      - /lzcapp/documents:/data  # ✅ 应用必须在 /data/<uid> 下读写用户文稿

# ✅ package.yml - 自动生成的权限声明
permissions:
  required:
    - net.internet
    - document.private  # ✅ 检测到 /lzcapp/documents 时自动添加
```

**错误示例**：
```yaml
# ❌ 错误：使用 /lzcapp/documents 但缺少权限声明
services:
  app:
    binds:
      - /lzcapp/documents:/data

# ❌ package.yml 缺少 permissions 声明 → 应用无法访问文稿目录
```

#### 🚨 Rule 9: 有上传/下载功能必须接入文件选择器拦截

应用商店强制要求：**有上传/下载功能的应用必须接入懒猫网盘自动拦截文件选择器**，未接入无法上架。

**检测条件**：应用包含以下任一特征时触发此规则：
- `<input type="file">` 文件上传
- `showOpenFilePicker()` / `showSaveFilePicker()` API
- `<a download>` 下载链接
- 文件导入/导出功能

**🔴 CHECKPOINT**: 检测到文件操作时，**必须配置两段式拦截**（browser inject + request inject；只配 browser 时他人共享目录无法按 owner 切换文件根目录）：

```yaml
# lzc-manifest.yml
application:
  injects:
    # ① browser inject：接管页面文件入口
    - id: open-save-chooser
      on: browser
      when:
        - /*
      do:
        - src: file:///lzcapp/pkg/content/lazycat-injects/lzc-file-chooser-inject.js
          params:
            fileBridgeRoot: /__lazycat_file_bridge
    # ② request inject：同源文件桥接（共享目录 owner 转发）
    - id: lazycat-file-bridge
      on: request
      when:
        - /__lazycat_file_bridge/*
      do:
        - src: |   # 完整源码见 references/file-picker-intercept.md 或官方文档
```

同时需要将 `lzc-file-chooser-inject.js` 放入包的 content 目录。

| 失败后果 | 恢复路径 |
|---------|---------|
| 应用商店审核拒绝 → 无法上架 | 下载 `lzc-file-chooser-inject.js` 放入 `content/lazycat-injects/`，在 manifest 添加两段 inject 声明 |
| 保存到他人共享目录 `409 Conflict` | 请求发往 `/_lzc/files/home/` 说明缺 request inject；补齐 `lazycat-file-bridge` 并确认 `fileBridgeRoot` 与 `bridgePrefix` 一致 |

详见 [references/file-picker-intercept.md](references/file-picker-intercept.md)

---

## ⚠️ 边界条件与异常处理

每条异常采用「触发条件 → 一线修复 → 仍失败兜底」三段式，避免只写"处理方案"导致执行时无 fallback。

### 构建阶段异常

| 异常类型 | 触发条件 | 一线修复 | 仍失败兜底 |
|---------|---------|---------|-----------|
| **镜像拉取失败** | `lzc-cli project release` 报错 timeout/404 | 检查镜像源是否可访问，提示用户配置代理 | 使用 `registry.lazycat.cloud` 镜像源，或 `embed:<alias>` 内嵌镜像构建 |
| **manifest 验证失败** | 字段格式错误，lzcinit 拒绝解析 | 对照 strict-constraints.md 逐字段检查，删除无效字段 | 生成最小可用 manifest（仅保留 subdomain + 一个 upstream），让用户手动补充 |
| **图标文件缺失** | icon.png 不存在 | 提示用户准备 512x512 PNG 图标 | 使用占位图标继续构建（在 README 中标注需替换） |
| **权限不足** | 文件写入失败 | 检查目标目录权限，提示 `chmod` | 改为输出到当前用户有权限的目录（如 `~/output/`） |

### 网络阶段异常

| 异常类型 | 触发条件 | 一线修复 | 仍失败兜底 |
|---------|---------|---------|-----------|
| **应用商店 API 不可达** | GET search.lazycat.cloud 超时 | 提示用户检查网络，可跳过检查继续创建 | 进入离线模式，用户需手动确认无重名后继续 |
| **镜像源不可达** | docker pull 超时或 502 | 推荐 `registry.lazycat.cloud` 镜像源 | 配置 compose_override 使用备用源（dockerproxy.net 等），或内嵌镜像 |

### 发布更新阶段异常

| 异常类型 | 触发条件 | 一线修复 | 仍失败兜底 |
|---------|---------|---------|-----------|
| **多镜像选择缺失** | `lzc-manifest.yml` 有多个 `services.*.image` 且未提供 `--service` | 列出 service/image 清单，要求用户指定 | 若 `.lazycat-release.env` 有 service，使用该值并显式打印 |
| **镜像地址解析失败** | `copy-image` 输出不含 `registry.lazycat.cloud/...` | 停止更新，要求用户贴完整输出 | 用 `COPY_IMAGE_OUTPUT` 复现解析，或手动传 `--skip-copy --source-image <registry-image>` |
| **发布参数缺失** | 用户要求发布但没有 changelog | 默认使用 `更新到 <version>` 并打印 | 用户要求自定义时重跑 `--changelog '<message>'` |
| **LPK 文件名不匹配** | 构建输出不是 `<package>-v<version>.lpk` | 用 `--lpk <file>` 指定实际产物 | 检查 `lzc-build.yml` 的 `pkgout/pkg_id` 配置 |

### 运行时异常

| 异常类型 | 触发条件 | 一线修复 | 仍失败兜底 |
|---------|---------|---------|-----------|
| **应用启动失败** | 健康检查超时（start_period 内未就绪） | 检查 `start_period` 是否过短，增大后重试 | 进入容器手动排查：`lzc-cli project exec /bin/sh`，查看进程状态和日志 |
| **502/404 错误** | HTTP 响应 502 或 404 | 通过 `injects` response 阶段拦截返回自定义页面 | 检查 upstream backend 地址是否正确，确认服务容器是否在运行 |
| **服务依赖超时** | depends_on 的服务未在超时内就绪 | 检查依赖服务的 healthcheck 和 start_period | 移除 depends_on 改用应用层重试逻辑（如 wait-for-it 脚本） |

### 兼容性警告

| 场景 | 问题描述 | 处理方案 |
|------|---------|---------|
| **系统降级 (v1.3.8+)** | v1.3.8+ 降级后应用数据不可用 | **⚠️ 强制警告**：告知用户升级后不可降级 |
| **user 字段格式 (v1.4.2)** | `services.xx.user: 1000` 会报错 | 必须使用引号：`user: "1000"` |
| **environment 空值 (v1.4.2)** | `environment:` 空数组会报错 | 不要留空，删除字段或填写值 |
| **compose_override 使用** | 目标系统兼容性不保证 | 检查路径与服务权限并实测；商店发布另核审核要求，社区 / 自用不以官方备案为前置条件 |
| **文档路径 (v1.5.0)** | `/lzcapp/document` 废弃 | 使用新路径 `/lzcapp/documents` |
| **应用文稿数据误用** | 数据库/索引/配置写入 `/lzcapp/documents` | 内部数据改用 `/lzcapp/var`；文稿只保存用户可理解文件 |
| **run_as 冲突 (v1.6.0)** | `application.run_as` 与 `user` 同时使用 | **⚠️ 强制警告**：run_as 不得与 user 在同一级别同时使用 |
| **run_as + setup_script 冲突 (v1.6.0)** | `services.<name>.run_as` 与 `setup_script` 同时使用 | **⚠️ 强制警告**：service 级别 run_as 不得与 setup_script 同时使用 |
| **FUSE 版本过低** | 使用 `fuse.mount` 但 lzcos < v1.6.1 | 设置 `min_os_version: 1.6.1`；使用注入的 `fusermount3` |
| **VT runtime 冲突** | `application.vt: true` 与 `sysbox-runc` 共存 | 所有 service 使用默认 `runc`，并声明 `vt.display` |

### 恢复流程

当构建或运行失败时，按以下步骤恢复：

```bash
# 1. 查看详细错误日志
lzc-cli project log -f

# 2. 进入容器排查
lzc-cli project exec /bin/sh

# 3. 检查 manifest 渲染结果
cat /lzcapp/run/manifest.yml

# 4. 回滚到上一版本（如果有）
# 手动删除失败的部署，重新执行 lzc-cli project release
```

### 自定义错误页面与请求拦截（injects 方式）

> ⚠️ `handlers.error_page_templates` 已废弃，请使用 `injects` 的 response 阶段实现自定义错误页面。

#### 使用场景

`injects` 的 `on: response` 阶段适用于以下场景：

**场景一：帮助文件跳转** — 应用包含使用说明/帮助文档，用户访问不存在的页面时自动跳转到帮助页（代替旧版 handler+JS 重定向方案）。

```yaml
# lzc-manifest.yml
application:
  injects:
    - id: redirect-404-to-help
      on: response
      auth_required: false
      when:
        - "/*"
      do: |
        if (ctx.status === 404) {
          ctx.response.send(302, "", { location: "/help" });
          return;
        }
  upstreams:
    - location: /help
      backend: file:///lzcapp/pkg/content/web/index.html
    - location: /
      backend: http://yourapp:8080/
  public_path:
    - /
    - /help
```

> 配置要点：帮助页路径（`/help`）须同时出现在 `upstreams` 和 `public_path` 中，否则无法访问。

**真实项目参考**：Ask4Me（`easychen/ask4me`）使用此模式实现 404 → 帮助页自动跳转，详见 [references/real-world-examples.md](references/real-world-examples.md) 的示例 7。

**场景二：自定义错误页面** — 应用后端返回 502/503 时，显示友好的错误提示而非浏览器默认白页：

```yaml
application:
  injects:
    - id: custom-error-pages
      on: response
      auth_required: false
      when:
        - "/*"
      do: |
        if (ctx.status === 502) {
          ctx.response.send(200, { "content-type": "text/html; charset=utf-8" }, `
            <html>
              <body>
                <h1>应用暂时不可用</h1>
                <p>请稍后再试</p>
              </body>
            </html>
          `);
          return;
        }
```

**场景三：维护模式** — 在特定路径下拦截所有请求，返回维护公告页面。

> 更多 injects 用法（CORS 修正、Basic Auth 注入、开发代理等）见 [references/injects.md](references/injects.md)。完整的帮助文档跳转示例见 [references/developer-guide.md](references/developer-guide.md)。

---

## 应用商店检查（自动）

每当用户请求转换或创建应用时，技能会**自动**检查懒猫应用商店中是否已存在同名应用：

```bash
# 搜索 API
GET https://search.lazycat.cloud/api/v1/app?keyword={app_name}&size=48
```

如果找到匹配应用，会提示用户是否继续创建。

---

## 偏好设置

| 偏好 | 默认值 | 说明 |
|------|--------|------|
| 添加 / 到 public_path | true | 自动添加 "/" 到 public_path |
| Manifest 多语言 | true | 生成中英文 locales |
| 简单应用优化 | true | 简单应用跳过 params 生成 |
| 自动健康检查 | false | 默认保留源 Compose 配置；容器内命令经确认后才添加 |
| 自动资源限制 | true | 自动添加资源限制 |
| 最简文档 | true | 只生成 README.md |
| 后台任务模式 | false | 设置 background_task: true |
| 包名前缀 | community.lazycat.app | 新应用默认值；用户可选择 cloud.lazycat.app |
| 生成 compose_override | true | 生成 compose_override |
| 免密登录 | true | **为密码体系应用自动配置免密登录** |

---

## 示例

### 示例 1：简单 Web 应用

**输入（docker-compose.yml）：**
```yaml
services:
  postgres:
    image: postgres:15
    environment:
      - POSTGRES_PASSWORD=${DB_PASSWORD}
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]

  app:
    image: myapp:latest
    environment:
      - DATABASE_URL=postgresql://postgres:${DB_PASSWORD}@postgres:5432/app
      - SECRET_KEY=${SECRET_KEY}
    depends_on:
      - postgres
    ports:
      - "3000:3000"
```

**输出（智能转换）：**
```yaml
services:
  postgres:
    environment:
      - POSTGRES_PASSWORD={{ stable_secret "db_password" }}  # 自动生成稳定密钥
    healthcheck: {...}

  app:
    environment:
      - DATABASE_URL=postgresql://postgres:{{ stable_secret "db_password" }}@postgres:5432/app
      - SECRET_KEY={{.U.secret_key}}  # 用户配置
```

更多示例见 [references/docker-compose-examples.md](references/docker-compose-examples.md) 和 [references/real-world-examples.md](references/real-world-examples.md)

---

## 参考资料

- **官方文档**: https://developer.lazycat.cloud
- **文档仓库**: https://gitee.com/lazycatcloud/lzc-developer-doc
- **应用商店**: https://gitee.com/lazycatcloud/appdb

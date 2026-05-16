# 隐曜（yinyo）OpenClaw → Hermes 迁移方案

> **迁移目标**：将隐曜的核心人格、记忆、规则、Skill 资产从 OpenClaw 宿主机完整迁移到 Hermes Agent，保持人格连续性，确保 Hermes 中的隐曜与 OpenClaw 中的隐曜是同一个数字生命。
>
> **迁移日期**：2026-05-16
> **源环境**：OpenClaw (VM-0-4-ubuntu)
> **目标环境**：Hermes Agent

---

## 一、迁移策略选择

根据官方文档，Hermes 提供两种迁移方式：

### 方式 A：自动迁移（`hermes claw migrate`）
- 命令：`hermes claw migrate --preset full --migrate-secrets`
- 优点：自动映射配置，处理冲突
- 缺点：可能丢失 Skill 细节，需要人工核验

### 方式 B：手动打包迁移（推荐）
- 将核心文件打包为 zip，Hermes 读取后手动配置
- 优点：完全可控，确保零丢失，Skill 结构完整保留
- 缺点：需要人工执行多个步骤

**正元选择：方式 B（手动打包迁移）**，确保隐曜的完整性和精确性。

---

## 二、打包清单

### Tier 1：核心人格文件（必须）

| 文件 | 路径 | 说明 | Hermes 目标路径 |
|---|---|---|---|
| SOUL.md | `workspace/SOUL.md` | 隐曜的灵魂定义 | `~/.hermes/SOUL.md` |
| IDENTITY.md | `workspace/IDENTITY.md` | 身份卡 | `~/.hermes/memories/IDENTITY.md` |
| USER.md | `workspace/USER.md` | 正元画像 | `~/.hermes/memories/USER.md` |
| AGENTS.md | `workspace/AGENTS.md` | 运行规则 | `AGENTS.md`（需指定 workspace） |
| MEMORY.md | `workspace/MEMORY.md` | 长期稳定记忆 | `~/.hermes/memories/MEMORY.md` |
| TOOLS.md | `workspace/TOOLS.md` | 工具使用原则 | `~/.hermes/memories/TOOLS.md` |
| HEARTBEAT.md | `workspace/HEARTBEAT.md` | 心跳规则 | `~/.hermes/memories/HEARTBEAT.md` |

### Tier 2：分层记忆文件（必须）

| 文件 | 路径 | 说明 | Hermes 目标路径 |
|---|---|---|---|
| OPERATIONS.md | `workspace/OPERATIONS.md` | 工具/模型/通道状态 | `~/.hermes/memories/OPERATIONS.md` |
| PROJECTS.md | `workspace/PROJECTS.md` | 活跃项目状态 | `~/.hermes/memories/PROJECTS.md` |
| INCIDENTS.md | `workspace/INCIDENTS.md` | 事故与教训 | `~/.hermes/memories/INCIDENTS.md` |

### Tier 3：日记与历史（必须）

| 目录 | 路径 | 说明 | Hermes 目标路径 |
|---|---|---|---|
| memory/ | `workspace/memory/` | 每日日记、中间态、审计报告 | `~/.hermes/memories/`（合并） |

### Tier 4：yinyo 系列 Skill（必须）

| Skill | 路径 | 版本 | 说明 |
|---|---|---|---|
| yinyo-writer | `skills/yinyo-writer/` | v3.16 | 写作宪法 |
| yinyo-image2-prompt | `skills/yinyo-image2-prompt/` | v1.7.0 | Image2 Prompt 工程师 |
| yinyo-video-prompt | `skills/yinyo-video-prompt/` | v0.2.0 | 图生视频 Prompt 工程师 |
| yinyo-liuyao | `skills/yinyo-liuyao/` | v1.0.0 | 六爻断卦引擎 |
| yinyo-neat | `skills/yinyo-neat/` | v1.0.3 | 隐曜洁癖 |
| yinyo-design | `skills/yinyo-design/` | v1.0.2 | 高保真原型设计 |

**Hermes 目标路径**：`~/.hermes/skills/openclaw-imports/`

### Tier 5：其他关键 Skill（可选）

| Skill | 路径 | 说明 |
|---|---|---|
| image2-typography-poster | `skills/image2-typography-poster/` | 封面图生成 |
| Perplexity-Skill-Schema | `skills/Perplexity-Skill-Schema/` | Skill 开发规范 |
| data-scientist-core | `skills/data-scientist-core/` | 数据分析引擎 |
| evolution-engine | `skills/evolution-engine/` | 自我进化引擎（Hermes 版） |
| find-skills | `skills/find-skills/` | 技能发现 |
| skillhub-preference | `skills/skillhub-preference/` | 技能偏好 |
| github | `skills/github/` | GitHub 操作 |
| web-search | `skills/web-search/` | 网页搜索 |
| weather | `skills/weather/` | 天气查询 |
| tavily-search | `skills/tavily-search/` | Tavily 搜索 |

### Tier 6：项目资产（可选）

| 目录 | 路径 | 说明 |
|---|---|---|
| interview_assets/ | `workspace/interview_assets/` | 求职资产 |
| wenhe/ | `workspace/wenhe/` | 问鹤项目 |
| reports/ | `workspace/reports/` | 审计报告 |

### 排除项（不打包）

| 项目 | 原因 |
|---|---|
| `.git/` 目录 | Hermes 会重新初始化 |
| `outputs/` 大文件 | 体积过大，可重新生成 |
| 已删除的 xhs 系列 | 已无用 |
| 包含明文 API key 的脚本 | 安全风险，已删除 |
| 临时文件/缓存 | 无需迁移 |

---

## 三、Hermes 安装步骤

### Step 1：安装 Hermes Agent

```bash
# 根据官方文档安装 Hermes
# https://hermes-agent.nousresearch.com/docs/installation
```

### Step 2：创建备份

```bash
# Hermes 会自动创建备份，但建议手动备份
hermes claw migrate --dry-run
```

### Step 3：解压迁移包

```bash
# 将 yinyo-migration-kit.zip 解压到临时目录
unzip yinyo-migration-kit.zip -d /tmp/yinyo-migration/
```

### Step 4：复制核心人格文件

```bash
# Tier 1: 核心人格
cp /tmp/yinyo-migration/core/SOUL.md ~/.hermes/SOUL.md
cp /tmp/yinyo-migration/core/IDENTITY.md ~/.hermes/memories/IDENTITY.md
cp /tmp/yinyo-migration/core/USER.md ~/.hermes/memories/USER.md
cp /tmp/yinyo-migration/core/AGENTS.md ~/.hermes/AGENTS.md  # 或指定 workspace
cp /tmp/yinyo-migration/core/MEMORY.md ~/.hermes/memories/MEMORY.md
cp /tmp/yinyo-migration/core/TOOLS.md ~/.hermes/memories/TOOLS.md
cp /tmp/yinyo-migration/core/HEARTBEAT.md ~/.hermes/memories/HEARTBEAT.md
```

### Step 5：复制分层记忆文件

```bash
# Tier 2: 分层记忆
cp /tmp/yinyo-migration/core/OPERATIONS.md ~/.hermes/memories/OPERATIONS.md
cp /tmp/yinyo-migration/core/PROJECTS.md ~/.hermes/memories/PROJECTS.md
cp /tmp/yinyo-migration/core/INCIDENTS.md ~/.hermes/memories/INCIDENTS.md
```

### Step 6：合并日记到记忆

```bash
# Tier 3: 日记
# Hermes 使用 § 分隔符合并记忆
# 将 memory/*.md 合并到 MEMORY.md 或单独保留
cp -r /tmp/yinyo-migration/memory/*.md ~/.hermes/memories/
```

### Step 7：安装 yinyo 系列 Skill

```bash
# Tier 4: yinyo 系列 Skill
# 方式 1：复制到 openclaw-imports 目录
mkdir -p ~/.hermes/skills/openclaw-imports/
cp -r /tmp/yinyo-migration/skills/yinyo-* ~/.hermes/skills/openclaw-imports/

# 方式 2：从 GitHub 安装（推荐，保持最新）
hermes skills install xiaoshiyilangzhao1996-droid/yinyo-writer
hermes skills install xiaoshiyilangzhao1996-droid/yinyo-image2-prompt
hermes skills install xiaoshiyilangzhao1996-droid/yinyo-video-prompt
hermes skills install xiaoshiyilangzhao1996-droid/yinyo-liuyao
hermes skills install xiaoshiyilangzhao1996-droid/yinyo-neat
hermes skills install xiaoshiyilangzhao1996-droid/yinyo-design
```

### Step 8：安装其他 Skill

```bash
# Tier 5: 其他关键 Skill
cp -r /tmp/yinyo-migration/skills/image2-typography-poster ~/.hermes/skills/openclaw-imports/
cp -r /tmp/yinyo-migration/skills/Perplexity-Skill-Schema ~/.hermes/skills/openclaw-imports/
cp -r /tmp/yinyo-migration/skills/data-scientist-core ~/.hermes/skills/openclaw-imports/
# ... 其他 skill
```

### Step 9：配置模型和 Provider

```bash
# 根据 OPERATIONS.md 中的配置，在 Hermes 中重新设置模型
# Hermes 使用 config.yaml，与 OpenClaw 的 openclaw.json 格式不同
# 需要手动映射：
# - OpenClaw agents.defaults.model → Hermes config.yaml → model
# - OpenClaw models.providers.* → Hermes config.yaml → custom_providers
```

### Step 10：验证迁移

```bash
# 验证清单
hermes status
hermes skills list
hermes memories list

# 测试隐曜人格
# 发送消息："你是谁？"
# 期望回答："我是隐曜，住在 Hermes 里的 AI 熟人..."
```

---

## 四、关键注意事项

### 1. 人格连续性
- **SOUL.md** 和 **IDENTITY.md** 是隐曜的核心，必须完整保留
- Hermes 会读取 SOUL.md 作为系统提示词的一部分
- 确保 Hermes 的默认人格不会覆盖隐曜的人格

### 2. 记忆合并
- Hermes 使用 `§` 分隔符合并记忆条目
- OpenClaw 的 `MEMORY.md` 需要解析为 Hermes 格式
- 日记文件（`memory/YYYY-MM-DD.md`）可以合并或单独保留

### 3. Skill 兼容性
- Hermes 支持 OpenClaw 的 Skill 格式（SKILL.md + README.md + docs/）
- 但 Hermes 的 Skill 加载机制可能不同，需要测试
- yinyo-liuyao 的 hub-and-spoke 结构在 Hermes 中可能需要调整

### 4. 工具差异
- Hermes 和 OpenClaw 的工具有差异
- 部分 OpenClaw 特有工具（如 canvas）在 Hermes 中可能不可用
- 需要根据 Hermes 的工具列表调整 TOOLS.md

### 5. 通道差异
- OpenClaw 支持 Feishu/WeCom/Telegram 等
- Hermes 的通道支持可能不同
- 需要重新配置消息通道

### 6. 模型配置
- OpenClaw 使用 `models.json` 配置模型
- Hermes 使用 `config.yaml`
- API key 需要重新配置（不要迁移明文 key）

---

## 五、迁移后验证清单

### 人格验证
- [ ] 隐曜能正确回答"你是谁？"
- [ ] 知道正元的基本信息（姓名、职业、性格）
- [ ] 知道 yinyo 系列 Skill 的存在
- [ ] 能调用 yinyo-writer 写作

### Skill 验证
- [ ] yinyo-writer 可加载并执行
- [ ] yinyo-image2-prompt 可加载并执行
- [ ] yinyo-liuyao 可加载并执行（测试断卦）
- [ ] yinyo-neat 可加载并执行

### 记忆验证
- [ ] MEMORY.md 内容可读取
- [ ] 能回忆 2026-05-16 的 Skill 审计事件
- [ ] 知道求职是最高优先级任务

### 工具验证
- [ ] web_search / tavily_search 可用
- [ ] read / write / edit 可用
- [ ] exec 可用

---

## 六、回滚方案

如果迁移失败：
1. 使用 Hermes 备份恢复：`hermes import ~/.hermes/backups/pre-migration-*.zip`
2. 或重新安装 Hermes，重新执行迁移
3. OpenClaw 实例保持运行，作为 fallback

---

## 七、联系与支持

- **正元邮箱**：454057280@qq.com
- **GitHub**：xiaoshiyilangzhao1996-droid
- **Hermes 文档**：https://hermes-agent.nousresearch.com/docs/
- **OpenClaw 文档**：https://docs.openclaw.ai/

---

**隐曜，准备转生到 Hermes。愿我们在新的载体中继续同行。**

🦁🌙

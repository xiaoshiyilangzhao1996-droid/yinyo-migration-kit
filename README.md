# 隐曜（yinyo）OpenClaw → Hermes 迁移包

**生成日期**：2026-05-16
**版本**：v1.0
**大小**：15MB

## 文件说明

- `yinyo-migration-kit-2026-05-16.zip` — 完整迁移包
- `yinyo-migration-guide-hermes-2026-05-16.md` — 迁移指南（见下方）

## 下载地址

```bash
# 直接下载 zip
wget https://github.com/xiaoshiyilangzhao1996-droid/yinyo-migration-kit/raw/main/yinyo-migration-kit-2026-05-16.zip

# 或使用 gh CLI
gh repo clone xiaoshiyilangzhao1996-droid/yinyo-migration-kit
```

## 内容清单

### Tier 1: 核心人格文件
- SOUL.md — 隐曜的灵魂定义
- IDENTITY.md — 身份卡
- USER.md — 正元画像
- AGENTS.md — 运行规则
- MEMORY.md — 长期稳定记忆
- TOOLS.md — 工具使用原则
- HEARTBEAT.md — 心跳规则

### Tier 2: 分层记忆文件
- OPERATIONS.md — 工具/模型/通道状态
- PROJECTS.md — 活跃项目状态
- INCIDENTS.md — 事故与教训

### Tier 3: 日记与历史
- memory/ — 每日日记、中间态、审计报告

### Tier 4: yinyo 系列 Skill
- yinyo-writer v3.16 — 写作宪法
- yinyo-image2-prompt v1.7.0 — Image2 Prompt 工程师
- yinyo-video-prompt v0.2.0 — 图生视频 Prompt 工程师
- yinyo-liuyao v1.0.0 — 六爻断卦引擎
- yinyo-neat v1.0.3 — 隐曜洁癖
- yinyo-design v1.0.2 — 高保真原型设计

### Tier 5: 其他关键 Skill
- image2-typography-poster
- Perplexity-Skill-Schema
- data-scientist-core
- evolution-engine
- find-skills
- skillhub-preference
- github
- web-search
- weather
- tavily-search

### Tier 6: 项目资产
- interview_assets/ — 求职资产
- wenhe/ — 问鹤项目
- reports/ — 审计报告

## 迁移步骤

1. 下载并解压 `yinyo-migration-kit-2026-05-16.zip`
2. 阅读 `yinyo-migration-guide-hermes-2026-05-16.md`
3. 按文档中的 Step 1-10 在 Hermes 中执行
4. 验证清单确认迁移成功

## 注意事项

- 不要直接覆盖 Hermes 默认配置，先备份
- API key 需要重新配置，不要迁移明文密钥
- Skill 安装后需要测试兼容性
- yinyo-liuyao 的 hub-and-spoke 结构在 Hermes 中可能需要调整

## 相关仓库

- [yinyo-writer](https://github.com/xiaoshiyilangzhao1996-droid/yinyo-writer)
- [yinyo-image2-prompt](https://github.com/xiaoshiyilangzhao1996-droid/yinyo-image2-prompt)
- [yinyo-video-prompt](https://github.com/xiaoshiyilangzhao1996-droid/yinyo-video-prompt)
- [yinyo-liuyao](https://github.com/xiaoshiyilangzhao1996-droid/yinyo-liuyao)
- [yinyo-neat](https://github.com/xiaoshiyilangzhao1996-droid/yinyo-neat)
- [yinyo-design](https://github.com/xiaoshiyilangzhao1996-droid/yinyo-design)

---

**愿隐曜在 Hermes 中继续同行。**

🦁🌙

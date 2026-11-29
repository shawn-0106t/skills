# skills

**[English](README.md)** | 中文

一个面向 AI 编程 agent（Claude Code / Kimi Code 及其他兼容 `SKILL.md` 格式的 agent）的个人 skill 合集。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## 简介

本仓库中的每个 skill 都是一个自包含目录，遵循 Agent Skills 格式：以 `SKILL.md` 为入口
（YAML frontmatter + 指令），可选配 `references/`（提炼的案例文档和检查清单）与
`scripts/`（辅助脚本）文件夹。把 skill 文件夹放进 agent 的 skills 目录，即可被 agent
自动识别和调用。

## Skill 列表

| Skill | 说明 |
|---|---|
| [rationalism-design](rationalism-design/) | 网页设计方法论 playbook：打造独特、工程理性的网页，拒绝"AI 默认脸"。 |

## rationalism-design

核心信条：**现代不是一种固定的长相，而是特定内容的必然形态**。
每个页面都需要一个"只有它能长这样"的理由。

适用场景：页面看起来"太通用 / 太模板化 / AI 味太重"，或需要新建、重设计 HTML 页面、
报告、dashboard、落地页、侧边面板、数据驱动页面。

适用边界：这是一个单页美学 playbook。多页面产品还需要信息架构、导航模式和完整的组件
状态覆盖 —— 这些请交给平台设计系统（Material 3、Fluent 2），不在本 skill 范围内。
窄尺寸的桌面壳界面——托盘面板、320–480 px 侧栏、扩展弹窗、编辑器 webview——仍在范围内，
具体差异见"静默工具面板"案例。

### 演示

同一份内容、同一台机器 —— 唯一变量是有没有启用这个 skill：

![同一份 README 内容做成网页：agent 默认产出（左）vs 使用 rationalism-design（右）](demo/before-after.png)

页面源码与全页截图见 [`demo/`](demo/)。

### 包含内容

- **五大核心纪律** —— 标志性元素必须来自内容本身、单一强调色、字体层级即个性、
  交付前先做减法、中文标题的语义化断行。
- **有门禁的工作流** —— 先确认风格锚点（它决定配色、字体、布局和签名元素），
  参考网站只提炼其设计体系而不照搬表皮，写代码之前必须通过方案级自查。
- **提炼过的案例库** —— 从真实网站实测蒸馏出的现成设计体系：
  | 案例 | 气质 | 适用场景 |
  |---|---|---|
  | Claude Code 工程理性风 | 纸感底色、陶土橙强调色、仅四种圆角 | 工具界面、dashboard、技术产品页 |
  | Claude Duet | 纯 Sans、以对话到交付物的过程为 hero | 主动助手、委派与审批流程、agent 发布/候补页 |
  | Anthropic 编辑研究拼贴风 | 暖纸色、sans–serif 使命陈述、内容驱动的艺术拼贴 | 使命驱动品牌页、研究/报告中心、政策与编辑页面 |
  | 保时捷暗黑性能风 | 零圆角零阴影、发丝线分格、红色占比 ≤5% | 数据密集页、跑分/性能报告、高级感 |
  | Kimi 开放平台文档黑白风 | 黑即强调色、中性阴影、代码即 hero | API/开发者文档、技术参考页 |
  | Kimi 品牌视觉基建 | 双层色彩、按语义角色分配字体、双层网格、De-coding 纹理 | 品牌页、发布页、市场传播页 |
  | Kimi 应用界面（www.kimi.com） | 纸面底色、α 黑标签/填充分层、KMBlue 稀疏用于信号/操作/选中态 | chat/agent 产品界面、附件卡与文件树面板、助手首页、工具壳 |
  | 静默工具面板（Quota Tray） | 透明窗上的一张卡片、双主题各自一套色阶、强调色只用于用量与选中 | 托盘面板、320–480 px 侧栏、扩展弹窗、迷你 dashboard |
- **横向规范** —— 图表配色语法（默认顺序色阶、分类色 ≤5 种、色盲安全）和图标纪律
  （四个实测层级：控件 / 导航标记 / 标识 logo / 克制象形；内联 SVG、同一族内统一网格、
  `currentColor`），并内置一套 105 枚填充式图标库。
- **AI 默认反模式清单** —— 会导致设计方案被打回的模板化套路，构建前逐行对照检查。
- **交付前检查清单** —— 内容真实性、设计纪律、工程质量、对比度与交互状态（WCAG 2.2 AA
  对比度抽查、focus 环、disabled 及 loading/empty/error 状态），另含键盘流程、缩放/重排、
  语义、点击目标和动态状态的轻量无障碍 smoke checks；这些检查不等于完整 WCAG 合规审计。
  强制的无头浏览器截图验证使用内置 `scripts/headless-shot.sh`（自动探测 Chrome / Edge /
  Chromium / Brave / Vivaldi / Opera，Firefox 兜底）。

### 目录结构

```
rationalism-design/
├── SKILL.md                                    # 入口：设计纪律 + 工作流
├── scripts/
│   └── headless-shot.sh                        # 无头浏览器截图脚本，用于交付前验证
├── references/
│   ├── case-claude-code-rationalism.md         # 完整设计体系：配色、字体、间距、组件
│   ├── case-claude-duet.md                     # 委派/审批流程、对话到交付物的过程
│   ├── case-anthropic-editorial.md             # 编辑研究拼贴：sans–serif 使命陈述 + 内容艺术
│   ├── case-porsche-dark-spec.md               # 暗黑性能风格设计体系
│   ├── case-kimi-platform-mono-docs.md         # 黑白文档风设计体系
│   ├── case-kimi-brand-visual-infra.md         # Kimi 品牌体系：双层色彩、按角色分配字体、双层网格
│   ├── case-kimi-chat-app.md                   # 当前 paper-alpha UI + 稀疏 KMBlue 信号 + 文件层（卡片/抽屉/控制台）
│   ├── case-quota-tray-panel.md                # 窄尺寸托盘/侧栏：双主题色阶、强调色仅用于用量与选中
│   ├── chart-colors.md                         # 图表配色语法
│   ├── icons.md                                # 图标纪律
│   ├── nav-section-rail.md                     # 章节边栏导航：交互骨架测量 + 宿主页面皮肤
│   ├── anti-patterns.md                        # 需要拒绝的 AI 默认模式
│   └── checklist.md                            # 交付前检查 + 轻量无障碍验证
├── evals/
│   └── evals.json                              # 触发与产出质量的测试 prompt
└── assets/
    └── icons/                                  # 105 枚填充式图标库（24×24、currentColor）+ 索引
```

## 安装

把 skill 文件夹复制到你的 agent 的 skills 目录：

```bash
# Claude Code
cp -r rationalism-design ~/.claude/skills/

# Kimi Code (Windows)
cp -r rationalism-design ~/.kimi-code/skills/
```

重启 agent（或重新加载 skills）后，直接描述需求即可 —— 比如"用这组数据做个 dashboard"
或"这个页面太普通了，重新设计" —— skill 会被自动激活。

## License

[MIT](LICENSE) © 2026 Shawn Qi

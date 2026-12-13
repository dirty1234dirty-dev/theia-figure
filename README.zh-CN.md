<p align="center">
  <img src="assets/banner.jpg" alt="Theia Figure — Mousai Atelier 04" width="100%">
</p>

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/theia-figure"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-theia--figure-0D1117?style=flat-square&logo=github&logoColor=white"></a>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=theia-figure"><img alt="OLITHM" src="https://img.shields.io/badge/OLITHM-olithm.com-22D3EE?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <img alt="Agent Skill" src="https://img.shields.io/badge/Agent%20Skill-Mousai%20Atelier-8B5CF6?style=flat-square">
  <img alt="AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-3DA639?style=flat-square">
</p>

<p align="center"><a href="README.md">English</a> · <a href="README.zh-TW.md">繁體中文</a> · <b>简体中文</b></p>

<!-- community-badges:start -->
<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/theia-figure/graphs/contributors"><img alt="Contributors" src="https://img.shields.io/github/contributors/dirty1234dirty-dev/theia-figure?style=flat-square"></a>
  <a href="CONTRIBUTING.md"><img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-8B5CF6?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/theia-figure/discussions"><img alt="Discussions" src="https://img.shields.io/badge/discussions-open-4F9DFF?style=flat-square&logo=github"></a>
  <a href="https://www.olithm.com/me"><img alt="Sponsor OLITHM" src="https://img.shields.io/badge/sponsor-OLITHM-8B5CF6?style=flat-square"></a>
</p>
<!-- community-badges:end -->

# Theia Figure · 论文配图工作台

> Mousai Atelier（缪思工坊）系列第 04 个项目 · 由 [OLITHM](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=theia-figure) 制作。


从分析、定风格、写规格、出图、审核，到可选的可编辑 PPT。一张图一个流程，不靠运气。

## OlithmRouter · 统一 LLM API 中转站

<div align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=theia-figure">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/router-banner-dark.png">
      <img src="assets/router-banner-light.png" alt="OlithmRouter — 统一 LLM API 中转站：一个 Key 接入 GPT、Claude、Gemini" width="100%">
    </picture>
  </a>
</div>

本系列技能由 OLITHM 制作与维护；Agent 要稳定跑起来，还需要一个可靠的模型入口。[**OlithmRouter**](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=theia-figure) 是 OLITHM 自营的 **统一 LLM API 中转站**：**一个 API Key、一个 Base URL**，同一个域名原生支持 **OpenAI、Anthropic、Gemini** 三种协议，接入 GPT、Claude、Gemini、Grok、DeepSeek、GLM、Kimi 等模型。Codex、Claude Code、Gemini CLI、OpenCode 只改一行 Base URL 即可使用；稳定分组可用率 99%+，上游真出错才自动切换，模型绝不降级，按量计费、逐条可查。

<p>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=theia-figure"><img alt="官网" src="https://img.shields.io/badge/%E5%AE%98%E7%B6%B2-olithm.com-4F9DFF?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <a href="https://olithm.com/models?utm_source=github&utm_medium=repo&utm_campaign=theia-figure"><img alt="模型广场" src="https://img.shields.io/badge/%E6%A8%A1%E5%9E%8B%E5%BB%A3%E5%A0%B4-%E5%8D%B3%E6%99%82%E5%83%B9%E6%A0%BC-2EA043?style=flat-square"></a>
  <a href="https://olithm.com/docs?utm_source=github&utm_medium=repo&utm_campaign=theia-figure"><img alt="API 文档" src="https://img.shields.io/badge/API%20%E6%96%87%E6%AA%94-%E5%BF%AB%E9%80%9F%E9%96%8B%E5%A7%8B-0A84FF?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect"><img alt="Windows 客户端" src="https://img.shields.io/badge/Windows%20%E5%AE%A2%E6%88%B6%E7%AB%AF-%E4%B8%80%E9%8D%B5%E9%85%8D%E7%BD%AE-0078D4?style=flat-square&logo=windows&logoColor=white"></a>
</p>

---

## 这是什么

Theia Figure 是一个独立的 Agent Skill，处理学术图表的完整链路：

- **先想清楚再画**：把「读者要读懂什么」写成一句任务，再决定证据结构。
- **规格先行**：用图稿契约固定节点、闸口、箭头与输出参数，让图可重画、可审核。
- **风格有依据**：四种内置视觉语言加 reference-adapt，第一次出图前先看六个预览。
- **审核可追溯**：每个节点与箭头都有 pass／fail／unverified，记录绑定文件哈希。
- **必要时可编辑**：已验收的示意图可拆层转成 PPTX，文本是真文本框。

适合：研究生、实验室成员、科研工程师、需要制作方法图与结果图的技术写作者。

不适合：只要写论文正文或审稿回复、只要跑统计检定、品牌海报与商业演示文稿、需要重制他人受版权保护图版的工作。

## 30 秒安装

把整个文件夹放进 Agent 的 skills 目录，并改名为技能名 `theia-figure`。

```bash
# 取得项目
git clone https://github.com/dirty1234dirty-dev/theia-figure.git

# Claude Code
mkdir -p "$HOME/.claude/skills"
cp -R theia-figure ~/.claude/skills/theia-figure

# Codex
mkdir -p ~/.codex/skills
cp -R theia-figure ~/.codex/skills/theia-figure

# OpenCode（项目内）
mkdir -p .opencode/skills
cp -R theia-figure .opencode/skills/theia-figure
```

其他支持 Agent Skills 的客户端（Cursor、Gemini CLI、Qoder、Hermes 等），把文件夹放进它的 skills 目录即可，路径以官方文档为准。安装后开新会话，直接描述需求，Agent 会依 `description` 自动加载。

不需要 npm、npx 或任何套件管理器；这个技能没有运行期依赖。

## 快速开始

```text
帮我把方法章节画成期刊风格示意图
这组实验数据要做成统计图和热图，投 Nature 风格
检查这张机制图的箭头和文本有没有画错
```

第一句会走完整流程；第二句会先验数据再套统计规则；第三句只做审核，不动原图。

## 演示

<p align="center">
  <a href="assets/demo.mp4"><img src="assets/demo.webp" alt="Theia Figure 15 秒自动播放演示" width="100%"></a>
</p>

960×540、20 fps 的 WebP 会自动循环播放；[点击打开有声 MP4](assets/demo.mp4)（1280×720，附原创环境音）。

画面为以生成式工具制作的原创示意，用来说明工作流与交付型态；视频由主视觉的慢速运镜、功能字幕与进度条构成，不是实际软件接口，也不含第三方商标图像或素材。

## 自动触发怎么运作

Agent 启动时只读 `name` 与 `description`。Theia Figure 的描述包含三层信号：

1. 能力：学术图规划、图稿契约、示意图、统计图、热图、审核、可编辑 PPT。
2. 英文意图：academic figure、mechanism diagram、heatmap、figure audit、editable PPTX。
3. 触发词：论文配图、科研绘图、学术图表、示意图、统计图、热图、图稿契约、FigureContract、期刊风格、期刊规范、机制图、箭头、nature 等。

要缩小触发范围，改 `SKILL.md` 的 description 即可，不必动工作流。要避免误触发，把「海报」「演示文稿」「品牌」这类词从描述移除，或在描述末尾补一句「不处理商业视觉设计」。若只想手动调用，把技能放在项目目录并在对话中明确说「使用 theia-figure」。

## 工作流

| 阶段 | 产出 | 完成条件 |
|---|---|---|
| 1 材料审计 | 来源清单、已知／推测标记 | 每个节点与箭头都有来源 |
| 2 读者问题 | 一句问题、一句结论 | 不超出材料支持范围 |
| 3 证据结构 | 主结构、焦点、阅读动线 | 只有一个主结构 |
| 4 定风格 | style_choice、style_origin | 已确认或已记录参考来源 |
| 5 写规格 | figure-contract.json | key 唯一、连接两端存在 |
| 6 生成 | PNG／SVG | 尺寸、DPI、格式符合规格 |
| 7 审核 | review.json | 哈希绑定、无未说明 fail |
| 8 修正重审 | 新版本与新记录 | 旧 PASS 已作废 |
| 9 交付 | 图、规格、记录、可选 PPT | 文件名与版本可重现 |

## 目录结构

```text
theia-figure/
├── SKILL.md                        # 自动触发入口与九步工作流
├── README.md                     # English guide
├── README.zh-TW.md               # 你在读的这一页
├── README.zh-CN.md               # 简体中文版
├── LICENSE                         # AGPL-3.0
├── assets/
│   ├── banner.jpg              # 1600×500 系列 banner
│   ├── demo.png                    # 1792×1024 主视觉
│   ├── demo.mp4                    # 15 秒、720p 演示视频（有声）
│   └── demo.webp                    # 15 秒自动播放 WebP（20 fps）
├── references/
│   ├── figure-contract.md          # 读者问题、画布、图稿契约与连接闸口
│   ├── style-profiles.md           # 四种风格、六个预览、期刊与统计规则
│   └── review-and-pptx.md          # 审核记录、重审规则、PPT 拆层
└── examples/
    ├── prompts.md                  # 六条会路由到本技能的 prompt
    └── figure-contract.example.json  # 虚构示例规格，可直接拷贝
```

## 独立性

Theia Figure 是 Mousai Atelier 系列的一员，但完全独立：自带 LICENSE、方法文档、范例与审核格式，不引用其他项目的相对路径，不安装其他技能也能走完九步。版本、更新与发布都以本文件夹为单位；你可以只拷贝这一个文件夹，`git init` 成自己的仓库。

缺少影像工具时，技能会降级为规格、绘图指令与审核清单，不会停摆；缺少 PPT 工具时，仍会交付拆层计划与文本清单。

## 客制化

可以改：

- `references/style-profiles.md` 的色盘与字体，换成实验室既有视觉系统。
- `references/figure-contract.md` 的画布缺省与 DPI，对齐你的投稿指南。
- `examples/figure-contract.example.json`，换成自己的字段命名习惯。

不要破坏：

- frontmatter 的 `name`、`description` 单行格式与 `license: AGPL-3.0`。
- 「边的两端必须存在」与「旧 PASS 一律作废」两条硬规则。
- 审核记录与文件哈希绑定的设计；拿掉它，审核就变成口头保证。
- 不加入对其他技能或付费服务的硬依赖。

## 系列导览

十个项目彼此独立；你现在看的是第 04 个。只安装这一个也能完整运作。

| # | 项目 | 一句话 |
|---|---|---|
| 01 | [Aeolus Reel](https://github.com/dirty1234dirty-dev/aeolus-reel) | 把故事、口播、需求变成有镜头语言的动画与视频提示词 |
| 02 | [Ares Tileforge](https://github.com/dirty1234dirty-dev/ares-tileforge) | 从游戏企划到 2D 可玩原型，管手感、关卡与数值 |
| 03 | [Clio Codex](https://github.com/dirty1234dirty-dev/clio-codex) | 学术检索、精读、写作、润色、审稿回复的完整流水线 |
| 04 | **Theia Figure**（本项目） | 论文配图从分析、定风格、出图到可编辑 PPT |
| 05 | [Calliope Press](https://github.com/dirty1234dirty-dev/calliope-press) | 选题、调研、写稿、去 AI 味、一稿多平台 |
| 06 | [Daedalus Deck](https://github.com/dirty1234dirty-dev/daedalus-deck) | 海报、信息图、演示文稿、Logo、公众号排版的视觉决策 |
| 07 | [Pygmalion Brush](https://github.com/dirty1234dirty-dev/pygmalion-brush) | 角色设置、风格蒸馏、漫画分页与批量出图质检 |
| 08 | [Hephaestus Patch](https://github.com/dirty1234dirty-dev/hephaestus-patch) | 变更计划、合并冲突、架构图、HTML 原型与 PR 梳理 |
| 09 | [Telchine Rig](https://github.com/dirty1234dirty-dev/telchine-rig) | Blender / Maya / ZBrush 的制作路线、检查表与交接 |
| 10 | [Metis Foundry](https://github.com/dirty1234dirty-dev/metis-foundry) | 打造、验证、评测、维护你自己的 Agent Skill |

## 由 OLITHM 制作

<p align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=theia-figure"><img src="https://img.shields.io/badge/OLITHM-olithm.com-22D3EE?style=for-the-badge&logo=googlechrome&logoColor=white" alt="OLITHM 官方网站"></a>
  <a href="https://github.com/dirty1234dirty-dev?tab=repositories"><img src="https://img.shields.io/badge/GitHub-更多项目-0D1117?style=for-the-badge&logo=github&logoColor=white" alt="更多项目"></a>
</p>

Mousai Atelier 是 [OLITHM](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=theia-figure) 的开源 Agent Skills 系列。若你需要 LLM API 中转、下载工具、自动化或客制技能，欢迎从官网开始。

<!-- community:start -->
## 贡献者与社群

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/theia-figure/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=dirty1234dirty-dev/theia-figure&max=100&columns=14" alt="Theia Figure · 科研绘图工坊 贡献者" />
  </a>
</p>

[完整贡献名单](https://github.com/dirty1234dirty-dev/theia-figure/graphs/contributors) · [系列贡献墙](https://github.com/dirty1234dirty-dev/dirty1234dirty-dev/blob/main/CONTRIBUTORS.md)

这个技能由社群一起打磨：回报触发错误、补充范例、修正文档，都会让它更可靠。

- [参与贡献](CONTRIBUTING.md)：问题回报、文档修正、范例补充、PR
- [行为准则](CODE_OF_CONDUCT.md)：让讨论保持专业与友善
- [安全性政策](SECURITY.md)：漏洞请私下回报，不要开公开 Issue
- [支持与赞助](SUPPORT.md)：取得协助、企业合作、赞助这个项目
- [Discussions](https://github.com/dirty1234dirty-dev/theia-figure/discussions)：提问、分享用法、投票选下一批功能

如果这个项目帮你省下时间，欢迎按 Star、分享给需要的人，或通过 [Buy Me a Coffee](https://buymeacoffee.com/dirty1234dj) 或 [olithm.com/me](https://www.olithm.com/me)（充值额度可同时用于 OlithmRouter 中转，也视为赞助） 支持后续维护。
<!-- community:end -->

## 授权

本项目以 GNU AGPL-3.0 授权发布。所有文本、示例与程序均为原创；项目内不含其他项目的代码，也不标注来源。可自由使用、修改与再发布；若将修改版作为网络服务提供，必须依 AGPL 提供对应源码。

## English summary

Theia Figure is a standalone Agent Skill for academic figures, from reader-question analysis to a figure contract, rendering, visual review, and optional editable PPTX. It ships a nine-stage workflow with explicit completion conditions, four style presets plus reference adaptation, a hash-bound review record, and statistical figure rules. It works without any other project or external service, degrading to contracts, drawing instructions, and checklists when image tools are unavailable. Licensed AGPL-3.0.

---

<details>
<summary>🔎 关键词 / Keywords：论文配图 Agent Skill · 科研绘图 · 可编辑 PPTX（点开展开）</summary>

**繁中**：论文配图技能、科研绘图 Agent Skill、学术图表、示意图、机制图、统计图、热图、图稿契约、期刊风格、期刊规范、可编辑 PPTX、论文插图

**English**: scientific figure agent skill · journal-style schematics · mechanism diagrams · statistical plots · heatmaps · figure audit · editable pptx · research visualization · academic figures

</details>

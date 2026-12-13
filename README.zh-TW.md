<p align="center">
  <img src="assets/banner.jpg" alt="Theia Figure — Mousai Atelier 04" width="100%">
</p>

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/theia-figure"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-theia--figure-0D1117?style=flat-square&logo=github&logoColor=white"></a>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=theia-figure"><img alt="OLITHM" src="https://img.shields.io/badge/OLITHM-olithm.com-22D3EE?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <img alt="Agent Skill" src="https://img.shields.io/badge/Agent%20Skill-Mousai%20Atelier-8B5CF6?style=flat-square">
  <img alt="AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-3DA639?style=flat-square">
</p>

<p align="center"><a href="README.md">English</a> · <b>繁體中文</b> · <a href="README.zh-CN.md">简体中文</a></p>

<!-- community-badges:start -->
<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/theia-figure/graphs/contributors"><img alt="Contributors" src="https://img.shields.io/github/contributors/dirty1234dirty-dev/theia-figure?style=flat-square"></a>
  <a href="CONTRIBUTING.md"><img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-8B5CF6?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/theia-figure/discussions"><img alt="Discussions" src="https://img.shields.io/badge/discussions-open-4F9DFF?style=flat-square&logo=github"></a>
  <a href="https://www.olithm.com/me"><img alt="Sponsor OLITHM" src="https://img.shields.io/badge/sponsor-OLITHM-8B5CF6?style=flat-square"></a>
</p>
<!-- community-badges:end -->

# Theia Figure · 論文配圖工作台

> Mousai Atelier（繆思工坊）系列第 04 個專案 · 由 [OLITHM](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=theia-figure) 製作。


從分析、定風格、寫規格、出圖、審核，到可選的可編輯 PPT。一張圖一個流程，不靠運氣。

## OlithmRouter · 統一 LLM API 中轉站

<div align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=theia-figure">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/router-banner-dark.png">
      <img src="assets/router-banner-light.png" alt="OlithmRouter — 統一 LLM API 中轉站：一個 Key 接入 GPT、Claude、Gemini" width="100%">
    </picture>
  </a>
</div>

本系列技能由 OLITHM 製作與維護；Agent 要穩定跑起來，還需要一個可靠的模型入口。[**OlithmRouter**](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=theia-figure) 是 OLITHM 自營的 **統一 LLM API 中轉站**：**一個 API Key、一個 Base URL**，同一個域名原生支援 **OpenAI、Anthropic、Gemini** 三種協議，接入 GPT、Claude、Gemini、Grok、DeepSeek、GLM、Kimi 等模型。Codex、Claude Code、Gemini CLI、OpenCode 只改一行 Base URL 即可使用；穩定分組可用率 99%+，上游真出錯才自動切換，模型絕不降級，按量計費、逐條可查。

<p>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=theia-figure"><img alt="官網" src="https://img.shields.io/badge/%E5%AE%98%E7%B6%B2-olithm.com-4F9DFF?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <a href="https://olithm.com/models?utm_source=github&utm_medium=repo&utm_campaign=theia-figure"><img alt="模型廣場" src="https://img.shields.io/badge/%E6%A8%A1%E5%9E%8B%E5%BB%A3%E5%A0%B4-%E5%8D%B3%E6%99%82%E5%83%B9%E6%A0%BC-2EA043?style=flat-square"></a>
  <a href="https://olithm.com/docs?utm_source=github&utm_medium=repo&utm_campaign=theia-figure"><img alt="API 文檔" src="https://img.shields.io/badge/API%20%E6%96%87%E6%AA%94-%E5%BF%AB%E9%80%9F%E9%96%8B%E5%A7%8B-0A84FF?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect"><img alt="Windows 客戶端" src="https://img.shields.io/badge/Windows%20%E5%AE%A2%E6%88%B6%E7%AB%AF-%E4%B8%80%E9%8D%B5%E9%85%8D%E7%BD%AE-0078D4?style=flat-square&logo=windows&logoColor=white"></a>
</p>

---

## 這是什麼

Theia Figure 是一個獨立的 Agent Skill，處理學術圖表的完整鏈路：

- **先想清楚再畫**：把「讀者要讀懂什麼」寫成一句任務，再決定證據結構。
- **規格先行**：用圖稿契約固定節點、閘口、箭頭與輸出參數，讓圖可重畫、可審核。
- **風格有依據**：四種內建視覺語言加 reference-adapt，第一次出圖前先看六個預覽。
- **審核可追溯**：每個節點與箭頭都有 pass／fail／unverified，記錄綁定檔案雜湊。
- **必要時可編輯**：已驗收的示意圖可拆層轉成 PPTX，文字是真文本框。

適合：研究生、實驗室成員、科研工程師、需要製作方法圖與結果圖的技術寫作者。

不適合：只要寫論文正文或審稿回覆、只要跑統計檢定、品牌海報與商業簡報、需要重製他人受版權保護圖版的工作。

## 30 秒安裝

把整個資料夾放進 Agent 的 skills 目錄，並改名為技能名 `theia-figure`。

```bash
# 取得專案
git clone https://github.com/dirty1234dirty-dev/theia-figure.git

# Claude Code
mkdir -p "$HOME/.claude/skills"
cp -R theia-figure ~/.claude/skills/theia-figure

# Codex
mkdir -p ~/.codex/skills
cp -R theia-figure ~/.codex/skills/theia-figure

# OpenCode（專案內）
mkdir -p .opencode/skills
cp -R theia-figure .opencode/skills/theia-figure
```

其他支援 Agent Skills 的客戶端（Cursor、Gemini CLI、Qoder、Hermes 等），把資料夾放進它的 skills 目錄即可，路徑以官方文件為準。安裝後開新會話，直接描述需求，Agent 會依 `description` 自動載入。

不需要 npm、npx 或任何套件管理器；這個技能沒有執行期依賴。

## 快速開始

```text
幫我把方法章節畫成期刊風格示意圖
這組實驗數據要做成統計圖和熱圖，投 Nature 風格
檢查這張機制圖的箭頭和文字有沒有畫錯
```

第一句會走完整流程；第二句會先驗數據再套統計規則；第三句只做審核，不動原圖。

## 演示

<p align="center">
  <a href="assets/demo.mp4"><img src="assets/demo.webp" alt="Theia Figure 15 秒自動播放演示" width="100%"></a>
</p>

960×540、20 fps 的 WebP 會自動循環播放；[點擊開啟有聲 MP4](assets/demo.mp4)（1280×720，附原創環境音）。

畫面為以生成式工具製作的原創示意，用來說明工作流與交付型態；影片由主視覺的慢速運鏡、功能字幕與進度條構成，不是實際軟體介面，也不含第三方商標圖像或素材。

## 自動觸發怎麼運作

Agent 啟動時只讀 `name` 與 `description`。Theia Figure 的描述包含三層訊號：

1. 能力：學術圖規劃、圖稿契約、示意圖、統計圖、熱圖、審核、可編輯 PPT。
2. 英文意圖：academic figure、mechanism diagram、heatmap、figure audit、editable PPTX。
3. 觸發詞：論文配圖、科研繪圖、學術圖表、示意圖、統計圖、熱圖、圖稿契約、FigureContract、期刊風格、期刊規範、機制圖、箭頭、nature 等。

要縮小觸發範圍，改 `SKILL.md` 的 description 即可，不必動工作流。要避免誤觸發，把「海報」「簡報」「品牌」這類詞從描述移除，或在描述末尾補一句「不處理商業視覺設計」。若只想手動呼叫，把技能放在專案目錄並在對話中明確說「使用 theia-figure」。

## 工作流

| 階段 | 產出 | 完成條件 |
|---|---|---|
| 1 材料審計 | 來源清單、已知／推測標記 | 每個節點與箭頭都有來源 |
| 2 讀者問題 | 一句問題、一句結論 | 不超出材料支持範圍 |
| 3 證據結構 | 主結構、焦點、閱讀動線 | 只有一個主結構 |
| 4 定風格 | style_choice、style_origin | 已確認或已記錄參考來源 |
| 5 寫規格 | figure-contract.json | key 唯一、連線兩端存在 |
| 6 生成 | PNG／SVG | 尺寸、DPI、格式符合規格 |
| 7 審核 | review.json | 雜湊綁定、無未說明 fail |
| 8 修正重審 | 新版本與新記錄 | 舊 PASS 已作廢 |
| 9 交付 | 圖、規格、記錄、可選 PPT | 檔名與版本可重現 |

## 目錄結構

```text
theia-figure/
├── SKILL.md                        # 自動觸發入口與九步工作流
├── README.md                     # English guide
├── README.zh-TW.md               # 你在讀的這一頁
├── README.zh-CN.md               # 简体中文版
├── LICENSE                         # AGPL-3.0
├── assets/
│   ├── banner.jpg              # 1600×500 系列 banner
│   ├── demo.png                    # 1792×1024 主視覺
│   ├── demo.mp4                    # 15 秒、720p 演示影片（有聲）
│   └── demo.webp                    # 15 秒自動播放 WebP（20 fps）
├── references/
│   ├── figure-contract.md          # 讀者問題、畫布、圖稿契約與連線閘口
│   ├── style-profiles.md           # 四種風格、六個預覽、期刊與統計規則
│   └── review-and-pptx.md          # 審核記錄、重審規則、PPT 拆層
└── examples/
    ├── prompts.md                  # 六條會路由到本技能的 prompt
    └── figure-contract.example.json  # 虛構示例規格，可直接複製
```

## 獨立性

Theia Figure 是 Mousai Atelier 系列的一員，但完全獨立：自帶 LICENSE、方法文件、範例與審核格式，不引用其他專案的相對路徑，不安裝其他技能也能走完九步。版本、更新與發布都以本資料夾為單位；你可以只複製這一個資料夾，`git init` 成自己的倉庫。

缺少影像工具時，技能會降級為規格、繪圖指令與審核清單，不會停擺；缺少 PPT 工具時，仍會交付拆層計畫與文字清單。

## 客製化

可以改：

- `references/style-profiles.md` 的色盤與字體，換成實驗室既有視覺系統。
- `references/figure-contract.md` 的畫布預設與 DPI，對齊你的投稿指南。
- `examples/figure-contract.example.json`，換成自己的欄位命名習慣。

不要破壞：

- frontmatter 的 `name`、`description` 單行格式與 `license: AGPL-3.0`。
- 「邊的兩端必須存在」與「舊 PASS 一律作廢」兩條硬規則。
- 審核記錄與檔案雜湊綁定的設計；拿掉它，審核就變成口頭保證。
- 不加入對其他技能或付費服務的硬依賴。

## 系列導覽

十個專案彼此獨立；你現在看的是第 04 個。只安裝這一個也能完整運作。

| # | 專案 | 一句話 |
|---|---|---|
| 01 | [Aeolus Reel](https://github.com/dirty1234dirty-dev/aeolus-reel) | 把故事、口播、需求變成有鏡頭語言的動畫與影片提示詞 |
| 02 | [Ares Tileforge](https://github.com/dirty1234dirty-dev/ares-tileforge) | 從遊戲企劃到 2D 可玩原型，管手感、關卡與數值 |
| 03 | [Clio Codex](https://github.com/dirty1234dirty-dev/clio-codex) | 學術檢索、精讀、寫作、潤色、審稿回覆的完整流水線 |
| 04 | **Theia Figure**（本專案） | 論文配圖從分析、定風格、出圖到可編輯 PPT |
| 05 | [Calliope Press](https://github.com/dirty1234dirty-dev/calliope-press) | 選題、調研、寫稿、去 AI 味、一稿多平台 |
| 06 | [Daedalus Deck](https://github.com/dirty1234dirty-dev/daedalus-deck) | 海報、信息圖、簡報、Logo、公眾號排版的視覺決策 |
| 07 | [Pygmalion Brush](https://github.com/dirty1234dirty-dev/pygmalion-brush) | 角色設定、風格蒸餾、漫畫分頁與批量出圖質檢 |
| 08 | [Hephaestus Patch](https://github.com/dirty1234dirty-dev/hephaestus-patch) | 變更計畫、合併衝突、架構圖、HTML 原型與 PR 梳理 |
| 09 | [Telchine Rig](https://github.com/dirty1234dirty-dev/telchine-rig) | Blender / Maya / ZBrush 的製作路線、檢查表與交接 |
| 10 | [Metis Foundry](https://github.com/dirty1234dirty-dev/metis-foundry) | 打造、驗證、評測、維護你自己的 Agent Skill |

## 由 OLITHM 製作

<p align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=theia-figure"><img src="https://img.shields.io/badge/OLITHM-olithm.com-22D3EE?style=for-the-badge&logo=googlechrome&logoColor=white" alt="OLITHM 官方網站"></a>
  <a href="https://github.com/dirty1234dirty-dev?tab=repositories"><img src="https://img.shields.io/badge/GitHub-更多專案-0D1117?style=for-the-badge&logo=github&logoColor=white" alt="更多專案"></a>
</p>

Mousai Atelier 是 [OLITHM](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=theia-figure) 的開源 Agent Skills 系列。若你需要 LLM API 中轉、下載工具、自動化或客製技能，歡迎從官網開始。

<!-- community:start -->
## 貢獻者與社群

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/theia-figure/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=dirty1234dirty-dev/theia-figure&max=100&columns=14" alt="Theia Figure · 科研繪圖工坊 貢獻者" />
  </a>
</p>

[完整貢獻名單](https://github.com/dirty1234dirty-dev/theia-figure/graphs/contributors) · [系列貢獻牆](https://github.com/dirty1234dirty-dev/dirty1234dirty-dev/blob/main/CONTRIBUTORS.md)

這個技能由社群一起打磨：回報觸發錯誤、補充範例、修正文件，都會讓它更可靠。

- [參與貢獻](CONTRIBUTING.md)：問題回報、文件修正、範例補充、PR
- [行為準則](CODE_OF_CONDUCT.md)：讓討論保持專業與友善
- [安全性政策](SECURITY.md)：漏洞請私下回報，不要開公開 Issue
- [支援與贊助](SUPPORT.md)：取得協助、企業合作、贊助這個專案
- [Discussions](https://github.com/dirty1234dirty-dev/theia-figure/discussions)：提問、分享用法、投票選下一批功能

如果這個專案幫你省下時間，歡迎按 Star、分享給需要的人，或透過 [Buy Me a Coffee](https://buymeacoffee.com/dirty1234dj) 或 [olithm.com/me](https://www.olithm.com/me)（充值額度可同時用於 OlithmRouter 中轉，也視為贊助） 支持後續維護。
<!-- community:end -->

## 授權

本專案以 GNU AGPL-3.0 授權發布。所有文字、示例與程式均為原創；專案內不含其他專案的程式碼，也不標註來源。可自由使用、修改與再發布；若將修改版作為網路服務提供，必須依 AGPL 提供對應原始碼。

## English summary

Theia Figure is a standalone Agent Skill for academic figures, from reader-question analysis to a figure contract, rendering, visual review, and optional editable PPTX. It ships a nine-stage workflow with explicit completion conditions, four style presets plus reference adaptation, a hash-bound review record, and statistical figure rules. It works without any other project or external service, degrading to contracts, drawing instructions, and checklists when image tools are unavailable. Licensed AGPL-3.0.

---

<details>
<summary>🔎 關鍵詞 / Keywords：論文配圖 Agent Skill · 科研繪圖 · 可編輯 PPTX（點開展開）</summary>

**繁中**：論文配圖技能、科研繪圖 Agent Skill、學術圖表、示意圖、機制圖、統計圖、熱圖、圖稿契約、期刊風格、期刊規範、可編輯 PPTX、論文插圖

**English**: scientific figure agent skill · journal-style schematics · mechanism diagrams · statistical plots · heatmaps · figure audit · editable pptx · research visualization · academic figures

</details>

<div align="center">
  <img src="assets/banner.jpg" alt="Theia Figure — Mousai Atelier 04" width="100%">
</div>

<h1 align="center">Theia Figure · Academic Figure Workbench</h1>

<p align="center"><b>Compile research into reviewable figures — contract first, render second, audit every arrow.</b></p>

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/theia-figure"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-theia--figure-0D1117?style=flat-square&logo=github&logoColor=white"></a>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=theia-figure"><img alt="OLITHM" src="https://img.shields.io/badge/OLITHM-olithm.com-4F9DFF?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <img alt="Agent Skill" src="https://img.shields.io/badge/Agent%20Skill-Mousai%20Atelier-8B5CF6?style=flat-square">
  <img alt="AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-3DA639?style=flat-square">
  <img alt="Version" src="https://img.shields.io/badge/version-1.1.0-blue?style=flat-square">
</p>

<p align="center"><b>English</b> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.zh-CN.md">简体中文</a></p>

<p align="center">Part of <b>Mousai Atelier</b> — ten standalone Agent Skills. Built by <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=theia-figure">OLITHM</a>.</p>

---

## OlithmRouter · Unified LLM API Gateway

<div align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=theia-figure">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/router-banner-dark.png">
      <img src="assets/router-banner-light.png" alt="OlithmRouter — unified LLM API gateway: one key for GPT, Claude, and Gemini" width="100%">
    </picture>
  </a>
</div>

Every skill in this series is built and maintained by OLITHM, and agents need a dependable model endpoint to run on. [**OlithmRouter**](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=theia-figure) is our own **unified LLM API gateway**: **one API key, one Base URL**. A single domain speaks the **OpenAI, Anthropic, and Gemini** protocols natively and serves GPT, Claude, Gemini, Grok, DeepSeek, GLM, Kimi, and more. Codex, Claude Code, Gemini CLI, and OpenCode connect by changing one line of Base URL. Stable groups hold a 99%+ availability rate, failover happens only when an upstream really errors, models are never silently downgraded, and usage is metered and itemised.

<p>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=theia-figure"><img alt="Website" src="https://img.shields.io/badge/website-olithm.com-4F9DFF?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <a href="https://olithm.com/models?utm_source=github&utm_medium=repo&utm_campaign=theia-figure"><img alt="Model catalog" src="https://img.shields.io/badge/models-live%20pricing-2EA043?style=flat-square"></a>
  <a href="https://olithm.com/docs?utm_source=github&utm_medium=repo&utm_campaign=theia-figure"><img alt="API docs" src="https://img.shields.io/badge/API%20docs-quick%20start-0A84FF?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect"><img alt="One-click Windows client" src="https://img.shields.io/badge/Windows%20client-one--click%20setup-0078D4?style=flat-square&logo=windows&logoColor=white"></a>
</p>

---

## What it is

Theia Figure is a standalone Agent Skill for the complete academic figure path: decide what the reader must understand, define the evidence structure, write a figure contract, render or redraw, review every node, and optionally export an editable PPTX.

- Start with the reader's question and a one-sentence conclusion before choosing a layout.
- Use a figure contract to lock nodes, gates, arrows, canvas, and output parameters so the figure can be redrawn and reviewed.
- Choose from four built-in visual languages or adapt a reference, with six previews before the first final render.
- Review every node and arrow as pass, fail, or unverified, with records bound to file hashes.
- Convert an approved schematic into a layered PPTX with real text boxes when editing is required.

## Who it is for

**Good fit:** Graduate students, lab members, research engineers, and technical writers who need method figures, result figures, statistical plots, or heatmaps.

**Not a fit:** Manuscript prose or reviewer responses, statistical testing itself, brand posters or commercial decks, or reproducing copyright-protected figures.

## What you get

- A source audit that marks known versus inferred content.
- One reader question and one conclusion that the evidence can support.
- A single primary structure with a deliberate reading path.
- A `figure-contract.json` with unique keys and valid edge endpoints.
- A hash-bound `review.json` and, when needed, an editable PPTX.

## Install in 30 seconds

Each project is one self-contained folder. Copy it into your agent's skills directory and keep the folder name as the skill name.

```bash
git clone https://github.com/dirty1234dirty-dev/theia-figure.git

<!-- community-badges:start -->
<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/theia-figure/graphs/contributors"><img alt="Contributors" src="https://img.shields.io/github/contributors/dirty1234dirty-dev/theia-figure?style=flat-square"></a>
  <a href="CONTRIBUTING.md"><img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-8B5CF6?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/theia-figure/discussions"><img alt="Discussions" src="https://img.shields.io/badge/discussions-open-4F9DFF?style=flat-square&logo=github"></a>
  <a href="https://www.olithm.com/me"><img alt="Sponsor OLITHM" src="https://img.shields.io/badge/sponsor-OLITHM-8B5CF6?style=flat-square"></a>
</p>
<!-- community-badges:end -->

# Claude Code
mkdir -p "$HOME/.claude/skills"
cp -R theia-figure ~/.claude/skills/theia-figure

# Codex
mkdir -p ~/.codex/skills
cp -R theia-figure ~/.codex/skills/theia-figure

# OpenCode (project-local)
mkdir -p .opencode/skills
cp -R theia-figure .opencode/skills/theia-figure
```

For other clients that support Agent Skills, copy the same folder into that client's skills directory; use the client's official documentation for the exact path. Open a new session after installing.

## Quick start

Ask naturally. These prompts are intended to route here:

- Turn this methods section into a journal-style schematic.
- Make a statistical plot and heatmap from this experiment data in a Nature-like style.
- Check this mechanism figure for wrong arrows and text.

The first prompt runs the full pipeline. The second validates the data before applying statistical rules. The third performs a review only and does not alter the original figure.

## Demo

<p align="center">
  <a href="assets/demo.mp4"><img src="assets/demo.webp" alt="Theia Figure · Academic Figure Workbench 15-second autoplay demo" width="100%"></a>
</p>

<sub>The 960×540, 20 fps WebP loops automatically. Click it to open the MP4 with audio (1280×720).</sub>

## How auto-trigger works

The agent reads only `name` and `description` from `SKILL.md` to decide whether to load this skill. The description packs four things into one line: the capability, English intent phrases, bilingual trigger words, and boundaries. That is why you can describe the task instead of calling a command.

The skill is selected when your request matches that intent. If it does not trigger, name it once explicitly, for example: “Use the Theia Figure skill to ...”. Then confirm that the installed folder is named `theia-figure`.

## Workflow

| Stage | Output | Done when |
|---|---|---|
| 1. Audit materials | Source list, known/inferred markers | Every node and arrow has a source |
| 2. Reader question | One question, one conclusion | Conclusion stays within the evidence |
| 3. Evidence structure | Primary structure, focus, reading path | Only one primary structure |
| 4. Choose style | `style_choice`, `style_origin` | Confirmed or reference source recorded |
| 5. Write contract | `figure-contract.json` | Keys are unique; edge endpoints exist |
| 6. Render | PNG / SVG | Size, DPI, and format match the contract |
| 7. Review | `review.json` | Hash-bound; no unexplained failures |
| 8. Revise and re-review | New version and new record | Old PASS records are invalidated |
| 9. Deliver | Figure, contract, review, optional PPTX | File names and versions are reproducible |

## Quality gates

- Every edge has two existing endpoints.
- When a figure changes, old PASS records are invalidated rather than carried forward.
- Review records are bound to file hashes; a verbal assurance is not a review.
- Statistical figures are checked against the data and the journal's display rules.

## Common failure modes

- A beautiful figure that answers a question the paper never asked.
- Arrows that point to nothing or imply a mechanism the data does not support.
- Text baked into an image when the journal requires editable labels.
- A review that says “looks fine” without a node-by-node record.

## Repository layout

```text
theia-figure/
├── SKILL.md                        # Auto-trigger entry and nine-stage workflow
├── README.md                     # This page (English)
├── README.zh-TW.md               # Traditional Chinese guide
├── README.zh-CN.md               # Simplified Chinese guide
├── LICENSE                         # AGPL-3.0
├── assets/
│   ├── banner.jpg                  # 1600×500 series banner
│   ├── demo.png                    # 1792×1024 key visual
│   ├── demo.mp4                    # 15-second, 720p demo (with audio)
│   └── demo.webp                    # 15-second autoplay WebP (20 fps)
├── references/
│   ├── figure-contract.md          # Reader question, canvas, contract, edge gates
│   ├── style-profiles.md           # Four styles, six previews, journal and stats rules
│   └── review-and-pptx.md          # Review records, re-review, PPT layering
└── examples/
    ├── prompts.md                  # Six prompts that route here
    └── figure-contract.example.json # Fictional contract example
```

## Independence

This repository is one self-contained folder. It has no runtime dependencies and no paid service. When image tools are unavailable it degrades to contracts, drawing instructions, and checklists.

## Customization

You can change:

- Replace palettes and fonts in `references/style-profiles.md` with your lab's visual system.
- Change canvas defaults and DPI in `references/figure-contract.md` to match your submission guide.
- Adapt field names in `examples/figure-contract.example.json`.

Keep these invariants:

- Keep the single-line `description` and `license: AGPL-3.0` frontmatter shape.
- Keep the rules that edge endpoints must exist and old PASS records are invalidated.
- Keep the hash-bound review design; without it, review becomes a promise.

## Mousai Atelier

Mousai Atelier is a set of ten independent, auto-triggering Agent Skills. Each folder installs and ships on its own; use only the ones you need.

| # | Skill | What it delivers |
|---|---|---|
| 01 | [Aeolus Reel](https://github.com/dirty1234dirty-dev/aeolus-reel) | Shot tables, style locks, video prompts, edit QA |
| 02 | [Ares Tileforge](https://github.com/dirty1234dirty-dev/ares-tileforge) | 2D playable slice, sprites, level pacing, balance |
| 03 | [Clio Codex](https://github.com/dirty1234dirty-dev/clio-codex) | Literature review, reading cards, drafts, review replies |
| 04 | [**Theia Figure** (this project)](https://github.com/dirty1234dirty-dev/theia-figure) | Figure contracts, journal-style figures, editable PPTX |
| 05 | [Calliope Press](https://github.com/dirty1234dirty-dev/calliope-press) | Topics, research, long-form drafts, de-AI editing |
| 06 | [Daedalus Deck](https://github.com/dirty1234dirty-dev/daedalus-deck) | Posters, infographics, decks, logos, article layout |
| 07 | [Pygmalion Brush](https://github.com/dirty1234dirty-dev/pygmalion-brush) | Character sheets, style distillation, batch QC |
| 08 | [Hephaestus Patch](https://github.com/dirty1234dirty-dev/hephaestus-patch) | Change plans, merge triage, diagrams, PR summaries |
| 09 | [Telchine Rig](https://github.com/dirty1234dirty-dev/telchine-rig) | Blender / Maya / ZBrush routes, checklists, handoff |
| 10 | [Metis Foundry](https://github.com/dirty1234dirty-dev/metis-foundry) | SKILL.md, triggers, routing tests, evaluation, maintenance |

<!-- community:start -->
## Contributors and community

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/theia-figure/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=dirty1234dirty-dev/theia-figure&max=100&columns=14" alt="Theia Figure contributors" />
  </a>
</p>

[Full contributor list](https://github.com/dirty1234dirty-dev/theia-figure/graphs/contributors) · [Series contributors wall](https://github.com/dirty1234dirty-dev/dirty1234dirty-dev/blob/main/CONTRIBUTORS.md)

This skill is polished by its community: trigger bug reports, extra examples, and documentation fixes all make it more reliable.

- [Contributing](CONTRIBUTING.md): bug reports, documentation fixes, examples, and pull requests
- [Code of Conduct](CODE_OF_CONDUCT.md): keep discussions professional and welcoming
- [Security policy](SECURITY.md): report vulnerabilities privately, never in a public issue
- [Support and sponsorship](SUPPORT.md): get help, discuss partnerships, sponsor the project
- [Discussions](https://github.com/dirty1234dirty-dev/theia-figure/discussions): ask questions, share usage, vote on the roadmap

If this project saves you time, star it, share it with someone who needs it, or support maintenance through [Buy Me a Coffee](https://buymeacoffee.com/dirty1234dj) or [olithm.com/me](https://www.olithm.com/me) (credit top-ups are usable through the OlithmRouter relay and count as sponsorship).
<!-- community:end -->

## License

AGPL-3.0. See [LICENSE](LICENSE). You may use, modify, and redistribute this skill under the GNU Affero General Public License v3.0; if you make a modified version available over a network, you must offer its corresponding source.

## Made by OLITHM

[OLITHM](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=theia-figure) builds agent skills, LLM tooling, and cross-platform software. Visit [olithm.com](https://olithm.com/) for products, services, and support.

If this skill saves you time, star the repository or share it with someone who needs it.

---

## Star history

<p align="center">
  <a href="https://star-history.com/#dirty1234dirty-dev/theia-figure&Date">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=dirty1234dirty-dev/theia-figure&type=Date&theme=dark">
      <img src="https://api.star-history.com/svg?repos=dirty1234dirty-dev/theia-figure&type=Date" alt="Star history of theia-figure" width="600">
    </picture>
  </a>
</p>

<details>
<summary>🔎 關鍵詞 / Keywords：論文配圖 Agent Skill · 科研繪圖 · 可編輯 PPTX（點開展開）</summary>

**繁中**：論文配圖技能、科研繪圖 Agent Skill、學術圖表、示意圖、機制圖、統計圖、熱圖、圖稿契約、期刊風格、期刊規範、可編輯 PPTX、論文插圖

**English**: scientific figure agent skill · journal-style schematics · mechanism diagrams · statistical plots · heatmaps · figure audit · editable pptx · research visualization · academic figures

</details>

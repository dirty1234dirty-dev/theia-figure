# 圖稿契約：把讀者問題變成可重畫的規格

**什麼時候讀**：要規劃新圖、把草圖轉成結構、決定畫布與連線，或需要一份能交給別人重畫的規格時。

**讀完能產出**：一份欄位齊全的 `figure-contract.json`、一張節點與閘口對照表、一組輸出參數，以及出圖前的自檢結果。

## 1. 三層決策，順序不能顛倒

1. **讀者問題**：讀者看完圖要能回答什麼？一句話，動詞開頭，例如「看出冷卻不足時批次會在哪一步被攔下」。
2. **證據骨架**：哪些節點與關係是材料真的支持的？先列節點，再列關係，最後才想版面。
3. **外觀**：顏色、字體、描邊、留白。外觀只放大結構，不補結構。

若第 1 層寫不出來，先回去讀材料；若第 2 層有洞，用標記補，不要用裝飾填。

## 2. 畫布與輸出參數

| 用途 | 寬度 | 比例代碼 | 點陣 DPI | 備註 |
|---|---|---|---|---|
| 單欄圖 | 85 mm | standard | 300–600 | 文字最小 5 pt |
| 1.5 欄圖 | 114 mm | wide | 300–600 | 常用於機制圖 |
| 雙欄圖 | 170 mm | wide | 300–600 | 面板超過 4 個時優先 |
| 方形示意圖 | 120 mm | square | 300 | 社群或附錄用 |
| 直式流程圖 | 90 mm | tall | 300 | 步驟多、閱讀方向由上而下 |

- 線稿、熱圖、細線統計圖用 600 dpi；照片型點陣用 300 dpi。
- 向量優先：PDF、SVG、EPS。輸出點陣時關閉透明背景，改用白底。
- 字體：無襯線（Helvetica、Arial 或系統同類）；同一張圖最多兩種字重。最終尺寸下正文 5–7 pt，面板字母 7–8 pt。
- 不在圖頂加「Figure 1」橫幅，也不加重複標題；caption 屬於文稿。只有在使用者明確要求時才加。

## 3. 色盲安全色盤

| 角色 | 色值 | 用途 |
|---|---|---|
| 主體 | `#0072B2` | 主要流程、主要數據系列 |
| 對照 | `#D55E00` | 基線、對照組 |
| 輔助 | `#009E73` | 次要路徑 |
| 警示 | `#CC79A7` | 例外、失敗分支 |
| 中性 | `#666666` | 註記、背景結構 |
| 淺底 | `#E6E6E6` | 分區底色 |

- 語義固定：同一角色整張圖同色，換圖也不任意換。
- 不只靠顏色：加線型、形狀或直接標籤。
- 紅綠不可作為唯一對比；熱圖用單色或雙端色階，並標色階範圍與單位。
- 深底反白只用在強調區，且檢查對比度至少 4.5:1。

## 4. 契約欄位

```text
schema: theia-figure/FigureContract@1
figure_id: 短 slug
revision: 整數，每次改契約加一
brief: {question, takeaway}
evidence[]: {type, where, note}
sheet: {width_mm, ratio, dpi, fill}
structure: {pattern, focal, order[], panels, breathing}
style_choice: blueprint-clean|soft-card|sketch-module|reference-adapt
style_origin: preset|user|reference
nodes[]: {
  key, title, form, panel, weight,
  gates[]: {key, edge}
}
links[]: {
  key, start: "node.gate", end: "node.gate",
  role: flow|return|support|border,
  caption, stroke: solid|dashed, tip: single|double|none
}
clusters[]: {key, title, members[]}
palette[]: {use, hex}
type_scale: {face, body_pt, caption_pt, panel_pt}
export: {formats[], naming}
limits: {cannot_show[], never_connect[]}
```

硬規則：

- `key` 在 nodes、links、clusters 內各自唯一。
- `links[].start` 與 `end` 必須指向存在的 `node.gate`；不可只寫節點名。
- 每個 `caption` 都要能在 nodes 或 links 找到歸屬，不允許游離文字。
- `limits.cannot_show` 先寫，再畫；它會阻止設計時自行補因果。

## 5. 版面、焦點、標籤

- **面板**：每個面板只回答一個子問題；面板數以 2–4 為常態。面板字母用粗體小寫 a、b、c，放在左上角，距邊界至少 2 mm。
- **焦點**：`focal` 節點面積最大、對比最高；支援節點降一級；註記再降一級。不要讓三個元素同時搶焦點。
- **閱讀動線**：由 `order` 決定，不由對稱決定。常見順序是左到右、上到下；循環圖把入口放在左上或正上。
- **標籤**：先寫名詞，再寫必要修飾；避免縮寫除非材料已定義。標籤與線段距離至少 1.5 mm。
- **群組**：用淺底或細邊框表示「同一層」，不要用第三種顏色表達層級。
- **留白**：機制圖留白不少於畫布 20%；密集表格型圖可降到 12%，但需檢查列間距。

## 6. 連線：每條線都要有兩端

先替節點定義閘口，再寫連線：

| 節點 | 閘口 | 方位 |
|---|---|---|
| intake | out | 右 |
| roast | in, out, adjust | 左進右出，下方調整 |
| probe | sense, send | 左感測，右送出 |
| log | write | 左側寫入 |

連線的寫法：

```json
{
  "key": "l_roast_cool",
  "start": "roast.out",
  "end": "cool.in",
  "role": "flow",
  "caption": "完成一爆後下豆",
  "stroke": "solid",
  "tip": "single"
}
```

- 不允許 `start: "roast"` 這種沒有閘口的寫法。
- 正交走線優先；跨越群組邊界時用一個折點，不用斜線。
- 回饋線用虛線並繞外側，避免與主流程交叉。
- 禁止 `limits.never_connect` 中列出的關係，例如材料未支持的「杯測通過就直接改烘焙曲線」。
- 連線多於節點數的 1.5 倍時，停下來合併或分面板。

## 7. 填寫範例（虛構示例，非真實製程）

```json
{
  "schema": "theia-figure/FigureContract@1",
  "figure_id": "roast-loop",
  "revision": 1,
  "brief": {
    "question": "看出杯測未通過時批次如何回到烘焙曲線調整，以及哪些資料會寫入批次紀錄。",
    "takeaway": "以杯測結果決定是否回調曲線，並把探針與杯測資料寫入同一批次紀錄，可追溯每次調整。"
  },
  "evidence": [
    {"type": "draft-note", "where": "process-draft.md#roast", "note": "曲線調整規則；數據為虛構示例"}
  ],
  "sheet": {"width_mm": 170, "ratio": "wide", "dpi": 600, "fill": "#FFFFFF"},
  "structure": {
    "pattern": "cycle",
    "focal": "roast",
    "order": ["intake", "roast", "probe", "cool", "pack", "cup", "log"],
    "panels": 2,
    "breathing": "airy"
  },
  "style_choice": "blueprint-clean",
  "style_origin": "preset",
  "nodes": [
    {"key": "intake", "title": "生豆入料", "form": "box", "panel": "a", "weight": "support",
     "gates": [{"key": "out", "edge": "right"}]},
    {"key": "roast", "title": "烘焙滾筒", "form": "tube", "panel": "a", "weight": "lead",
     "gates": [{"key": "in", "edge": "left"}, {"key": "out", "edge": "right"}, {"key": "adjust", "edge": "bottom"}]},
    {"key": "probe", "title": "豆溫探針", "form": "note", "panel": "a", "weight": "minor",
     "gates": [{"key": "sense", "edge": "left"}, {"key": "send", "edge": "right"}]},
    {"key": "cool", "title": "冷卻盤", "form": "box", "panel": "a", "weight": "support",
     "gates": [{"key": "in", "edge": "left"}, {"key": "out", "edge": "right"}]},
    {"key": "pack", "title": "包裝工位", "form": "box", "panel": "a", "weight": "support",
     "gates": [{"key": "in", "edge": "left"}, {"key": "out", "edge": "right"}]},
    {"key": "cup", "title": "杯測判定", "form": "diamond", "panel": "a", "weight": "support",
     "gates": [{"key": "in", "edge": "left"}, {"key": "pass", "edge": "right"}, {"key": "fail", "edge": "bottom"}]},
    {"key": "log", "title": "批次紀錄", "form": "note", "panel": "b", "weight": "minor",
     "gates": [{"key": "write", "edge": "left"}]}
  ],
  "links": [
    {"key": "l_intake_roast", "start": "intake.out", "end": "roast.in", "role": "flow", "caption": "批次入料", "stroke": "solid", "tip": "single"},
    {"key": "l_roast_probe", "start": "roast.out", "end": "probe.sense", "role": "support", "caption": "即時豆溫", "stroke": "solid", "tip": "none"},
    {"key": "l_probe_log", "start": "probe.send", "end": "log.write", "role": "support", "caption": "溫度曲線", "stroke": "dashed", "tip": "single"},
    {"key": "l_roast_cool", "start": "roast.out", "end": "cool.in", "role": "flow", "caption": "下豆冷卻", "stroke": "solid", "tip": "single"},
    {"key": "l_cool_pack", "start": "cool.out", "end": "pack.in", "role": "flow", "caption": "裝袋", "stroke": "solid", "tip": "single"},
    {"key": "l_pack_cup", "start": "pack.out", "end": "cup.in", "role": "flow", "caption": "留樣", "stroke": "solid", "tip": "single"},
    {"key": "l_cup_log", "start": "cup.pass", "end": "log.write", "role": "support", "caption": "通過紀錄", "stroke": "solid", "tip": "single"},
    {"key": "l_cup_adjust", "start": "cup.fail", "end": "roast.adjust", "role": "return", "caption": "調整曲線", "stroke": "dashed", "tip": "single"}
  ],
  "clusters": [
    {"key": "line", "title": "處理線", "members": ["intake", "roast", "probe", "cool", "pack", "cup"]},
    {"key": "record", "title": "追溯", "members": ["log"]}
  ],
  "palette": [
    {"use": "main", "hex": "#1F5C8B"},
    {"use": "return", "hex": "#C2410C"},
    {"use": "support", "hex": "#2F7D5B"},
    {"use": "neutral", "hex": "#6B7280"},
    {"use": "wash", "hex": "#EEF2F6"}
  ],
  "type_scale": {"face": "Noto Sans TC", "body_pt": 6, "caption_pt": 5, "panel_pt": 8},
  "export": {"formats": ["png", "svg", "json"], "naming": "roast-loop/v1/figure.{ext}"},
  "limits": {
    "cannot_show": ["不得暗示杯測可預測生豆含水率", "不得畫出自動修改曲線的閉環"],
    "never_connect": ["cup.pass -> roast.adjust", "probe.send -> pack.in"]
  }
}
```

注意 `probe.sense`、`roast.adjust` 都必須先宣告，連線才能成立。若省略閘口，審核時這一條就是 fail；不要用「箭頭看起來有接到」代替契約。

## 8. 出圖前自檢

- [ ] 讀者問題與 takeaway 各一句，且沒有超出 evidence。
- [ ] 每個 key 唯一，每條連線兩端存在。
- [ ] 每條連線都有 caption 或明確的視覺語義（實線／虛線／箭頭）。
- [ ] 畫布、DPI、字體、輸出格式已固定。
- [ ] 色彩角色表與圖例一致，色盲安全檢查通過。
- [ ] 沒有多餘標題橫幅與重複 caption。
- [ ] 圖在 100% 與縮到 50% 時都能讀。

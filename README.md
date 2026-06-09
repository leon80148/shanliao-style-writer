# shanliao-style-writer

以**黃山料**療傷／金句文體寫作或改寫繁體中文短文的 Claude Code skill。

手機滑讀短句、一篇守一個傷口、停頓自問後翻義、柔性截圖式收束。涵蓋失戀、想念、自我和解、家庭、友情、孤獨、長大等情緒題材，也能把平鋪直敘的心情、甚至衛教清單，改寫成有溫度、可單篇閱讀、可抽句流通的療傷散文。

> 本 skill 經外部模型（codex）以完整風格規格書嚴格鑑定，示範樣稿達 **97–98 分**（≥95 為「滿分神似」門檻）。

## 安裝

```
/plugin marketplace add leon80148/shanliao-style-writer
/plugin install shanliao-style-writer@shanliao-style-writer
```

## 用法

安裝後，在對話中描述需求即可觸發，例如：

- 「用黃山料風格寫一段關於想念的短文」
- 「幫我寫一則 IG 可以發的療傷小語，主題是放下一段感情」
- 「把這段失戀心情改寫得更有感、更像語錄」
- 「把這份高血壓衛教改寫成溫柔、有溫度的版本」

skill 會依「微情境或自問 → 排比／對照 → 翻義 → 從我推向你／我們 → 短句收束」的流程產出。

## 結構

```
shanliao-style-writer/
└── skills/shanliao-style-writer/
    ├── SKILL.md                       核心心法、情緒動線、五大鐵則、斷行/標點/密度/禁區
    └── references/
        ├── sentence-formulas.md       12 個句型公式
        ├── vocabulary.md              四組母題主題詞庫
        └── worked-examples.md         範例（含 codex 鑑定 97–98 分黃金範例）
```

## 設計依據

風格規格書見 [`docs/deep-research-report.md`](docs/deep-research-report.md)：以公開可得的繁體中文材料（書介、試閱、自序、章名、專欄、訪談）歸納而成。本 skill 的目標是**複製文體流程**（如何把情緒拆成短句並安放），而非模仿任何特定原句。

## 授權與聲明

仿風格寫作工具，產出為原創文字。「黃山料」為其本人之名，本專案與其本人無任何關聯，亦非其官方產品。

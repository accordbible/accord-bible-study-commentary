# 同心聖經研讀註釋（`ABSC-TC`）

> **專為深度研經打造的結構化、多資料庫整合逐節聖經註釋，涵蓋全本 66 卷正典（31,085 節）—— 提供英文（`ABSC`）、繁體中文（`ABSC-TC`）與簡體中文（`ABSC-SC`）三語版本。**

作為 **[《同心聖經譯本》（`ABT-TC`）](https://github.com/accordbible/ABT-TC)** 的結構化參考伴讀，`ABSC` 將豐富的聖經研究資料整合進**每一節經文條目**之中：並列譯本對照（`ABT-TC`、`ABT-P-TC` 與經節對齊之 `ABT-LXX-TC`）、22 類研經與翻譯註釋、希伯來／亞蘭／希臘原文形態表、文學與神學分類資料集、人物與地理背景、4K 聖經地圖與資訊圖表索引、新約引舊約、彌賽亞預言及詮釋史。

> 🌐 **語言版本：** [English (`README.md`)](README.md) · **繁體中文** · [简体中文 (`README-SC.md`)](README-SC.md)
>
> 🤝 **互補註釋：** 建議與 **[《同心聖經釋經註釋》（`ABEC`）](https://github.com/accordbible/accord-bible-exegetical-commentary)** 搭配使用——後者以全新撰寫的連貫學者級散文，逐節闡釋同樣 31,085 節經文。

---

## `ABSC` 與 `ABEC` 如何互補搭配？

兩套註釋皆完整涵蓋 **66 卷正典（1,189 章／31,085 節）**及英／繁／簡三語，各自發揮截然不同卻相輔相成的價值：

| | **同心聖經研讀註釋（`ABSC`）** *（本儲存庫）* | **[同心聖經釋經註釋（`ABEC`）](https://github.com/accordbible/accord-bible-exegetical-commentary)** |
|---|---|---|
| **風格定位** | 結構化、多面向**研經參考資料庫** | 全新撰寫、連貫流暢的**學者級釋經散文** |
| **核心優勢** | 廣度豐富、並列對照、原文字詞驗證、跨資料集連動 | 閱讀流暢、論證連貫、整合神學與牧養洞見 |
| **適合情境** | 深入查考、字詞研究、譯法驗證、跨卷交叉查詢 | 講道與教學預備、整章連貫研讀、靈修默想 |

---

## 版本與下載

| 版本代號 | 完整名稱 | AccordBible 模組（`.zip`） | 瀏覽 Markdown | 涵蓋節數 | 平均字數／節 |
|---|---|---|---|---:|---:|
| **`ABSC`** | Accord Bible Study Commentary | [`modules/ABSC.commentary.zip`](modules/ABSC.commentary.zip)（`34.9 MB` → 解壓 `~140 MB`） | [`en/README.md`](en/README.md)（66 卷） | **31,085**（`100%`） | ~3,511 字元 |
| **`ABSC-TC`** | 同心聖經研讀註釋（繁體中文） | [`modules/ABSC-TC.commentary.zip`](modules/ABSC-TC.commentary.zip)（`36.5 MB` → 解壓 `~133 MB`） | [`tc/README.md`](tc/README.md)（66 卷） | **31,085**（`100%`） | ~1,879 字 |
| **`ABSC-SC`** | 同心圣经研读注释（简体中文） | [`modules/ABSC-SC.commentary.zip`](modules/ABSC-SC.commentary.zip)（`36.4 MB` → 解壓 `~133 MB`） | [`sc/README.md`](sc/README.md)（66 卷） | **31,085**（`100%`） | ~1,878 字 |

> **總計：** **93,255 條逐節註釋**（`31,085 × 3` 語），經完整核對：`0` 缺漏、`0` 過短（`<150` 字）、`0` 殘留 HTML 標籤，並附 [`SHA256SUMS.txt`](SHA256SUMS.txt) 校驗碼。

---

## 六大核心特色

1. **多譯本並列對照**：每節收錄 `ABT-TC` 經文、對照 `ABT-P-TC`（意譯）及經節自動對齊之 **`ABT-LXX-TC`**（七十士譯本，如將希伯來文詩篇 23:1 對齊七十士譯本詩篇 22:1），並附希伯來／亞蘭／希臘原文。
2. **透明的原文形態分析表**：列出關鍵原文字詞、詞幹、音譯、文法形態與譯義，讓讀者能親自核對翻譯選擇。
3. **22 類研經與翻譯註釋**：涵蓋書卷總覽（`O`）、章節摘要（`Z`）、段落綜合（`S`）、修辭與詩歌結構（`A`）、翻譯註釋（`T`）、文法釋經（`E`）、字詞研究（`W`）、文本傳統（`D`）、古代近東與希羅歷史背景（`B`）、風俗文化（`C`）、地理（`J`）、律法與敬拜（`L`）、度量衡（`U`）、年表（`Y`）、神學主題（`H`）、交叉引用（`X`）、詮釋史（`P`）等。
4. **結構化專題資料集**：整合直接引語標註（說話者 → 對象‧體裁）、禱告、神蹟、比喻、聖約、節期、交錯結構、聖經人物、新約引舊約（MT 與 LXX 對照）、彌賽亞預言與應驗、神名與稱號、當代主題索引。
5. **聖經地圖與資訊圖表連動**：於相關經節連結 **`164` 幅 4K 聖經地圖**與 **`284` 幅經文資訊圖表**（各語系 `448 / 448` 索引完整驗證）。
6. **英／繁／簡三語同步**：繁體中文版遵循 `ABT-TC` 規範，簡體中文版透過 OpenCC（`t2s.json`）忠實轉換並同步更新版本標籤與語系連結。

---

## 文件與生態系

- [`docs/HOW_IT_WAS_MADE.md`](docs/HOW_IT_WAS_MADE.md) — 建置流程、經節對齊、OpenCC 轉換與品質審核（英文）
- [`docs/DATASET_INTEGRATION.md`](docs/DATASET_INTEGRATION.md) — 整合資料集完整清單（英文）
- **互補註釋：** [accord-bible-exegetical-commentary（`ABEC`）](https://github.com/accordbible/accord-bible-exegetical-commentary)
- **同心聖經譯本：** [ABT](https://github.com/accordbible/ABT) · [ABT-TC](https://github.com/accordbible/ABT-TC) · [ABT-SC](https://github.com/accordbible/ABT-SC)
- **七十士譯本：** [ABT-LXX](https://github.com/accordbible/ABT-LXX) · [ABT-LXX-TC](https://github.com/accordbible/ABT-LXX-TC) · [ABT-LXX-SC](https://github.com/accordbible/ABT-LXX-SC)
- **開放資料生態系：** [AccordBible](https://github.com/orgs/accordbible/repositories)

---

## 致謝與授權

由 **[黃以樂牧師（Eliran Wong）](https://github.com/eliranwong)** 策劃主持，並由多個 AI 模型協助資料整合、文本對齊、雙語編排、驗證與封裝。

> 本註釋懷著謙卑服事的心免費公開，並非為了取代經典紙本註釋或各家優秀譯本，而是盼望為認真研讀聖經的信徒與教導者提供透明、結構化且連結原文的研究工具。

版權所有 © 2027 **[黃以樂牧師（Eliran Wong）](https://github.com/eliranwong)**。數位流通依據 **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International（CC BY-NC-SA 4.0）** 授權免費分享（請標示出處 **[Eliran Wong](https://github.com/eliranwong)** 與 `https://accordbible.org`）。**紙本出版**或商業用途請洽 <support@accordbible.org>。詳見 [`LICENSE.md`](LICENSE.md)。

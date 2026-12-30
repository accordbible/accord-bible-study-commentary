# 同心圣经研读注释（`ABSC-SC`）

> **专为深度研经打造的结构化、多数据库整合逐节圣经注释，涵盖全本 66 卷正典（31,085 节）—— 提供英文（`ABSC`）、繁体中文（`ABSC-TC`）与简体中文（`ABSC-SC`）三语版本。**

作为 **[《同心圣经译本（中文简体版）》（`ABT-SC`）](https://github.com/accordbible/ABT-SC)** 的结构化参考伴读，`ABSC` 将丰富的圣经研究资料整合进**每一节经文条目**之中：并列译本对照（`ABT-SC`、`ABT-P-SC` 与经节对齐之 `ABT-LXX-SC`）、22 类研经与翻译注释、希伯来／亚兰／希腊原文形态表、文学与神学分类数据集、人物与地理背景、4K 圣经地图与资讯图表索引、新约引旧约、弥赛亚预言及诠释史。

> 🌐 **语言版本：** [English (`README.md`)](README.md) · [繁體中文 (`README-TC.md`)](README-TC.md) · **简体中文**
>
> 🤝 **互补注释：** 建议与 **[《同心圣经释经注释》（`ABEC`）](https://github.com/accordbible/accord-bible-exegetical-commentary)** 搭配使用——后者以全新撰写的连贯学者级散文，逐节阐释同样 31,085 节经文。

---

## `ABSC` 与 `ABEC` 如何互补搭配？

两套注释皆完整涵盖 **66 卷正典（1,189 章／31,085 节）**及英／繁／简三语，各自发挥截然不同却相辅相成的价值：

| | **同心圣经研读注释（`ABSC`）** *（本存储库）* | **[同心圣经释经注释（`ABEC`）](https://github.com/accordbible/accord-bible-exegetical-commentary)** |
|---|---|---|
| **风格定位** | 结构化、多面向**研经参考数据库** | 全新撰写、连贯流畅的**学者级释经散文** |
| **核心优势** | 广度丰富、并列对照、原文字词验证、跨数据集联动 | 阅读流畅、论证连贯、整合神学与牧养洞见 |
| **适合情境** | 深入查考、字词研究、译法验证、跨卷交叉查询 | 讲道与教学预备、整章连贯研读、灵修默想 |

---

## 版本与下载

| 版本代号 | 完整名称 | AccordBible 模块（`.zip`） | 浏览 Markdown | 涵盖节数 | 平均字数／节 |
|---|---|---|---|---:|---:|
| **`ABSC`** | Accord Bible Study Commentary | [`modules/ABSC.commentary.zip`](modules/ABSC.commentary.zip)（`34.9 MB` → 解压 `~140 MB`） | [`en/README.md`](en/README.md)（66 卷） | **31,085**（`100%`） | ~3,511 字符 |
| **`ABSC-TC`** | 同心聖經研讀註釋（繁體中文） | [`modules/ABSC-TC.commentary.zip`](modules/ABSC-TC.commentary.zip)（`36.5 MB` → 解压 `~133 MB`） | [`tc/README.md`](tc/README.md)（66 卷） | **31,085**（`100%`） | ~1,879 字 |
| **`ABSC-SC`** | 同心圣经研读注释（简体中文） | [`modules/ABSC-SC.commentary.zip`](modules/ABSC-SC.commentary.zip)（`36.4 MB` → 解压 `~133 MB`） | [`sc/README.md`](sc/README.md)（66 卷） | **31,085**（`100%`） | ~1,878 字 |

> **总计：** **93,255 条逐节注释**（`31,085 × 3` 语），经完整核对：`0` 缺漏、`0` 过短（`<150` 字）、`0` 残留 HTML 标签，并附 [`SHA256SUMS.txt`](SHA256SUMS.txt) 校验码。

---

## 六大核心特色

1. **多译本并列对照**：每节收录 `ABT-SC` 经文、对照 `ABT-P-SC`（意译）及经节自动对齐之 **`ABT-LXX-SC`**（七十士译本，如将希伯来文诗篇 23:1 对齐七十士译本诗篇 22:1），并附希伯来／亚兰／希腊原文。
2. **透明的原文形态分析表**：列出关键原文字词、词干、音译、文法形态与译义，让读者能亲自核对翻译选择。
3. **22 类研经与翻译注释**：涵盖书卷总览（`O`）、章节摘要（`Z`）、段落综合（`S`）、修辞与诗歌结构（`A`）、翻译注释（`T`）、文法释经（`E`）、字词研究（`W`）、文本传统（`D`）、古代近东与希罗历史背景（`B`）、风俗文化（`C`）、地理（`J`）、律法与敬拜（`L`）、度量衡（`U`）、年表（`Y`）、神学主题（`H`）、交叉引用（`X`）、诠释史（`P`）等。
4. **结构化专题数据集**：整合直接引语标注（说话者 → 对象‧体裁）、祷告、神迹、比喻、圣约、节期、交错结构、圣经人物、新约引旧约（MT 与 LXX 对照）、弥赛亚预言与应验、神名与称号、当代主题索引。
5. **圣经地图与资讯图表联动**：于相关经节链接 **`164` 幅 4K 圣经地图**与 **`284` 幅经文资讯图表**（各语系 `448 / 448` 索引完整验证）。
6. **英／繁／简三语同步**：简体中文版由 `ABSC-TC` 透过 OpenCC（`t2s.json`）忠实转换，并同步更新全部版本标签与语系链接。

---

## 文档与生态系

- [`docs/HOW_IT_WAS_MADE.md`](docs/HOW_IT_WAS_MADE.md) — 构建流程、经节对齐、OpenCC 转换与品质审核（英文）
- [`docs/DATASET_INTEGRATION.md`](docs/DATASET_INTEGRATION.md) — 整合数据集完整清单（英文）
- **互补注释：** [accord-bible-exegetical-commentary（`ABEC`）](https://github.com/accordbible/accord-bible-exegetical-commentary)
- **同心圣经译本：** [ABT](https://github.com/accordbible/ABT) · [ABT-TC](https://github.com/accordbible/ABT-TC) · [ABT-SC](https://github.com/accordbible/ABT-SC)
- **七十士译本：** [ABT-LXX](https://github.com/accordbible/ABT-LXX) · [ABT-LXX-TC](https://github.com/accordbible/ABT-LXX-TC) · [ABT-LXX-SC](https://github.com/accordbible/ABT-LXX-SC)
- **开放资料生态系：** [AccordBible](https://github.com/orgs/accordbible/repositories)

---

## 致谢与授权

由 **[黄以乐牧师（Eliran Wong）](https://github.com/eliranwong)** 策划主持，并由多个 AI 模型协助资料整合、文本对齐、双语编排、验证与封装。

> 本注释怀着谦卑服事的心免费公开，并非为了取代经典纸本注释或各家优秀译本，而是盼望为认真研读圣经的信徒与教导者提供透明、结构化且链接原文的研究工具。

版权所有 © 2027 **[黄以乐牧师（Eliran Wong）](https://github.com/eliranwong)**。数字流通依据 **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International（CC BY-NC-SA 4.0）** 授权免费分享（请标示出处 **[Eliran Wong](https://github.com/eliranwong)** 与 `https://accordbible.org`）。**纸本出版**或商业用途请洽 <support@accordbible.org>。详见 [`LICENSE.md`](LICENSE.md)。

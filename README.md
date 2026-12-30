# Accord Bible Study Commentary (`ABSC`)

> **A structured, dataset-rich, verse-by-verse Bible study commentary for all 66 canonical books (31,085 verses) — in English (`ABSC`), Traditional Chinese (`ABSC-TC`), and Simplified Chinese (`ABSC-SC`).**

Built as the structured reference companion to the **[Accord Bible Translation (`ABT`)](https://github.com/accordbible/ABT)**, `ABSC` brings together decades-worth of biblical reference tools inside **every single verse entry**: side-by-side translation comparison (`ABT`, `ABT-L`, `ABT-P`, and versification-aligned `ABT-LXX`), 22-lane study and translation notes, original Hebrew/Aramaic/Greek morphology tables, curated literary & theological datasets, named people, historical geography, 4K atlas & infographic links, NT-in-OT quotations, Messianic prophecies, and reception history.

> 🌐 **Languages:** **English** · [繁體中文 (`README-TC.md`)](README-TC.md) · [简体中文 (`README-SC.md`)](README-SC.md)
>
> 🤝 **Companion Commentary:** Read alongside **[Accord Bible Exegetical Commentary (`ABEC`)](https://github.com/accordbible/accord-bible-exegetical-commentary)** — our continuous, freshly authored prose exposition covering the same 31,085 verses.

---

## Why Use `ABSC` & `ABEC` Together?

Both commentaries cover all **66 canonical books (1,189 chapters / 31,085 verses)** in **English, Traditional Chinese, and Simplified Chinese** — and they are designed to **complement each other**, not duplicate each other:

| | **Accord Bible Study Commentary (`ABSC`)** *(this repo)* | **[Accord Bible Exegetical Commentary (`ABEC`)](https://github.com/accordbible/accord-bible-exegetical-commentary)** |
|---|---|---|
| **Style** | Structured, multi-panel **reference hub** | Continuous, freshly authored **scholarly prose** |
| **Core Strength** | Breadth, side-by-side data, word-level verification, cross-dataset links | Cohesive reading flow, exegetical argument, integrated theology & application |
| **Inside Every Verse** | `ABT`/`ABT-L`/`ABT-P`/`ABT-LXX` comparison · 22-lane study notes · original-language morphology table · direct speech & taxonomies · named people · atlas & infographic links · NT-in-OT · reception history | Header + verbatim `ABT` + original text · (1) Exegetical Exposition & Flow · (2) Lexical, Grammatical & Textual Analysis · (3) Historical Context, Biblical Theology & Application |
| **Best For** | Deep lookup, word studies, translation verification, cross-referencing | Sermon/teaching preparation, devotional study, reading a chapter end-to-end |

---

## Editions & Downloads

| Edition | Full Name | AccordBible Module (`.zip`) | Browse Markdown | Verses | Avg. Length / Verse |
|---|---|---|---|---:|---:|
| **`ABSC`** | Accord Bible Study Commentary | [`modules/ABSC.commentary.zip`](modules/ABSC.commentary.zip) (`34.9 MB` → `~140 MB` SQLite) | [`en/README.md`](en/README.md) (`66` books) | **31,085** (`100%`) | ~3,511 chars |
| **`ABSC-TC`** | Accord Bible Study Commentary (Traditional Chinese) 同心聖經研讀註釋 | [`modules/ABSC-TC.commentary.zip`](modules/ABSC-TC.commentary.zip) (`36.5 MB` → `~133 MB` SQLite) | [`tc/README.md`](tc/README.md) (`66` books) | **31,085** (`100%`) | ~1,879 chars |
| **`ABSC-SC`** | Accord Bible Study Commentary (Simplified Chinese) 同心圣经研读注释 | [`modules/ABSC-SC.commentary.zip`](modules/ABSC-SC.commentary.zip) (`36.4 MB` → `~133 MB` SQLite) | [`sc/README.md`](sc/README.md) (`66` books) | **31,085** (`100%`) | ~1,878 chars |

> **Total corpus:** **93,255 verse entries** (`31,085 × 3` languages), verified with `0` missing verses, `0` short stubs (`<150` chars), `0` raw HTML leftovers, and verified SHA-256 checksums in [`SHA256SUMS.txt`](SHA256SUMS.txt).

### How to Use
- **Read directly on GitHub:** Open [`en/`](en/README.md), [`tc/`](tc/README.md), or [`sc/`](sc/README.md) and browse any of the 66 canonical books in clean Markdown.
- **Load into AccordBible:** Download and unzip `modules/ABSC*.commentary.zip` to extract the native SQLite `.commentary` file (`Details` + `Commentary(Book, Chapter, Verse, Content)` indexed on `(Book, Chapter, Verse)` with clickable `<ref onclick="bcv(b,c,v)">...</ref>` cross-references).

---

## The Edge of `ABSC` — What Sets It Apart

1. **Four-Version Side-by-Side Comparison** — Every verse anchors verbatim `ABT` alongside `ABT-L` (Literal), `ABT-P` (Paraphrase), and versification-aligned **`ABT-LXX`** (Septuagint, for Old Testament books — e.g., aligning MT Psalm 23:1 with LXX Psalm 22:1), plus reconstructed original Hebrew/Aramaic or Greek text.
2. **Transparent Word-Level Morphology** — Every entry embeds a key original-language morphology table (*Word · Lemma · Transliteration · Morphology · ABT Sense*) so serious students can inspect translation choices directly rather than taking them on trust.
3. **22-Lane Study & Translator Notes** — Organizes Book Overviews (`O`), Chapter Summaries (`Z`), Pericope Syntheses (`S`), Poetics (`A`), Translation Notes (`T`), Grammar & Exegesis (`E`), Word Studies (`W`), Text Traditions (`D` — MT ↔ LXX & NT variants), ANE/Greco-Roman Background (`B`), Customs (`C`), Geography (`J`), Law & Worship (`L`), Measures (`U`), Chronology (`Y`), Theology (`H`), Cross-References (`X`), Reception History (`P`), and more into four crisp sections.
4. **Curated Structured Datasets** — Integrates Direct Speech spans (*Speaker → Addressee · Genre*), Prayers, Miracles, Parables, Covenants, Feasts, Chiasms, Named People, NT Quotations of the OT (MT vs. LXX), Messianic Prophecies & Fulfillments, Divine Names & Titles, and Modern Topical Index tags.
5. **Visual Atlas & Infographic Cross-Links** — Links relevant verses to **`164` 4K Bible Atlas maps** and **`284` scripture infographics** across English, Traditional Chinese, and Simplified Chinese (`448 / 448` links verified in each language).
6. **Three Languages, One Unified System** — English (`ABSC`), Traditional Chinese (`ABSC-TC`), and OpenCC-converted Simplified Chinese (`ABSC-SC`) stay aligned verse-for-verse with language-appropriate version labels and links.

---

## Structure of Every Verse Entry

Each verse is organized into a clean header plus four scholarly sections (empty sections omitted automatically):

1. **Header & Comparative Scriptural Text** — Clickable `<ref>` anchor, `ABT`/`ABT-L`/`ABT-P`/`ABT-LXX`, and original Hebrew/Aramaic/Greek line.
2. **Section 1 — Literary & Canonical Context** — Overviews, chapter summaries, pericopes, poetics, figures of speech, versification, direct speech, and literary taxonomies.
3. **Section 2 — Lexical, Grammatical & Textual Exegesis** — Translation notes, grammatical exegesis, word studies, key terms, names & meanings, textual traditions, and the morphology table.
4. **Section 3 — Historical, Cultural & Geographical Background** — ANE/Greco-Roman history, customs, geography, law & liturgy, units & measures, chronology, named people, atlas maps, and infographics.
5. **Section 4 — Biblical Theology, Intertextuality & Reception History** — Theological themes, cross-references, reception history (Second Temple, Rabbinic, Patristic, Reformation), NT quotations of the OT, Messianic prophecies, divine names, and topical index tags.

---

## Documentation

- [`docs/HOW_IT_WAS_MADE.md`](docs/HOW_IT_WAS_MADE.md) — Engineering pipeline, versification alignment, OpenCC TC→SC localization, and quality audits.
- [`docs/DATASET_INTEGRATION.md`](docs/DATASET_INTEGRATION.md) — Complete inventory of integrated AccordBible notes, morphology, and study datasets.
- [`SHA256SUMS.txt`](SHA256SUMS.txt) — SHA-256 checksums for all 3 zipped `.commentary` modules and all 201 Markdown files.

---

## AccordBible Open-Data Ecosystem

`ABSC` stands on open biblical datasets maintained across the **[AccordBible](https://github.com/orgs/accordbible/repositories)** ecosystem:

- **Companion Commentary:** [accord-bible-exegetical-commentary (`ABEC`)](https://github.com/accordbible/accord-bible-exegetical-commentary)
- **Primary Translations:** [ABT](https://github.com/accordbible/ABT) · [ABT-TC](https://github.com/accordbible/ABT-TC) · [ABT-SC](https://github.com/accordbible/ABT-SC)
- **Septuagint Translations:** [ABT-LXX](https://github.com/accordbible/ABT-LXX) · [ABT-LXX-TC](https://github.com/accordbible/ABT-LXX-TC) · [ABT-LXX-SC](https://github.com/accordbible/ABT-LXX-SC)
- **Reference Bases:** [accord-hebrew-bible](https://github.com/accordbible/accord-hebrew-bible) · [accord-greek-new-testament](https://github.com/accordbible/accord-greek-new-testament) · [accord-hebrew-greek-lexicon](https://github.com/accordbible/accord-hebrew-greek-lexicon) · [bible-names](https://github.com/accordbible/bible-names) · [bible-chronology](https://github.com/accordbible/bible-chronology) · [mapping-hebrew-bible-greek-septuagint](https://github.com/accordbible/mapping-hebrew-bible-greek-septuagint)

---

## Credits & License

Curated and directed by **[Eliran Wong](https://github.com/eliranwong)**, assisted by multiple AI models across data integration, textual alignment, bilingual localization, verification, and packaging.

> This commentary is offered humbly to serve serious Bible readers and teachers everywhere — not to replace classic print commentaries or other trusted translations, but to make structured, transparent, original-language-linked Bible study freely accessible to all.

Digital distribution is freely permitted under **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)** with proper attribution to **[Eliran Wong](https://github.com/eliranwong)** and AccordBible (`https://accordbible.org`). © 2027 **[Eliran Wong](https://github.com/eliranwong)**. For **printed publishing** or commercial permissions, please contact <support@accordbible.org>. See [`LICENSE.md`](LICENSE.md) for full details.

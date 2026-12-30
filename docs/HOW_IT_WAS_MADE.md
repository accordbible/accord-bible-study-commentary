# How `ABSC` Was Made

`ABSC` (**Accord Bible Study Commentary**) was compiled programmatically from the curated open-data layers of the AccordBible ecosystem into a unified, verse-indexed scholarly reference commentary covering all **66 canonical books (1,189 chapters / 31,085 verses)** across three languages.

## 1. Design Philosophy

Rather than duplicating narrative prose, `ABSC` was engineered as a **high-density, transparent research workspace** where every single verse brings together:
- Verbatim comparative Bible texts (`ABT`, `ABT-L`, `ABT-P`, and versification-aligned `ABT-LXX`)
- Reconstructed original Hebrew, Aramaic, and Greek text alongside morphological parsing
- Structured, typed study and translation notes (22 distinct lanes)
- Curated biblical datasets (direct speech, taxonomies, OT-in-NT quotations, Messianic prophecies, named people, topical index)
- Cross-links to 4K historical maps and scripture infographics

For readers seeking flowing, continuous scholarly exposition, `ABSC` pairs directly with its companion commentary: **[Accord Bible Exegetical Commentary (`ABEC`)](https://github.com/accordbible/accord-bible-exegetical-commentary)**.

## 2. Compilation Pipeline

1. **Canonical Verse Backbone** — Iterates over all 31,085 canonical verses from `ABT` / `ABT-TC` with exact `(Book, Chapter, Verse)` keys.
2. **Septuagint Versification Alignment** — Old Testament `ABT-LXX` / `ABT-LXX-TC` verses are aligned via the MT ↔ LXX versification mapping so that books with divergent numbering (such as Psalms and Jeremiah — e.g., MT Psalm `23:1` ↔ LXX Psalm `22:1`) display the correct Greek translation beside the Hebrew-based text.
3. **22-Lane Note Parsing & Categorization** — Extracts each typed note lane (`O`, `Z`, `S`, `A`, `F`, `I`, `V`, `T`, `E`, `W`, `K`, `M`, `D`, `B`, `C`, `J`, `L`, `U`, `Y`, `H`, `X`, `P`), strips internal markup, and routes it into the corresponding scholarly section. Empty sections are omitted cleanly.
4. **Original-Language Morphology Tables** — Pulls word-level morphology (`Word`, `Lexeme`, `Transliteration`, `Morphology`, `ABT Sense`) to render a clean Markdown verification table for every verse.
5. **Visual Asset Indexing** — Links relevant verses to `164` 4K Bible Atlas maps (`34_Bible_Atlas`) and `284` scripture infographics (`33_Infographics`), verified to resolve to real files in each language (`en/`, `tc/`, `sc/`).
6. **Simplified Chinese Localization (`ABSC-SC`)** — Converts `ABSC-TC` deterministically via **OpenCC (`t2s.json`)**, adapting all version identifiers (`ABT-TC` → `ABT-SC`, `ABT-P-TC` → `ABT-P-SC`, `ABT-LXX-TC` → `ABT-LXX-SC`) and all 448 image paths (`tc/*.png` → `sc/*.png`).
7. **SQLite Packaging & Verification** — Packages each language as a native AccordBible `.commentary` SQLite database (`Details` + `Commentary` indexed on `(Book, Chapter, Verse)`) with clickable `<ref onclick="bcv(b,c,v)">...</ref>` references, plus 66 per-book Markdown files and `SHA256SUMS.txt`.

## 3. Quality Audit Summary

| Check | `ABSC` (EN) | `ABSC-TC` (TC) | `ABSC-SC` (SC) |
|---|---:|---:|---:|
| Books / Verses | `66` / `31,085` | `66` / `31,085` | `66` / `31,085` |
| Missing verses | `0` | `0` | `0` |
| Short entries (`<150` chars) | `0` | `0` | `0` |
| Average chars / verse | `~3,511` | `~1,879` | `~1,878` |
| Leftover `TC` tags in `SC` | — | — | `0` |
| Verified `sc/` image links | — | — | `448 / 448` (`0` missing) |
| Zipped module size | `34.9 MB` | `36.5 MB` | `36.4 MB` |

## 4. Production Credits

Directed and curated by **[Eliran Wong](https://github.com/eliranwong)** (黃以樂牧師), assisted by multiple AI models across compilation, alignment, localization, verification, and documentation.

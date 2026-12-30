# Dataset Integration Reference (`ABSC`)

Every verse entry in `ABSC` draws selectively from the following structured layers (empty fields are cleanly omitted for that verse):

## Header — Comparative Text Layer

| Element | Source | Description |
|---|---|---|
| Primary Text | `ABT` / `ABT-TC` / `ABT-SC` | Verbatim signature Accord Bible Translation verse text |
| Literal Edition | `ABT-L` | Formal-equivalence rendering (English edition) |
| Paraphrase Edition | `ABT-P` / `ABT-P-TC` / `ABT-P-SC` | Smooth, theology-immersed paraphrase rendering |
| Septuagint Edition | `ABT-LXX` / `ABT-LXX-TC` / `ABT-LXX-SC` | Versification-aligned Old Testament Greek translation |
| Original Text | `morphology.sqlite` | Reconstructed Hebrew/Aramaic (OT) or Greek (NT) line |

## Section 1 — Literary & Canonical Context

- **Note Lanes:** `O` (Book Overview), `Z` (Chapter Summary), `S` (Pericope Synthesis), `A` (Poetics & Structure), `F` (Literary Detail), `I` (Imagery & Figures), `V` (Versification)
- **Study Datasets:** Direct Speech spans (*Speaker → Addressee · Genre*), Prayers, Miracles, Parables, Covenants, Feasts, and Chiasms

## Section 2 — Lexical, Grammatical & Textual Exegesis

- **Note Lanes:** `T` (Translation Notes), `E` (Grammar & Exegesis), `W` (Word Studies), `K` (Key Terms), `M` (Names & Meanings), `D` (Text Traditions — MT ↔ LXX & NT variants)
- **Morphology Table:** Key original-language tokens with Lemma, Transliteration, Morphological Parse, and ABT Sense

## Section 3 — Historical, Cultural & Geographical Background

- **Note Lanes:** `B` (Historical Background), `C` (Customs & Culture), `J` (Geography), `L` (Law & Worship), `U` (Units & Measures), `Y` (Chronology)
- **People & Visuals:** Named biblical persons (`biblePeople.data`), `164` 4K Bible Atlas map links (`34_Bible_Atlas`), and `284` scripture infographic links (`33_Infographics`)

## Section 4 — Biblical Theology, Intertextuality & Reception History

- **Note Lanes:** `H` (Theological Themes), `X` (Cross-References), `P` (Reception History — Second Temple, Rabbinic, Patristic, Reformation)
- **Study Datasets:** NT Quotations of the OT (MT vs. LXX alignment), Messianic Prophecies & Fulfillments, Divine Names & Titles, and Modern Topical Index tags

# Jamieson–Fausset–Brown Bible Commentary

![Source License](https://img.shields.io/badge/original%20text-Public%20Domain-blue)
![Repo License](https://img.shields.io/badge/repository-CC0--1.0-lightgrey)

A clean, structured Markdown edition of *Commentary Critical and Explanatory on the Whole Bible* (1871) by **Robert Jamieson**, **A. R. Fausset**, and **David Brown**. Covering all 66 books of the Bible alongside general introductions and chronological reference tables, this classic conservative exposition pairs Hebrew, Aramaic, and Greek textual insights with accessible prose. It is formatted in standard plain Markdown with Hugo-compatible YAML front matter, predictable directory and filename slugs, and canonical absolute Scripture links for both effortless reading and straightforward ingestion into static site generators (such as Hugo), Bible study applications, search indexes, and digital publishing pipelines.

The three authors divided the biblical canon into complementary sections: **Robert Jamieson** expounded Genesis through Esther (plus the general introduction to the Pentateuch and Historical Books); **A. R. Fausset** expounded Job through Malachi and 1 Corinthians through Revelation (plus the introductions to the Poetical Books, Prophetical Books, and Prophets of the Restoration); and **David Brown** expounded the four Gospels, Acts, and Romans (plus the chronological tables of Christ's parables, Christ's miracles, and the life of Paul).

## Metadata

| Field | Details |
| :--- | :--- |
| **Original Author** | Robert Jamieson (1802–1880), A. R. Fausset (1821–1910), and David Brown (1803–1897) |
| **Composition Date** | 1871 |
| **Original Language** | English |
| **Edition / Translator** | 1871 Complete Edition (Markdown digital edition) |
| **Repository Type** | Commentary |

## File Structure

All content is organized hierarchically by testament, book, and chapter across all 66 books of the Bible (`1,313` Markdown content files excluding `README.md`: `1,244` commentary, introduction, and table files + `69` `_index.md` section index files):

```text
.
├── .gitattributes
├── CITATION.cff
├── LICENSE
├── README.md
├── _index.md
├── introduction-pentateuch.md
├── introduction-poetical.md
├── introduction-prophetical.md
├── introduction-restoration.md
├── chronological-parables.md
├── chronological-miracles.md
├── chronological-paul.md
├── old-testament/
│   ├── _index.md
│   ├── genesis/
│   │   ├── _index.md
│   │   ├── chapter-1.md
│   │   └── ... (chapter-50.md)
│   ├── job/
│   │   ├── _index.md
│   │   ├── introduction.md
│   │   ├── chapter-1.md
│   │   └── ... (chapter-42.md)
│   └── ... (39 books: 40 _index.md files + 929 chapter/psalm files + 22 book introductions)
└── new-testament/
    ├── _index.md
    ├── matthew/
    │   ├── _index.md
    │   ├── introduction.md
    │   ├── chapter-1.md
    │   └── ... (chapter-28.md)
    └── ... (27 books: 28 _index.md files + 260 chapter files + 26 book introductions)
```

* **Root-level content files (`8` files):** `_index.md`, `4` general introductions (`introduction-pentateuch.md`, `introduction-poetical.md`, `introduction-prophetical.md`, `introduction-restoration.md`), and `3` chronological tables (`chronological-parables.md`, `chronological-miracles.md`, `chronological-paul.md`).
* **`old-testament/` (`39` books, `991` files):** `_index.md`, `39` book `_index.md` files, `929` chapter/psalm files (`779` `chapter-<n>.md` files plus `psalms/psalm-1.md` through `psalm-150.md`), and `22` `introduction.md` files (*Job* through *Malachi*).
* **`new-testament/` (`27` books, `314` files):** `_index.md`, `27` book `_index.md` files, `260` `chapter-<n>.md` files, and `26` `introduction.md` files (all New Testament books except *3 John*, which shares *2 John*'s introduction).

## Original Sources

* **Primary Source Edition:** Robert Jamieson, A. R. Fausset, and David Brown, *Commentary Critical and Explanatory on the Whole Bible* (1871; first editions published by William Collins, Sons, & Co., Glasgow/London, and S. S. Scranton & Co., Hartford, CT; CCEL print basis recorded as 1871, LCCN `BS491.J3`).
* **Digital Facsimile / Upstream Corpus:**
  * [Christian Classics Ethereal Library (CCEL) — Jamieson, Fausset, and Brown (`jfb.txt`)](https://www.ccel.org/ccel/jamieson/jfb.txt)
  * [Internet Archive — *Commentary Critical and Explanatory on the Whole Bible*](https://archive.org/details/english-christian-ebook-commentary-critical-and-explanatory-on-the-whole-bible-1)

## Editorial & Transcription Methodology

* **Digitization Method:** Derived from the public-domain CCEL plain-text edition and Internet Archive digital edition, converted into structured Markdown with Hugo YAML front matter and editorial normalization for readability and cross-author consistency.
* **Spelling & Punctuation:** Predominantly American English orthography (e.g., *honor*, *favor*, *labor*, *color*, though *Saviour* is frequently retained), preserving classical ligatures (`æ`, `œ`, `Æ`, `Œ`), currency symbols (`£`), Unicode em-dashes (`—`), ellipses (`…`), and `&c.`. Quotation marks designate a word used as a word, while italics are reserved for emphasis (replacing mid-sentence boldfacing from the print edition).
* **Pagination & Line Numbers:** Original print page numbers and line numbers are not retained; text is indexed by testament, book, chapter/psalm, and bolded verse/phrase lead-ins.
* **Omissions & Alterations:** All 66 biblical books, 4 general introductions, 48 book introductions, and 3 chronological reference tables are retained. The following editorial conventions have been applied throughout:
  * **Paragraph breaks for readability:** New paragraphs begin with each quoted portion of Scripture on which commentary is written.
  * **Standardized editorial markers:** Inconsistencies across the three authors have been standardized (for example, cross-reference markers such as `see on` and `Note`, `Margin` notes, ellipses `&c.`, inferential words, and alternate textual/marginal readings).
  * **Expanded scholarly abbreviations:** Common abbreviations are expanded for clarity:
    * `"cf."` → `"compare"` or `"for comparison"`
    * `"ed."` → `"edition"`
    * `"e.g."` → `"for example"` or `"for instance"`
    * `"i.e."` → `"that is"`
    * `"lit."` → `"literal"` or `"literally"`
    * `"LXX"` and `"Sept."` → *Septuagint*
    * `"MSS."` → `"manuscripts"`
    * `"N.B."` → `"Note"`
    * `"q.d."` → `"As if he should say"`
    * `"viz."` → `"namely"`
  * **Patristic & classical citations:** Greek and Latin work titles and abbreviations are rendered in their full English titles (for example, Irenæus' *Against Heresies*, Jerome's *On Illustrious Men*, Eusebius' *Ecclesiastical History*), using numeric `book.chapter.section` notation (e.g., `[Irenæus, *Against Heresies,* 4.18.3]`).
  * **Markdown normalization:** All-capitals headings and inline emphasis runs have been normalized to natural title/sentence casing, and structural/outline Roman numerals have been converted to standard Arabic or word numerals (while preserving historical/regnal names such as `Jeroboam II` and `Charles V`).

## Encoding & Structural Conventions

* **Format:** UTF-8 Markdown (CommonMark / GFM) with Unix (`LF`) line endings and Hugo-compatible YAML front matter (`title`, `linkTitle`, `description`, `author`, `weight`, plus `meta`, `group`, `listStyle`, `toc`, `year`, and `cascade` where applicable).
* **Reference System:**
  * Hierarchical testament/book/chapter directory slugs (`old-testament/<book>/chapter-<n>.md`, `old-testament/psalms/psalm-<n>.md`, `new-testament/<book>/chapter-<n>.md`), with `# <Book> — Chapter <n>` (or `# <Book> — Introduction`) level-1 headings and explicit `author` attribution per file.
  * Standardized Scripture citations use explicit book, chapter, and verse references throughout (replacing `ch.`/`chs.` and `vs.`/`vss.`, and citing first and last verses when an entire chapter is referenced). Canonical Bible references link via absolute Hugo-ready paths (`/bible/kjv/<book-slug>/chapter-<n>`, and `/bible/kjv/psalms/psalm-<n>` for Psalms; `64,011` links across the corpus).
* **Annotations & Apparatus:**
  * `**n. quoted phrase**—commentary`: Bold verse numbers and quoted Scripture phrases separated from exposition by an em-dash (`—`). Interpolated passages within quoted verses are formatted as separate bolded verse phrases followed by an em-dash and explanation:

    > **notwithstanding**—or more simply, "but."
    >
    > **being warned of God in a dream, he turned aside**—withdrew.
    >
    > **into the parts of Galilee**—or the Galilean parts.

  * `[...]` square brackets enclose Scripture references added to quotations and allusions (e.g., `[[Ps 33:9](/bible/kjv/psalms/psalm-33)]`), cited scholars and patristic works (e.g., `[Hitchcock]`, `[Irenæus, *Against Heresies,* 4.18.3]`), and editorial clarifications.
  * `| ... |` GFM tables are used in the three chronological tables (`chronological-parables.md`, `chronological-miracles.md`, `chronological-paul.md`) and three tabular commentary chapters (*Numbers 26*, *Numbers 31*, and *1 Chronicles 29*).
  * `> ...` blockquotes appear in 20 files for inset poetry, hymns, and extended quotations.
  * No Markdown footnotes (`[^1]`), raw HTML tags, HTML entities, or inline page comments are used.

## Citation

If you use this repository in research or another project, please cite both the repository and the underlying source edition:

```text
LyteWord. (2026). Jamieson–Fausset–Brown Bible Commentary (Digital Edition). GitHub.
https://github.com/lyteword/jfb-commentary
```

Machine-readable citation metadata is available in [`CITATION.cff`](./CITATION.cff).

## Licensing & Public Domain Status

* **Original Text:** The underlying historical work (*Commentary Critical and Explanatory on the Whole Bible*, 1871, by Robert Jamieson, d. 1880; A. R. Fausset, d. 1910; and David Brown, d. 1897) is in the **Public Domain** worldwide (published prior to 1931 in the United States and all co-authors deceased more than 70 years ago under life+70 copyright terms).
* **Repository Contributions:** All formatting, markup, metadata, and editorial work created by LyteWord are dedicated to the public domain under **CC0 1.0 Universal** (see [`LICENSE`](./LICENSE)).

## Contributing & Errata

Spot a typo, OCR artifact, or broken link?
* Open an **Issue** with the file path, line number (or section heading), the incorrect text, and a screenshot or link to the corresponding page in the original source.

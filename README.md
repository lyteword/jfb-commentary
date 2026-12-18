# Jamieson–Fausset–Brown Bible Commentary (Markdown)

A clean, structured Markdown edition of *Commentary Critical and Explanatory on the Whole Bible* (1871) by **Robert Jamieson**, **A. R. Fausset**, and **David Brown**.

---

## Purpose

This repository presents the classic Jamieson–Fausset–Brown (JFB) verse-by-verse Bible commentary in standard plain Markdown (`.md`) files. It is designed for:

- **Effortless reading:** Clean, readable formatting in GitHub, local Markdown editors, and documentation viewers.
- **Software & web integration:** Predictable directory and filename slugs, standard Markdown headings/tables/emphasis, and canonical absolute Scripture links (`/bible/kjv/<book>/chapter-<n>` and `/bible/kjv/psalms/psalm-<n>`) for straightforward ingestion into static site generators (such as Hugo), Bible study applications, search indexes, and digital publishing pipelines.

---

## Repository Structure

All content is organized hierarchically by testament, book, and chapter across all 66 books of the Bible (`1,313` Markdown content files total: `1,244` commentary, introduction, and table files + `69` `_index.md` section index files):

```text
.
├── README.md
├── LICENSE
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
│   └── ... (39 books: 40 _index.md files + 929 chapter files + 22 book introductions)
└── new-testament/
    ├── _index.md
    ├── matthew/
    │   ├── _index.md
    │   ├── introduction.md
    │   ├── chapter-1.md
    │   └── ... (chapter-28.md)
    └── ... (27 books: 28 _index.md files + 260 chapter files + 26 book introductions)
```

- **Root-level files (`8` content files):** `_index.md`, `4` general introductions (`introduction-pentateuch.md`, `introduction-poetical.md`, `introduction-prophetical.md`, `introduction-restoration.md`), and `3` chronological tables (`chronological-parables.md`, `chronological-miracles.md`, `chronological-paul.md`).
- **`old-testament/` (`39` books, `991` files):** `_index.md`, `39` book `_index.md` files, `929` chapter/psalm files (`779` `chapter-<n>.md` files plus `psalms/psalm-1.md` through `psalm-150.md`), and `22` `introduction.md` files (*Job* through *Malachi*).
- **`new-testament/` (`27` books, `314` files):** `_index.md`, `27` book `_index.md` files, `260` `chapter-<n>.md` files, and `26` `introduction.md` files (all New Testament books except *3 John*, which shares *2 John*'s introduction).
- **Scripture links:** Canonical Bible references link using absolute Hugo-ready paths (`/bible/kjv/<book-slug>/chapter-<n>`, and `/bible/kjv/psalms/psalm-<n>` for Psalms).

---

## Formatting & Editorial Conventions

In preparing this digital edition for readability and reference use, the following conventions have been applied:

1. **Paragraph breaks for readability:** New paragraphs begin with each quoted portion of Scripture on which commentary is written.
2. **Scripture references:** Standardized book abbreviations and chapter/verse citations are used throughout. When an entire chapter is referenced, the first and last verses are included, and abbreviations such as `ch.`/`chs.` and `vs.`/`vss.` have been replaced with explicit book, chapter, and verse citations.
3. **Bracketed references:** Scripture references added to quotations and allusions in the commentary are enclosed within square brackets.
4. **Standardized editorial markers:** Inconsistencies across the three authors have been standardized (for example, cross-reference markers such as `see on` and `Note`, `Margin` notes, ellipses `&c.`, inferential words, and alternate textual/marginal readings).
5. **Expanded abbreviations:** Common scholarly abbreviations are expanded for clarity:
   - `"cf."` → `"compare"` or `"for comparison"`
   - `"ed."` → `"edition"`
   - `"e.g."` → `"for example"` or `"for instance"`
   - `"i.e."` → `"that is"`
   - `"lit."` → `"literal"` or `"literally"`
   - `"LXX"` and `"Sept."` → *Septuagint*
   - `"MSS."` → `"manuscripts"`
   - `"N.B."` → `"Note"`
   - `"q.d."` → `"As if he should say"`
   - `"viz."` → `"namely"`
6. **Patristic & classical citations:** Greek and Latin work titles and abbreviations are rendered in their full English titles (for example, Irenæus' *Against Heresies*, Jerome's *On Illustrious Men*, Eusebius' *Ecclesiastical History*), using numeric book.chapter.section notation (e.g., `[Irenæus, *Against Heresies,* 4.18.3]`).
7. **Quotation marks & italics:** Quotation marks designate a word used as a word, while italics are reserved for emphasis (replacing mid-sentence boldfacing from the print edition).
8. **Interpolated passages:** Interpolations within quoted verses are formatted as separate bolded verse phrases followed by an em-dash and explanation:

   > **notwithstanding**—or more simply, "but."
   >
   > **being warned of God in a dream, he turned aside**—withdrew.
   >
   > **into the parts of Galilee**—or the Galilean parts.

9. **Markdown normalization:** All-capitals headings and inline emphasis runs have been normalized to natural title/sentence casing, and structural/outline Roman numerals have been converted to standard Arabic or word numerals (while preserving historical/regnal names such as `Jeroboam II` and `Charles V`).

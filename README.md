# UMTIK 2026 Manuscript LaTeX Template (English / Turkish)

🇹🇷 **Türkçe**: [README_TR.md](README_TR.md)

A LaTeX template for preparing manuscripts for the **21st International Conference
on Machine Design and Production (UMTIK 2026)**, August 19–21, 2026, Istanbul,
Türkiye. It reproduces the formatting of the official UMTIK 2026 MS-Word template
(`Templateumtik2026_English.docx`) and provides both **English** and **Turkish**
versions.

> 🇹🇷 *UMTIK 2026 (21. Uluslararası Makina Tasarım ve İmalat Konferansı) bildirileri
> için, resmi MS-Word şablonunun biçimini birebir yeniden üreten İngilizce ve
> Türkçe LaTeX şablonu.*

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

## Quick Links

- **[Open in Overleaf](https://www.overleaf.com/read/trbsdcsffhxn#ea3aa9)** — start using the template immediately (no installation required)
- **[GitHub Repository](https://github.com/bankh/UMTIK_Template_EN-TR)** — download and customize locally

> In Overleaf, set `umtik2026_English.tex` or `umtik2026_Turkish.tex` as the main
> document (Menu → Main document) to compile the language you want.

## Features

- **Faithful** to the official UMTIK 2026 manuscript guidelines (page layout, fonts, header, spacing)
- **Bilingual** — ready-to-use English and Turkish documents sharing one style file
- **Running header** with the conference logo and name on every page; no page numbers
- **Full Turkish character support** (İ, ı, ş, ğ, ç, ö, ü) with `pdflatex`
- **Well-documented** — clear comments throughout the style file and documents

## Quick Start

You need a LaTeX distribution (TeX Live, MiKTeX, or MacTeX). Compile with
**pdfLaTeX**, twice, so the running header settles:

```bash
# English
pdflatex umtik2026_English
pdflatex umtik2026_English

# Turkish
pdflatex umtik2026_Turkish
pdflatex umtik2026_Turkish
```

## File Structure

```
UMTIK_Template/
├── umtik2026.sty            # Style package — all UMTIK formatting & macros
├── umtik2026_English.tex    # English manuscript (start here for EN papers)
├── umtik2026_Turkish.tex    # Turkish manuscript (start here for TR papers)
├── umtik_logo.jpeg          # Conference logo used in the running header
├── umtik2026_English.pdf    # Reference output (English)
├── umtik2026_Turkish.pdf    # Reference output (Turkish)
├── README.md                # This file (English)
├── README_TR.md             # Turkish readme
├── LICENSE                  # CC BY 4.0
└── .gitignore               # LaTeX ignore rules
```

## Document Structure (UMTIK formatting)

### Page Layout
- **Page size**: A4 (210 × 297 mm)
- **Margins**: 2.5 cm on all sides
- **Page limit**: 15 pages (full manuscript)
- **Spacing**: 1.5 line spacing, full-justified
- **Paragraphs**: no indentation; 6 pt of space after each paragraph
- **Header/Footer**: conference logo + name in the running header on every page; **no page numbers**

### Title and Authors
- **Title** (`\umtiktitle`): 12 pt, Arial, bold, capitals, flush left
- **Authors** (`\umtikauthor{Name LASTNAME}{e-mail}{Affiliation, ZIP, City, Country}`):
  bold name (last name in capitals), italic e-mail, then affiliation

### Abstract and Keywords
- **Abstract**: under the `ABSTRACT` / `ÖZET` main heading, maximum 100 words
- **Keywords**: bold run-in label, not numbered

### Headings
- **Main headings** (`\umtikheading`): bold capitals, numbered, one blank line above
- **Secondary headings** (`\umtiksecondary`): bold, title case
- **Subheadings** (`\umtiksub`): underlined run-in word; text continues after the colon

### Tables, Figures, Equations
- **Tables**: caption **above**, centered, "Table N. ..." (`\captionsetup` configured)
- **Figures**: caption **below**, centered, "Figure N. ..."
- **Equations**: left-aligned, with the equation number in parentheses flush right (`fleqn`)

### References
- **In-text**: `[Author_Last_Name, Year]`
- **List**: numbered, with the author/year in bold (journal articles, books, theses, proceedings)

## Fonts

The official template uses **Arial** (body) and **Times New Roman** (header). With
`pdflatex` these are mapped to their standard, visually-near substitutes —
**Helvetica** (`helvet`) and **Times** (`mathptmx`). If you need the exact Arial /
Times New Roman fonts, switch to LuaLaTeX/XeLaTeX with `fontspec` and point it at
the installed font files.

## Switching the header language

The running-header text defaults to English. To change it (already done in the
Turkish document), override the two lines in your preamble:

```latex
\renewcommand{\umtikheaderlineone}{21.\ Uluslararası Makina Tasarım ve İmalat Konferansı}
\renewcommand{\umtikheaderlinetwo}{19--21 Ağustos 2026, İstanbul, Türkiye}
```

## Requirements

Standard LaTeX packages, all included in full distributions: `geometry`,
`mathptmx`, `helvet`, `fancyhdr`, `graphicx`, `amsmath`, `enumitem`, `caption`,
`setspace`, `hyperref`, `microtype`.

## Version History

- **v1.0** (2026-05-22)
  - Initial release
  - English and Turkish versions
  - Faithful reproduction of the official UMTIK 2026 MS-Word template

## License

Released under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
See [LICENSE](LICENSE). The conference name, logo, and official guidelines remain
the property of their respective owners.

## Contact

**Prepared by**: Hasan Sinan Bank
**Email**: sinan.bank@colostate.edu
**Affiliation**: Colorado State University
**Repository**: https://github.com/bankh/UMTIK_Template_EN-TR

## Acknowledgements

This template is based on the official UMTIK 2026 manuscript preparation guidelines
(`Templateumtik2026_English.docx`). Thanks to the UMTIK organizing committee for the
original template.

---

**Happy writing!**

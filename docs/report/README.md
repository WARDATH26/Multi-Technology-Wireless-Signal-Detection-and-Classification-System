# Birzeit ECE Graduation Project Report - LaTeX Template

## Compile
- Overleaf: upload the zip (New Project -> Upload Project), then
  Menu -> Compiler -> **LuaLaTeX** (XeLaTeX also works).
- Locally: `latexmk -lualatex main.tex`

## Where to edit
| File | What |
|---|---|
| `main.tex` | Project title, student names/IDs, supervisor, date, chapter order |
| `frontmatter/` | Abstract (EN + AR), acknowledgement, abbreviations, notations |
| `chapters/` | One file per chapter |
| `appendices/` | Use `\appendixchapter{Title}` (pages become A1, A2, ...) |
| `references.bib` | IEEE references, cite with `\cite{key}` |
| `figures/` | Images |
| `settings.tex` | Formatting rules (normally no need to touch) |

## Rules already applied (faculty writing rules)
- A4, Times-style 12 pt, captions 11 pt, 1.5 line spacing
- Margins: top 2.5 cm, bottom 3 cm, left 3.5 cm, right 2 cm
- Page number centred at the bottom; roman numbers for front matter, 1, 2, 3 for the body, A1, A2 for appendices
- Figures "Fig. 3.5" (caption below), tables "Table 2.7" (caption above), equations (3.1)
- Long tables repeat the caption with "(continued)"
- Every chapter starts on a new page; headings limited to 3 levels (e.g. 2.3.5)
- Limits to keep in mind: body <= 50 pages, appendices <= 10 pages; abstracts one page each

## Handy commands
- Cross-reference: `\cref{fig:block}` -> "Fig. 1.1", `\cref{eq:fspl}` -> "Eq. (3.1)"
- Abbreviation: `\abbr{IoT}{Internet of Things}` inside `abbreviations`
- Arabic text inside English: `\foreignlanguage{arabic}{...}`
- Running header with short title: in `settings.tex` change `\ShowHeaderfalse` to `\ShowHeadertrue`

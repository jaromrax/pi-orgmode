---
name: orgmode-a5a6-booklet
description: Org-document producing a pdf A5, A6 or A7 page(s) - a booklet, or a single page reference card, like a cheatsheet or shopping list
---

# Org document (A5/A6/A7 booklet)

This produced document can use all org-mode skills and properties, just the format is adapted so that it is easy to read / easy to access information, typically a contracted/structured information of the type of a shopping list, cheatsheet.

Default paper is **A5**. **A7** for the Brother 62mm printer. **A6** for longer texts (paper print, not Brother).

## Canonical example

`testing_cheatsheet_a7_visidata.org` (VisiData cheatsheet) - user-confirmed: true A7 page in viewer and on paper, readable on the Brother 62mm printer (the printer scales whatever PDF page it gets to 62mm, so just make the PDF page the right size). The skill recipe below is a summary; the `.org` file is authoritative. The A6 two-column variant is untested so far.

## A7 recipe (copy-paste header)

```org
#+OPTIONS: toc:nil num:nil author:nil date:nil _:nil ^:nil tex:t
#+LATEX_CLASS: article
#+LATEX_CLASS_OPTIONS: [10pt]
#+LATEX_HEADER: \usepackage[paperwidth=74mm,paperheight=105mm,margin=4mm,top=4mm,bottom=4mm]{geometry}
#+LATEX_HEADER: \pagestyle{empty}
```

Body pattern (current best idiom - podman/srim sheets):

```org
#+LATEX: \noindent{\fontsize{12}{14}\selectfont\textbf{Visidata -cheatsheet}}\vspace{1mm}
#+LATEX: {\fontsize{8}{10}\selectfont

#+LATEX: \noindent{\fontsize{10}{12}\selectfont\textbf{Block title}}\par\vskip-2mm
\vspace{-1mm}
| ~key~ | reminder |
# (more | key | reminder | rows here)
\vskip -3mm
#+LATEX: \par}
```

Command-sheet header tweaks (long tt lines): `margin=4mm,left=2mm` in geometry, `\setlength{\parindent}{0pt}`, `\setlength{\tabcolsep}{0pt}`, left-aligned tables via end-of-file `Local Variables: org-latex-tables-centered: nil`, body down to `\fontsize{7}{9}` if needed.

## Compacting techniques (from the canonical example)

- Bare `\vskip -2mm` text lines before a table and `\vskip -3mm` after it (org passes them through as LaTeX); combined with `\par\vskip-2mm` at the end of the title line this stacks title and table tightly but still nicely.
- Merge two related keys into ONE table row: `| ~#~ | set type integer ~g#~ all cols integer |` (saves a full row).
- An empty `| |` row works as a visual spacer inside a table (e.g. between type rows and display rows) without starting a new block.
- Refinements from the podman sheet: bare `\vspace{-1mm}` text lines before a table (verified effective - bare `\vskip` lines had no visible effect); command sheets use single-column tables (key column dropped as redundant) with long commands manually split across rows using `...` continuation (`| ... > file |`).
- Long structured values (SRIM dirname): one plain explain-row (`dir = proj,E,targ,thick,N,ang`) + the example split over `...`-continuation rows (`e.g. ..._proj-h1_...`, `..._E-..._targ-Si_...`, ...). Same trick as command splits.

## Rules

- Use `#+LATEX_CLASS: article` (built-in, zero-config). KOMA (`scrartcl`/`scrbook`) only if the user has them in `org-latex-classes` - otherwise export fails with `Unknown LaTeX class`.
- Standard `article` knows only `a4/a5/b5/letter/legal` paper and `10/11/12pt` sizes. Unknown options (`a7paper`, `8pt`) are **silently ignored**. True page size always comes from `geometry` `paperwidth/paperheight` (it sets the PDF page box); sub-10pt type via an explicit `{\fontsize{8}{10}\selectfont ... \par}` group. Size commands (`\large`, `\Large`) stay glued to the 10pt class base, so size titles explicitly too.
- No `#+TITLE` on small formats (no title block waste). Head line is `\noindent{\fontsize{12}{14}\selectfont\textbf{<name>}}\vspace{1mm}`.
- Block titles are NOT `*` headlines (too big, too much spacing) but `#+LATEX: \noindent{\fontsize{10}{12}\selectfont\textbf{...}}\par\vskip-2mm` lines (negative skip pulls the table up under the title; bare `\vskip` in horizontal mode errors, hence `\par` first), each followed by a `\vspace{-1mm}` text line, blocks separated by `\vskip -3mm` after the table / `\vspace{1mm}` before the next title.
- Tables have NO header row (`Keys | Reminder` dropped, one row saved per table); block title lines are the titles.
- Keys in `~tt~` (code face). Two chars can't use it: `|` (even `\|` inside `~...`/`=...` still splits the cell - use `@@latex:\texttt{z\textbar}@@`) and `~` itself (`~~~` parses as empty - use `@@latex:\texttt{\textasciitilde}@@`).
- A5 may use ONE `multicols` environment around the whole body (`#+LATEX: \raggedcolumns` + `\begin{multicols}{2}` ... `\end{multicols}`), never one env per block (per-block envs balance unpredictably). A7 is single column (two columns at 74mm are unreadable).

## Capacity guidance

- The canonical A7 example content (3 blocks, 20 key rows incl. one merged double-key row) **fills exactly one A7 page** (74x105mm at 8pt) - treat ~20 rows as the A7 capacity ceiling (the SRIM sheet at ~18 rows also fits one page).
- Longer text: switch to **A6** (`paperwidth=105mm,paperheight=148mm`), NOT the Brother 62mm printer. A6 re-opens the possibility of 2 columns (`multicols`) again.
- A6 on the Brother prints scaled down (105 -> 62mm) and is hard to read; A7 prints at ~1:1.

## Test files

- `testing_cheatsheet.org` - A5 iteration target (VisiData cheatsheet, 2-column).
- `testing_cheatsheet_a7_visidata.org` - canonical A7 example (see above).
- `testing_cheatsheet_a7_podman.org` - second A7 example (long commands in the reminder column, they wrap; `|` via `\textbar`, `<...>` via `\textless{}`/`\textgreater{}` inside `@@latex:\texttt{...}@@`).
- `testing_cheatsheet_a7_srim.org` - third A7 example, first approximation (few `./srim_trim` / `./srim_sr` one-liners from `examples_srim.md`; single-column command tables, `...` continuation splits, trailing `Info` box = single-column normal-text (non-tt) table).
- PDF/LaTeX export is the user's job - the skill only owns the `.org` sources.
- Brother 62mm print (confirmed working for ALL THREE A7 sheets): `qltool -i testing_cheatsheet_a7_visidata.pdf` / `qltool -i testing_cheatsheet_a7_podman.pdf` / `qltool -i testing_cheatsheet_a7_srim.pdf` - shows/sends the A7 PDFs to the printer at ~1:1, nice output.

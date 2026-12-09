---
name: transfer-notes
description: Port Nikhil's handwritten annotations (notes + highlights) from an annotated PDF of a paper/book into its LaTeX source (often a newer arXiv version), one chapter/section at a time. Use when asked to port/transfer notes or highlights for a chapter or section, to compare a PDF's annotations against the tex, or to set up note-porting for a new annotated PDF.
---

# transfer-notes

Port annotations from an **annotated PDF** (often an older version, e.g. arXiv v1) into the **LaTeX source**
(often a newer version). Argument: a chapter/section name, optionally which project.
Be concise in every report: tables and one-liners, no narration.

## Projects
Per-document settings (paths, main file, page offset, progress, document-specific decisions) live in
`projects/<name>.md` next to this file. Read the matching one first.
- `projects/principles-of-diffusion.md` — *The Principles of Diffusion Models* (arXiv 2510.21890, v1 PDF → v3 tex).

**New document?** Ask for the annotated PDF and source dir if not given, then create `projects/<name>.md`
with: annotated PDF path + version, source dir + version, main tex file, macro file, page offset
(PDF index − printed page), annotation colors, and an empty Progress list. Add the macros below to the
preamble if missing. Update the Progress list after every finished chapter.

## Ground rules
- **Source text always wins.** Authors' rewording between the annotated and source versions is never a conflict and is never reported.
- **Conflict = an annotation targets text the source changed or removed.** Report these (with the analog sentence in the source if one exists, or "drop") and wait for Nikhil's decision. Never resolve silently.
- Two phases: **report first, edit only after go-ahead.**
- Port highlights too, not just handwritten notes. Don't highlight Nikhil's own notes.
- Lightly fix slips in his notes (variable names, swapped labels) and mention each fix in one line.
- If PDF and source are the same version, there are no conflicts — skip that part of the report.

## Style rules for ported notes (in priority order)
1. **Expand equalities in place.** When a note justifies a step in an existing derivation, insert the intermediate equalities directly into the original display (blue lines/members inside the authors' align) — never a separate "Why? ..." block after it.
2. **No parentheses around notes.** Write inline notes as regular sentences, not "(...)" asides, unless a parenthetical is genuinely the natural form (e.g., a one-word gloss).
3. **Formal explanations get a \textit{Proof.} block**, ending with $\blacksquare$ — never a "Why?" label. Standalone blocks are only for self-contained lemmas/proofs the text doesn't already contain.
4. **Minimize words in derivations.** Prefer chains of math; add prose only where a step is genuinely confusing. A trailing half-sentence naming the facts used beats interleaved narration.
5. **Never abridge his derivations.** Every step from the handwritten chain goes in, in his order (only slips corrected, each mentioned in one line of the report).
6. **Label equalities with the fact used**, on the sign itself: `\overset{(\ref{eq:...})}{=}` (not `\eqref`, which cleveref expands to the word "equation"), `\overset{\text{Bayes}}{=}`, `\overset{\text{L1}}{=}`, rather than a trailing "using (5.2.9) in the second line". Write every term out and show cancellations explicitly (`\cancel{}`) instead of saying "the terms cancel". (Nikhil, 2026-11-05.)

## Macros
Add to the preamble / macro file if the document doesn't have them yet (plus `\usepackage{cancel}`):
```latex
\definecolor{notesblue}{HTML}{0B2E8A}
\newcommand{\nk}[1]{{\color{notesblue}#1}}                                  % inline note
\newenvironment{nknote}{\par\begingroup\color{notesblue}}{\endgroup\par}   % block note
\usepackage{soul}
\definecolor{noteshl}{HTML}{FFF2A8}
\sethlcolor{noteshl}
\newcommand{\nkh}[1]{\hl{#1}}                                               % highlighted text
\newcommand{\nkhm}[1]{{\setlength{\fboxsep}{1.5pt}\colorbox{noteshl}{$\displaystyle #1$}}}  % highlighted math
```
| Macro | Use | Pitfall |
|---|---|---|
| `\nk{...}` | inline blue note (full sentences, per style rule 2) | no leading space inside (`\color` eats it): write `word \nk{Note ...}` |
| `\begin{nknote}...\end{nknote}` | blue block: paragraphs, displays, tikz | **not** directly after a run-in `\paragraph{...}` (its `\par` pushes the heading into the margin) — use `\begingroup\color{notesblue} ... \endgroup` there |
| `\nkh{...}` | yellow text highlight (`soul \hl`, breaks across lines) | no `\ref`/`\Cref`/`\underline`/footnotes inside (keep them outside); `$...$` is fine; use ASCII `'`, not curly quotes (break soul under inputenc) |
| `\nkhm{...}` | yellow box around a piece of display math | math mode only |
Use the document's own notation macros in notes (list them in the project file).

## Workflow
1. **Locate.** Tex file: `grep -rn "\\chapter{<title>" *.tex` (or `\section`). PDF pages: scan headers with
   `pdftotext -f N -l N <annotated.pdf> -` over a range (use the project's page offset).
   Then view the pages as images (render with `pdftoppm -png -r 100 -f N -l N <annotated.pdf> <out>` if you can't
   open the PDF directly) — annotations are handwritten, so `pdftotext` alone misses them.
2. **Report** (no edits): (a) list of notes by page, (b) list of highlighted phrases, (c) conflicts table
   (annotation → what the source did → recommended resolution), (d) any slips you'd fix. Stop and wait.
3. **Apply** with a Python script of assert-anchored string replacements (`assert s.count(old)==1`), after
   copying the file to a scratch/temp directory. Never blind-edit. Sketches → small inline tikz (`color=notesblue`).
4. **Build & verify** from the source dir:
   `latexmk -pdf -interaction=nonstopmode -file-line-error -outdir=build <main>.tex`
   (on macOS first `export PATH=/Library/TeX/texbin:$PATH`).
   Check the log **with Python, not `grep -c`** (grep -c has printed blank in some shells): lines starting `!` or matching
   `\.tex:\d+: ` = errors; `Overfull` lines between this file's marker and the next file's = layout to fix
   (split long `align*` lines; move inline `\det(\cdot)` into a display). Then view the changed pages of
   `build/<main>.pdf` (locate them by `pdftotext` scan) and eyeball blue/yellow placement and margins.
5. **Report**: one table "annotation → where it landed (file line / PDF page)", build stats, fixes made.
   Update the project file's Progress list.

## General pitfalls
- Some file-writing/editing tools strip trailing whitespace, and arXiv tex often has trailing-space line ends — anchor on single lines without the line end, never on multi-line spans that end in a space.

---
name: paper-notes
description: Keep Nikhil's daily paper-reading log in the LaTeX project `paper_notes/`. Use when he shares a paper's website and/or arXiv link to start a new entry (create the header immediately), or after discussing a paper to fill in its Insights, Questions, and Future Directions sections.
---

# paper-notes

One LaTeX project, `paper_notes/` (repo root), one entry per paper.
- `main.tex` — `\input`s every entry in chronological order, above the `% ENTRIES-END` marker.
- `preamble.tex` — packages, the `\paper` header macro, section macros, math shorthands (`\R \E \N \KL \diff \argmin \argmax \Tr \Cov \Var`). Add new shorthands here, not in entries.
- `papers/YYYY-MM-DD_<slug>.tex` — one file per paper. Slug = arXiv id (e.g. `2510.21890`), or a short kebab-case title if there is none.

## Phase 1 — header (do this immediately when given links)
1. Get the title: for an arXiv link/id, query `https://export.arxiv.org/api/query?id_list=<id>` and take the entry's `<title>`
   (collapse whitespace). Otherwise read it from the website. If neither works, ask for it. Strip the version
   suffix (`v2`) from the id. Escape LaTeX specials in the title (`& % $ # _ { }`); put math in `$...$`.
2. Date of entry = today (YYYY-MM-DD).
3. If a file for this paper already exists, don't duplicate — say so and continue with that entry.
4. Create `papers/<date>_<slug>.tex` containing only:
   ```latex
   \paper{<Title>}{<date>}{<website URL or empty>}{<arXiv id or empty>}
   ```
   and add `\input{papers/<date>_<slug>}` on its own line directly above `% ENTRIES-END` in `main.tex`.
5. Reply in one line: title + file path. Then discuss the paper normally.

## Phase 2 — sections (when asked to write/update the notes after discussion)
Append to the entry file, in this order, **only the sections he actually gave content for** (omit empty ones,
never invent content):
```latex
\insights
\begin{itemize}
  \item ...
\end{itemize}

\questions
\begin{itemize}
  \item ...
\end{itemize}

\directions
\begin{itemize}
  \item ...
\end{itemize}
```
- Source the bullets from what Nikhil said in the discussion. Your own explanations count only where he agreed with
  or adopted them. If unsure which section a point belongs in, pick the closest and mention it in one line.
- **One bullet per insight/question/direction.** Related sub-points of one idea (e.g. a theorem's goal, proof and
  notation) go in the same bullet, in that order: goal first, then proof. 2–5 sentences max (plus at most one key
  display equation). No sub-bullets.
- **Concise and informal, but easy to read:**
  1. As concise as possible without becoming hard to read. Cut descriptive filler and side results; ideas must stay
     unambiguous.
  2. Sentences can be informal (short, abrupt, incomplete is fine).
  3. Abbreviations are recommended (GT, obs, thm, w/, vs.) but shouldn't be abused.
  4. Symbols are recommended, especially for inputs, models and outputs (e.g. obs $o_t$, policy $\pi_\theta$, action
     chunk $a_{t:t+H}$), but shouldn't be abused (no chains of parentheses, semicolons, `=` and arrows that make a
     bullet read like a code comment).
- **Only what he asked for:** drop points he says to remove.
- **Proofs are exempt from concision:** fully explicit, every step written out (no "it follows"), one step per
  `align*` line with its reason in a right-hand column after the step (`&& \text{(by def.\ of $f$)}`), not on the sign.
  Write "by def." for definitions and "asm.\ X" only for the paper's actual assumptions. End with
  $\blacksquare$.
- On repeat calls, merge into existing sections (add bullets; edit a bullet only if he revised that point) rather than duplicating them.

## Math
He can't type math in prompts, so translate his plain-text descriptions into proper LaTeX whenever a note refers to
something specific — e.g. "expected value of log p theta of x given z" → $\E_{q(z\mid x)}[\log p_\theta(x\mid z)]$,
"KL between q and p" → $\KL(q\,\|\,p)$. Use the paper's own notation where you know it. Inline `$...$` for short
expressions; `\[ ... \]` or `align*` for equations/derivations. Don't force math onto purely conceptual points.

## Build
If LaTeX is installed: from `paper_notes/`, `latexmk -pdf -interaction=nonstopmode -file-line-error -outdir=build main.tex`
(on macOS first `export PATH=/Library/TeX/texbin:$PATH`), then check the log for lines starting `!`. A
`File 'x.sty' not found` error means a missing package: with TinyTeX/TeX Live, find it with
`tlmgr search --global --file /x.sty` and add it with `tlmgr install <pkg>`. If it isn't
installed, skip the build and say so. After a successful build, send/show `build/main.pdf` to the user if your
environment can share files; math doesn't render reliably in chat. Don't commit unless asked.

# Project: The Principles of Diffusion Models

| Field | Value |
|---|---|
| Annotated PDF | `principles_gen_models/v1_annotated.pdf` (arXiv 2510.21890 **v1**) |
| Source dir | `principles_gen_models/arXiv-2510.21890v3/` (**v3** tex) |
| Main file | `main_v2.tex` → `build/main_v2.pdf` |
| Macro file | `math_commands.tex` (note macros already defined, lines ~580–587); `cancel` loaded in `main_v2.tex` |
| Page offset | v1 PDF index ≈ printed page + 9 |
| Annotation colors | blue handwritten notes, yellow highlights |

## Progress
- Done: Ch.2 (Variational: VAEs→DDPMs), Ch.3 (Score-Based: EBMs→NCSN), Ch.4 (Score SDE), Ch.5 (Flow-Based: NFs→FM, 2026-10-13; incl. two new Nikhil-supplied notes in §5.3.5 and §5.4.2), Appendix B, Appendix C, D.1/D.2.1, D.2.3, D.2.4, D.2.5.

## Project-specific notes
- Book macros: `\rvx \rvw \rvz \rmG \rmI_D \Tr \diff \E`; **no `\rvW`** (use `\mathbf{W}`).
- Deterministic-analog / divergence-theorem notes now live in Appendix E — skip them when they appear in the margins.
- Nikhil removed §B.2.1 (physical box argument) entirely; B.2.2 kept. Read removal requests at the subsection level carefully.
- Appendix B/C: notes ported as `nknote` "Proof"/"Lemma" blocks right after the equation they justify; margin labels like "A."/"B." become such blocks.
- Preferred proof style: e.g. Itô product rule via stacked `z=(x;y)`, Hessian `[[0,I],[I,0]]`, block quadratic covariation — parameterization-free, no diffusion matrix `G`.
- Girsanov conventions: reference measure = denominator; Brownian motion is the one under the reference measure.

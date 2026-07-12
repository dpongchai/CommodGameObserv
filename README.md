# Observation Manual for Collective Serious Games — Interactive Edition

An interactive, bilingual (English / Thai) web edition of the *Observation manual for collective
serious games* (Daré W., Hassenforder E., Dray A., 2020 — CIRAD / ComMod), rebuilt as a
single self-contained HTML page: sidebar navigation, an interactive objective selector for
Step 2 of the protocol, a click-through 5-phase debriefing guide, and fillable/printable
field forms for all 7 original appendices.

🔗 **Live demo:** `https://dpongchai.github.io/CommodGameObsv/`
*(replace with your GitHub Pages URL once deployed — see below)*

---

## What's inside

- **Framing** — what a serious game is, when to use the manual, ethics & legal notes, data
  types, equipment, roles, observer posture, timing
- **5-Step Protocol** — objectives → elements to observe (interactive filter by objective) →
  tools → data collection → mobilising the data
- **Debriefing** — the 5 phases (Emotions, Events, Explanations, Link to reality, Projection)
- **Appendices 1–7** — fillable, printable field forms (session sheet, attendance list,
  observation sheet, action tracking, indicator tracking, group-dynamics positions,
  ex-ante/ex-post questionnaire)
- **Glossary** — searchable
- **EN ⇄ TH** language toggle throughout

## How to use it

Just open `index.html` in any modern browser — no build step, no server, no dependencies.
It also works fully offline once downloaded.

## Deploying your own copy (GitHub Pages)

1. Fork or download this repository.
2. In **Settings → Pages**, set *Source* to **Deploy from a branch**, branch `main`, folder `/ (root)`.
3. Wait ~1 minute — your site will be live at `https://<username>.github.io/<repo-name>/`.

## Editing content

All text, translations, and interactive data (objectives, glossary, appendix forms, etc.)
live inside a single `<script>` block near the bottom of `index.html`, as plain JavaScript
data arrays (`OBJECTIVES`, `GLOSSARY`, `TOOLS`, `PHASES`, `QUESTION_BANK`). Each entry has
an `_en` and `_th` field — edit these directly and refresh the page to see changes, no build
tools required.

## Credits & license

Original content: **Daré W., Hassenforder E., Dray A. (2020).** *Observation manual for
collective serious games.* CIRAD, Montpellier, 68 p.
https://doi.org/10.19182/agritrop/00144 — published by CIRAD / the ComMod group
(https://www.commod.org).

This interactive edition is a derivative work distributed under the **same license as the
original**: **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International
(CC BY-NC-SA 4.0)**. See [`LICENSE`](./LICENSE) for details.

In short, you may:
- ✅ Share and adapt this material for **non-commercial** purposes
- ✅ Must credit the original authors (Daré, Hassenforder, Dray / CIRAD / ComMod)
- ✅ Must distribute any derivative under the same CC BY-NC-SA license
- ❌ May not use it for commercial purposes without permission from the original authors

# Repo -> launch film workflow

## 1. Read, in this order

1. `README.md`: the first paragraph (promise), the install line, the first example.
2. Docs index or `docs/`: feature list and screenshots.
3. `CHANGELOG.md` / release notes: what is new in this version (launch films sell the new thing).
4. `examples/` and tests: what actually works today.
5. Repository metadata you can verify: licence, language, latest release tag. Star counts and download numbers only if you read them live and date them.

## 2. Candidate table

| Feature | Evidence in repo | User benefit (<= 6 words) | Visible on screen how? |
|---|---|---|---|
| ... | README section / file path | ... | object, UI pane, terminal line |

Score each 0-2 on: visible, distinct, true today, new in this release. Pick the top three. Ties go to whatever can be shown without text.

## 3. Copy rules

- Name: as written in the repo (case matters).
- Promise: one line, <= 7 words, no superlatives you cannot prove ("fastest", "#1").
- Feature titles <= 4 words; bodies <= 6 words, benefit-first.
- CTA: the real install command or URL, copied from the README and tested.

## 4. Picking the hero object

| Product type | Hero object |
|---|---|
| CLI / dev tool | glass terminal pane showing the real install command and one real output line |
| Library / SDK | abstract object that embodies the core idea (a knot that untangles, a lens, a gear train) |
| App | device (laptop/phone) with a live CanvasTexture of the actual UI (use real screenshots you are allowed to show) |
| Hardware | the product model |

## 5. Beat sheet mapping

Reveal = the promise. Form = the hero object turning. Features 1-3 = one anchor each. Lockup = name + promise + CTA.

## 6. Proof checklist before render

- [ ] Install command copied and run once.
- [ ] Every number has a dated source.
- [ ] Screenshots are of the real product, current version.
- [ ] Licence of any fonts, icons and models recorded in `review/credits.md`.

# Brought in: reino-de-pixel

- From: `/root/.claude/uploads/6d40a30a-6f22-56b0-8ef9-bd566f89c2a0/5c498206-index.html` (file, named 5c498206-index.html), 2026-12-15
- Baseline: the tag `baseline/reino-de-pixel`, holding only the game's files as they came in
- The original was not changed. Its history, if it had one, stays with it.

| File | Bytes | SHA-256 |
|---|---|---|
| `index.html` | 440941 | `79e66f30070c7351ac6c9cf18d316b39b8b179a28c2589eaef8e5db0bc6e5a05` |

## Read from the game
- Read by section (index.html): sprites 145–212 (line 187, ~207 KB of HI sprite data, not read cell by cell), dados 213–240, controle 488–500, dia/noite 514–540, animações 679–700, progressão 1257–1265; section headings everywhere.
- Evidence: controls `index.html:498`; heroes `H` and buildings `B` `index.html:214–235`; day `novoDia` `index.html:515`; night `comecaNoite` `index.html:536`; animation `ANIM_ARMA`/`PERS` `index.html:681–689`; sprite upscale `enh` `index.html:190`. Screenshots: first.png (title), start.png/play-10s/play-30s (day 1 with the advisor dialog).
- Not read: the code is written in long lines (game-read reports `minified`), so it was read by section; night and combat were not reached by the screenshots; how it feels is the person's.
- Network: fonts.googleapis.com (Press Start 2P) — the page asks for it; not copied.
- Tuning values found: night size `8+S.noite*3` (`index.html:536`), hero stats `H` and building stats `B` (`index.html:214–235`).

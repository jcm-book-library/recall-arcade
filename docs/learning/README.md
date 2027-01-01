# Learning notes

Pictures and source for the owner's guide "How our pixel games work" (kept in the owner's Google Doc,
"Recall Arcade: Game Details"). It moves to BB's Arcade with the games (see `docs/CONSOLIDATION-PLAN.md`).

- `img/d*.png`: the diagrams, made by `diagrams.py` (matplotlib). It saves into the folder you run it from, so
  run it from `img/`. d11 to d13 (the owed-time jar, the mirrored bat, the noise floor) came with the playground.
- `img/shot-*.png`: screenshots of the games.
- `build.py`: builds the same guide as a Word file (python-docx), reading pictures from `img/` and saving
  `How our pixel games work.docx` next to itself. Don't commit the Word file.
- `playground/index.html`: a stand-alone page with small working copies of three game mechanics and their real
  settings on sliders (the Pong bounce, the Flyover drag, the maze paint-pour). Open it straight in a browser.

Known gap: `diagrams.py` stops at diagram 3 (the hero), because the hero's pixel art in
`src/arcade/hero-art.ts` has changed shape since it was written. The saved pictures are fine; only re-drawing
them needs that section updated. `*.png` is in `.gitignore`, so add new pictures with `git add -f`.

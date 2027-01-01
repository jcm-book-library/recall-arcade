# Consolidation plan (agreed 1 Jan 2027)

**New sessions: read this first.** It replaces the build order in the older design notes. New features are paused
until the split below is done. The deep dive that led here found the site healthy (it builds, every check passes,
every quiz and arcade page opens at phone and computer size, the live site matches `main`). The problems are
copies and drift, not rot. So this is consolidation, not a rebuild.

## The decisions
- **Names are final:** Trivia Hall and BB's Arcade (confirmed 1 Jan 2027).
- **Two projects, not one.** The quizzes and the games do different jobs and crowded each other.
  - **Trivia Hall** (the quizzes) stays in this repo (`recall-arcade`) at the same address, so saved scores, level
    ticks and old links carry on untouched. Only the name on the site changes. Its purpose is repeated quizzes
    that help you learn things by heart over time (countries, the periodic table, the night sky, anatomy, cities,
    sports and entertainment records).
  - **BB's Arcade** (the games) moves to a new repo, created by the owner. It holds Bluebottle, the island, the
    arcade games, the Hero Workshop and the learning guide ("How our pixel games work"; keep it and build on it).
    Its purpose is a story of Bluebottle exploring gaming through time: games for long flights and five-minute waits,
    built on genres the owner has enjoyed, always as our own games (own names, art, levels and music).
- **BB's Arcade answers (from the owner's doc, 1 Jan 2027):** the repo is `bbs-arcade`; the story gets a different
  map instead of the island as the hub; Flyover stays but is reworked (its era is probably late-2010s phone games,
  and it no longer needs to serve the quizzes); BB's companion is worked out with the story.
- **Who it's for:** the owner only. **Split of effort:** about 20% story and arcade, 80% learning.
- **No "one rule for everything".** Easy / Medium / Hard, "learn it first" and similar features go where a quiz
  needs them, judged quiz by quiz. The old "six quizzes per subject" rule is dropped.
- **Park, don't delete.** A parked quiz leaves the home page; its link and saved scores keep working.
- **No code shared between the two projects.** Each gets its own copy of the few small common parts.
- **Google Sheets stay the master copy** for Sport, Entertainment, Born When, Leaders and Big Moments, until
  Supabase replaces them later.
  Supabase is not used by either project today (see "Later").

## Must not break
- **Saved scores:** never change deck, round (variant) or item ids. Scores live in the browser under
  `jcm-book-library.github.io`, which both projects share, so BB's Arcade can still read arcade progress.
- **Offline play:** each site has its own offline copy. The service worker deletes old copies by name prefix,
  so BB's Arcade must use a different cache prefix from `recall-arcade-`, or the two sites delete each other's copy.
- **Old links:** retired quizzes keep their links. The arcade addresses on this site (`#pong`, `#labyrinth`,
  `#flyover`, `#brawl`, `#hero`, `#island`) forward to BB's Arcade.
- **Image and map credits** stay with whatever uses the images.

## The quiz list
- **Keep (the core):** Countries, Capitals, Flags, City Shapes, Seas Lakes & Rivers, Mountains; Periodic Table,
  Earth & Sky (the night sky), Human Body; Airport Codes, Airline Codes, NATO Alphabet, Landmarks & Wonders,
  Tail Fins; Leaders & Changemakers; all six Sport lists; Oscars, Box Office, Aussie Awards; the Music
  note-reading quizzes (Keyboard, Treble, Bass, Rhythm, Keys & Symbols) and Ear Training.
- **Keep, but needs a deep dive first:**
  - **History** (Big Moments, Who Lived When?, Eras & Dynasties, Born When?). The owner wants to keep it but it
    doesn't work for casual memorising yet. Find a more casual way in.
  - **Mythology** (the hub, Who's Who, Symbols, Greek & Roman Pairs, Afterlife, Nine Realms). The owner is
    interested in the subject and feels it wasn't built well. Rethink it.
- **Drop, moving the good parts:** Infinity & Beyond. Its structure is liked, but it doesn't fit the quizzes' purpose.
  Useful parts move into the night sky quiz. Park it (link and scores kept).
- **Park:** Classifying Life, Baby Animals & Group Names, Pet Breeds, Dinosaurs, Inner Space, The Scale of
  Things, Currencies, Famous For, Three Clues, Who Played Who, When Did It Come Out?, Animals.
- **Already hidden, kept for links and scores:** Empires, Units & Forces, Cells & Life, Neighbours.

## The quiz-by-quiz review (after the split)
Each kept quiz gets a short talk with the owner before any change, covering:
1. Why do you want to learn this subject?
2. What have you done in the past to learn it, and what worked?
3. What would you like to be able to do from memory at the end?
4. What structure would help (a learn-first card, small chunks, practising misses, a timer or none)?
5. What annoys you about the current version?
The answers are written into that quiz's notes, then the change is built.

## The steps (the site works after each one)
1. **Rescue.** Merge the Bluebottle art (`docs/art/bluebottle/`) and this plan. Bring in the learning guide's
   playground from `claude/pensive-brahmagupta-fh4scv`. Fold the two draft handovers (PRs #52 and #53) into the
   new handover in step 6, then close them. Tag the repo `before-split`.
   *Owner:* merge the pull request(s).
   *Done in the step 1 pull request:* the playground and its three new diagrams, the `before-split` tag, and the
   owner's answers (Ear Training kept, Animals parked, the name final, Supabase later for both uses). PRs #52
   and #53 stay open until step 6.
2. **Safety.**
   - Keep best scores and level ticks forever. Today only the last 200 rounds are kept, so older bests silently
     drop off (`engine/storage.ts`).
   - Add "Download my progress" and "Restore" buttons.
   - Fix Box Office accepting the wrong Toy Story (use `namesMatch` from `engine/names.ts` in place of `matchesAny`
     in `ui/ent-common.ts`).
   - Fix the year stuck at 2025 (`decks/periods.ts`, `ui/eras.ts`).
   *Owner:* press the backup button once and keep the file.
3. **BB's Arcade.** The owner creates the repo. Copy in the arcade, the island, the Hero Workshop, Bluebottle and
   the learning guide. It gets its own GitHub Pages site, its own offline cache prefix, and its check scripts run
   in its deploy workflow. *Owner:* create the repo from the form, then play each game there once.
4. **Trivia Hall without the arcade.** The front page becomes the quiz list, the arcade addresses forward to BB's
   Arcade, the unlock and track system (`engine/progress.ts`) is removed, and the name changes to Trivia Hall.
   *Owner:* check a few old links.
5. **Regroup the quizzes** as listed above: park the chosen ones and regroup the home page around lists to learn.
6. **Docs.** Each project gets one short handover, one roadmap and one "later" list. The older design notes move
   to `docs/archive/` (kept, not deleted). Update `README.md` and `project.json`.
7. **Quiz-by-quiz review and consolidation**, in the owner's order, starting with History and Mythology. Merge
   the copies of a game type only when a quiz using it is being improved anyway:
   - "Put in order": 5 copies (`ui/scale.ts`, `eras.ts`, `myth-specials.ts`, `sport.ts`, `ent-common.ts`)
   - timelines: 4 copies (`timeline.ts`, `bornwhen.ts`, `eras.ts`, `scale.ts`)
   - multiple choice: 4 copies
   - results panels: about 12 copies
   - answer checkers: 3, plus a copy

   Extend "practise your misses" (only `ui/play.ts` has it) to the quizzes the owner replays.
8. **BB's story first.** Write a one-page story of Bluebottle's journey through gaming, then choose the next game.
   Existing games are moved onto the shared kit as they're worked on: controls, pause, the in-screen scoreboard,
   message boxes and saving are currently rebuilt in each game.

**Checking every step:** build, run every check, open every quiz and game at phone and computer size, test offline
with the network off, and confirm saved scores survive using a copy of real progress.

## Later (not scheduled)
- BB's Arcade: a crowd runner with quiz gates (see `docs/action-game-ideas.md`, level 6), a match-3, a PG
  first-person game (for example a maze with paint or snowball tag), The Brawl levels 2 and 3, BB's companion,
  the damaged beach sign.
- Trivia Hall: "Save photos for offline", "learn it first" cards where a quiz needs them, more items for thin
  quizzes (Treble and Bass Clef, Landmarks, NATO).
- **Supabase** (the owner has it active; decided 1 Jan 2027: later, not now): use it for **both** syncing progress
  between devices and holding quiz content in place of the Google Sheets. Any use must keep offline play working:
  the site keeps a local copy and syncs when online. It must never put a secret key in the site.
- Delete the 23 remote branches already fully merged into `main`.

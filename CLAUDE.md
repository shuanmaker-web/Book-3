# Book3 — session handoff note

Mobile-first PWA for one student of the teacher ("shuanmaker"): vocabulary from the student's own textbooks.
Learning forms: **選擇題 + 拼字** (no flashcards) and **克漏字** (短文多格 4 選 1 + 單句). Spin-off of Vocaboo
(`shuanmaker-web/vocab-app`, separate repo, **do not touch it**). Read `README.md` for data formats and build scripts.
Reply to the teacher in Traditional Chinese; keep customary English terms (push, repo, commit, VERSION, PWA, FSRS …) in English.

## Status
- Published: repo `shuanmaker-web/Book-3` (public), GitHub Pages → https://shuanmaker-web.github.io/Book-3/ (first push 2026-10-24). `sw.js` VERSION is now v15 — bump again for every change students load.
- The teacher will check the yellow-word glosses (the ones written by Claude) **after the first push** — keep them listed for review.
- Name Book3; app icons = Vocaboo's (as requested). **Brand:** the Book3 logo (`icons/logo.png`: lavender "Book" + lime "3" + stars,
  transparent PNG) replaces every "Book3" text in the UI (home hero, settings footer, loading placeholder). Opening the app shows a
  **landing page with only the logo, which is a full-screen button** (tap anywhere → home; shown on every load, tabs hidden there). Landing background = saturated lavender `#BB93D8` (always, even if the last-used bank was 核單); the loading placeholder in `index.html` uses the same colour + same logo size/position, so there is no colour/size flash before the landing appears.
- **Theme colour is per word bank** (`@color #RRGGBB` right after `@bank` in `words.txt` → `meta.banks[].color` → `applyTheme()` sets CSS `--page`,
  `theme-color` meta follows): **龍騰 = lavender `#BB93D8`, 核單 = strong green `#B9E732`** (the logo's green). Default if a bank has no @color:
  lavender (`PAGE_PINK` in `app.js`). There is **no colour picker** (old saved `theme` values are ignored). Text on the theme colour is dark ink
  (`--page-ink` `#1a1a1a`), never white; the theme colour is not used for text on light cards (low contrast). **Wrong answers are always red**
  (`--bad`), never the theme colour (it would clash with the green bank).
- Bottom tab bar: the bar stays **black**; icons, labels and the active-tab bubble use `var(--page)` (so purple in 龍騰, green in 核單).
- The logo (lavender "Book" + green "3", from the teacher's artwork, slightly toned down) also appears at the **same top-left position on the
  cloze / progress / settings pages** (`heroLogo()` → `.hero`), page title below it; the home page keeps it with the exam calendar.
- **App/desktop icons** (`icons/v2/*`) = the logo on `#F3ECF8`; if the logo changes, regenerate them and bump `?v=` in `index.html` + `manifest.webmanifest`.
- **Progress page** has the same 龍騰 / 核單 switch as the home and cloze pages (`bankSwitch()`); the word card, cloze card and **star calendar** show only the selected bank, and home's 「今天答對」 counts only the selected bank. Per-bank correct answers per day (`S.byDay`, `correctOn()`) are **rebuilt from the review log at boot** (word answers → `wordById[wid].bank`, cloze logs `q:<id>` → `qById[id].bank`) and bumped live — nothing new is stored; `S.daily[day].correct` (both banks together) is still written as before. The chosen bank is the same one used on the other tabs.

## NEVER push before the teacher says CONFIRM ⚠️
"remember don't push before i CONFIRM." Make the change → verify it locally → show the result → **wait for an explicit OK** →
only then `git push`. Committing locally is fine; pushing, creating a remote branch or publishing in any other way is not.
This holds even after the site goes live (then students are on it too — treat `main` as production).

## Textbook order = unit order ⚠️
The textbook (龍騰) goes: **Lesson 1, 2, 3, Review 1, Lesson 4, 5, 6, Review 2, …** and the units must be in that order everywhere
(range picker, progress, cloze list). A unit number only sets the order:
- Lesson N → `@unit N` (shown as "Lesson N").
- Review units are slotted between lessons with a decimal and a display name: `@unit 3.5 Review 1`, `@unit 6.5 Review 2`
  (shown as Review 1 / Review 2, short tag R1 / R2 in narrow columns). Later reviews follow the same pattern (Review 3 comes after the
  lesson it follows, e.g. `@unit 8.5 Review 3` if it follows Lesson 8 — confirm against the book).
- Lessons not yet added (1–3, 7, 8 …) use their real number, so adding them later never renumbers existing units.
- The display name is defined in `words.txt`; `cloze.txt` repeats only the number. Never renumber an existing unit.

## Vocabulary rule (龍騰)
- Each lesson's vocabulary = **words in bold + words marked yellow** inside the lesson's **blue-dotted-line context passages**.
  (Title highlights are not inside the passages — only included when they clearly are vocabulary; tell the teacher.)
- Chinese for bold words is copied from the page; yellow-only words have no printed gloss → pos/中文 written by Claude and must be
  flagged for the teacher's review. Example sentence = the passage sentence the word appears in.
- A word that repeats in a later lesson is **collected again in each lesson** (teacher's decision): its own entry, its own example
  sentence from that lesson and its own sense/中文. Each entry is a separate card; the builder gives later ones ids with `-pos` / `-uN`
  and the MCQ distractor filter never offers the same spelling as a wrong option. Put newly added lessons AFTER the existing ones in
  `words.txt` (the build sorts by unit number) so existing ids stay stable.
- Title highlights (yellow words in a lesson title, e.g. blind / mystery / disappear) are **kept** as vocabulary (teacher's decision).
- Photos are the only source; transcribe from the page, never from memory. Phrases and proper nouns are included when bold/yellow.

## Cloze rule
- Each word bank has its own cloze set (`@bank` in `tools/material/cloze.txt`). 龍騰 questions are made **from the lesson passages**:
  short-passage cloze = the passage verbatim with vocabulary words blanked (answer = the original word), plus single-sentence questions.
- Distractors: same part of speech/form, clearly wrong in context, **never a second valid answer** (avoid synonyms/near-synonyms);
  the answer's word family must not appear elsewhere in the same passage (it gives it away); answer letters spread evenly.
- Question ids come from unit + order of appearance → only ever **add new questions at the END of a unit**.
- 龍騰 also has a **例句單句 set**: one single-sentence question per vocabulary word, made from the word's example sentence in `words.txt` (blank = the word as written in the sentence;
  explanation `lemma:中文` when inflected). Added at the END of each 龍騰 `@unit` block (marked by a `# ---` comment). Skipped on purpose: proper nouns, title lines, and words whose family word
  stays in the sentence (e.g. living/non-living, poison/poisoned, mountaineer/mountains). Distractors were hand-checked against "second valid answer".
- **Random rounds** (all banks and kinds; 短文 blanks stay together in order) (unit page → 開始/繼續): each (bank, unit, kind) gets a fixed shuffled order saved in `settings.czRounds` (`{order, done}`); reopening the app resumes the same order
  until every question of the round is answered, then the next start reshuffles. Passages stay together (blanks in order); passages and sentences are shuffled as blocks.
  「重新洗牌、從頭開始」 starts a new round at once; wrong-answer retests are separate (not rounds).
- 核單 cloze = **single sentences only (no 短文)**: 158 questions from the Unit 17–20 example sentences (answer = the word as written in the sentence,
  e.g. knitted/ashes; explanation = sentence translation + word meaning). Skipped on purpose: `saving/savings` and `tribe` (family word in the sentence
  would give the answer away). New 核單 questions go at the END of each `@unit` block. The 短文/單句 filter chips appear only when a bank has both kinds.

## Progress rules (teacher's decision, 2026-11-04)
- **Star calendar** (changed 2026-11-04): under 5 correct that day = no star; ≥ 5 = light star; top (dark) star = 龍騰: 選擇題, 拼字, 短文克漏字 and 單句克漏字 each ≥ 10 correct that day (lowered from 20 on 2026-11-22); 核單: 選擇題 and 拼字 each ≥ 20 correct that day (克漏字 not required; changed 2026-11-22, was > 20 in total). Rules live in `STAR_RULE` in `app.js`. Per-category counts live in `S.byDay` (`bank|cat` keys, rebuilt from the log).
- **核單 指定單元**: Settings → pick units; `settings.hd = {units, round, startTs}`. A word is done in the current round when it has a correct 選擇題, 拼字 and (if it has one) 克漏字 answer with log ts ≥ startTs (`hdNote`, rebuilt at boot; cloze question ↔ word via the example sentence, `buildHdMap`).
  When every word in the units is done, `round++` and `startTs = now`. Changing the units restarts at round 1. Shown on the progress page (核單) as 「指定單元 · 第 N 回」. Only additive settings keys — no IndexedDB change.

## Workflow (the whole thing)
1. Edit `tools/material/words.txt` / `cloze.txt` (or app files). Build **words first, then cloze**:
   `python3 tools/build_words.py && python3 tools/build_cloze.py` (both validate and stop with line numbers).
2. Verify locally: `python3 -m http.server 8801` in the repo + headless Chromium (Playwright is installed), 390x844 viewport;
   actually drive the feature and look at screenshots. (Don't `pkill -f` a pattern that appears in your own command line.)
3. If anything students load changed (files in `sw.js` `CORE`: app/html/css/data/icons), **bump `VERSION` in `sw.js`** before publishing
   so returning students get the new version. Doc/tooling-only changes need no bump.
4. Commit locally with the attribution trailers the session asks for. **Push only after the teacher's CONFIRM.**

## Don't break students' saved data ⚠️
Progress (FSRS cards, answers, backups) lives in each student's own phone IndexedDB (`book3-v1`) — not recoverable if corrupted.
- Before any change, tell the teacher in one line whether it can affect existing features or saved progress.
- Data shape, storage keys, IndexedDB schema/version, backup format (`book3` tag) and `sw.js` must stay backward-compatible; migrations
  additive and non-destructive, flagged first.
- Word ids = `b{bank#}-{slug(word)}` (stable under reordering); new banks go at the END of `words.txt`; never reorder/delete `@bank` blocks.
- GitHub Pages shares one browser origin per account: keep the DB name `book3-v1` and cache prefix `book3-` unique (the service worker
  only deletes caches starting with `book3-`; Vocaboo's `v89` cache must survive).

## Conventions
- Keep all asset paths **relative** (site is served from a `/<repo>/` sub-path); `manifest.webmanifest` uses `start_url`/`scope` `./`.
- Vanilla static site, no build step; service worker is network-first with a 6s timeout and offline cache fallback; add new runtime
  assets to `CORE` in `sw.js`.
- Daily new-word quota is per bank and mode (`bank:mode`); learned = answered in both mcq and spell; mastered = learned + spell correct
  + stability ≥ 21 days. New-word order = textbook file order.

## 核單 (word bank 2)
- Real data now: **Level 3 Unit 17–20, 160 words**, transcribed by script from the teacher's Vocabulary List PDFs (word | pos | 中文 | example).
  Units are `@unit 17 Unit 17` … (display "Unit 17", tag "U17"). pos and 中文 are copied as printed (several pos / senses joined with `&`);
  the PDFs have no example translations → `exzh` (例句中文) was written by Claude: teacher to review after the first push. `afterward(s)` / `saving(s)` are stored as `afterward/afterwards`,
  `saving/savings` (spelling accepts either). Unit 19's unnumbered `collar` (right after `sleeve` in the PDF) is included.
- `leisure` 中文 corrected to 「閒暇,空閒時間」 (PDF printed 空間時間; teacher approved). Source quirks kept as-is: the `export` example was changed (teacher's OK) from 「…export to Saudi Arabia」 to 「Oil is the major export of Saudi Arabia.」 because the original direction made no sense; the headers say
  1701–1733 / 1801–1826 / 1901–1935 / 2001–2035 but the lists have 45 / 43 / 38+1 / 33 entries.
- **Unit 21–24 (added 2026-11-22, 140 words)** were transcribed from the teacher's **textbook photos** (not PDFs): numbered headwords only
  (unnumbered sub-entries like baggage / quart / jewelry are NOT included — teacher's decision); pos, 中文, example and 例句中文 copied from the book;
  when a word has several examples Claude picked one. `bravery`'s example was partly hidden by a folded page — "led him to" was filled in from the
  Chinese, teacher to check. 132 cloze questions (skipped: countable, hairdresser, shovel — answer/family word already in the sentence).
- New 核單 units go **after** Unit 24 in `words.txt` (sorted by unit number on build). Existing ids stay stable.

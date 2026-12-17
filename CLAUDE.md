# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Korean language flashcard apps for vocabulary study. Each page is a self-contained HTML file (HTML + CSS + inline JS) with no build system, dependencies, or tooling.

- `index.html` — vocabulary from Conversations 1–3 onward (categories: Noun, Verb, Adjective, Particle, etc.). Two categories hold phrases rather than words: **Is / Was / Have** (이에요 / 이었어요 / 아니에요 / 있어요 / 없었어요 patterns) and **Sentences** (full sentences built only from vocabulary already in the decks — keep it that way when adding more). A `direction` pill (`en-ko` / `ko-en`) swaps which side is the prompt for every card; in `ko-en` a 🔊 also appears on the front
- `numbers.html` — Sino-Korean vs Native-Korean number system drill (categories: Age, Hour, Minute, People, …; cards additionally carry a `system` field of `"Sino"` or `"Native"`)
- `verbs.html` — verb recall + conjugation drill (TTMIK Level 1 Lessons 17–18, Level 2 Lessons 1–5). Cards are verbs with a `conjugations` map keyed by tense (`present`, `past`, `future`, `want`), each value `{korean, romanization}` or `null`. Three modes selected by a toggle: **Recall** (prompt → base + full conjugation table), **Conjugate** (base + tense chip → type the conjugated form) and **Full drill** (one card walks the `CHAIN` — dictionary form, then future, past, present — each typed and graded in turn, with a step list on the front and a marked-up table on the back). A second pill, `direction` (`en-ko` / `ko-en`), swaps the prompt language in Recall and Full drill; in Full drill it also turns the first step into "type the English meaning", graded by `isCorrectEnglish()` (any comma-separated gloss, optional "to"/"be", bracketed notes ignored). The pill is hidden in Conjugate mode, which always asks for Korean. The tense filter (`tense-filters`) is only visible in Conjugate mode via `body.mode-conjugate` and controls which form is drilled

- `particles.html` — particle-choice drill. Cards are sentences built from the vocabulary/verb decks with one or more blanks; the learner picks from a fixed 8-button set (에, 에서, 을, 를, 이, 가, 은, 는). Two authoring shapes normalize to one internal model at load (`cards`): the compact `{before, after, answer, explanation}` for single-blank cards, and `{parts, answers, explanations}` (parts has one more entry than answers) for compound sentences. Blanks fill left to right and the card is graded as a unit only once every blank has a pick. Each particle button carries its hover explanation in `data-tip` (rendered by `.particle-btn::after`); the same text feeds the tap-friendly "Particle guide" panel. A card may override the offered buttons with a `choices` array — the 누구/누가 (L1 Lesson 23), 그리고/그래서 (L2 Lesson 3), 랑/이랑 (L2 Lesson 4) and 이다/있다 (Class 37) cards show only their pair — otherwise `DEFAULT_CHOICES` (the eight case particles) is used, and the row is rebuilt only when the set actually changes

The pages share the same UI shell and JS shape but have **independent, copy-pasted code** — with one exception: `speak.js` is loaded by all four and holds the audio playback shim. Changes to any other behavior need to be made in all files.

## Audio

- `speak.js` — `speak(text)` plays `audio/<hash>.mp3`, falling back to the Web Speech API with a `ko-KR` voice if the clip is missing. `speakerButton(getText, extraClass)` builds the 🔊 button and already calls `stopPropagation` so a tap doesn't flip the card. `speechTextOf(card)` resolves what a card says
- `tools/build-audio.mjs` — run `node tools/build-audio.mjs` after adding cards. It slices each page's card array out of the HTML, evaluates it, and generates a clip per unique string with macOS `say -v Yuna` + `ffmpeg`. Existing files are skipped; a hash collision aborts the build
- **The FNV-1a hash in `speak.js` and `tools/build-audio.mjs` must stay identical** — it is the only link between a card's text and its file, which is why there is no manifest
- Cards may carry an optional `speech` field: a string overrides what is spoken (used in `index.html` for grammar labels like `은/는` → `"은, 는"`, which TTS would otherwise read literally), and `null` suppresses audio for that card entirely. Absent, the `korean` field is spoken
- What each deck speaks: `index.html`/`numbers.html` the card's hangul; `verbs.html` the base form plus a button per conjugation row (Conjugate mode speaks the drilled form; Full drill withholds the base form until it is on screen); `particles.html` the sentence with its blanks filled in

## Development

Open the file directly in a browser — no server required:
```
open index.html
open numbers.html
```

The deck switcher (`nav.deck-switch`) is duplicated in every page — adding a page means adding a link to all of them.

## Architecture

- **Single file per page**: styles in `<style>`, markup in `<body>`, logic in `<script>`
- **Card data**: hardcoded `allCards` array. Common fields: `english`, `korean`, `romanization`, `pronunciation` (nullable), `category`. `numbers.html` adds `system`
- **Categories**: derived dynamically from the data via `Set`; filter buttons are generated at runtime, with an injected "All" option
- **Card flip**: CSS 3D transform (`rotateY(180deg)`) toggled by adding/removing `.flipped` on `#card`; `backface-visibility: hidden` hides the unseen face
- **Romanization reveal**: hidden by default on the back face; `mouseenter`/`mouseleave` on the hangul shows it on desktop, `touchstart` toggles it on mobile (with `stopPropagation` so the tap doesn't also flip the card)
- **Navigation**: `idx` into the `deck` array; `prev`/`next` wrap with modular arithmetic
- **Shuffle**: in-place Fisher-Yates on `deck`, then resets `idx` to 0
- **Filtering**: rebuilds `deck` from `allCards` filtered by `activeCategory` and resets `idx`
- **Keyboard**: ←/→ navigate, Space flips (all `preventDefault`'d)

## Conventions

- When adding vocabulary, keep entries grouped by lesson with a `// ===== ... =====` section comment, and sub-grouped by part of speech with a `// Nouns` style comment — this is how both files are organized
- `pronunciation` is used for two different things in `index.html`: actual pronunciation hints in brackets (e.g. `"[학쌩]"`) for sound-change words, and conjugation/usage examples (e.g. `"안녕하세요."`, `"이에요/예요"`) for verbs/copula. Keep nullable when neither applies
- In `particles.html`, wrong-answer feedback is generated by `whyNot()`, not authored per card: same role with the wrong form is explained from the 받침 of `nounBefore()`, a wrong role from the `MISMATCH` matrix, and the 누구/누가, 그리고/그래서 and 이다/있다 either-ors from `WHO_PAIR` / `CONJ_PAIR` / `IS_PAIR` (the last keyed by role, since each 이다/있다 card offers the copula form that fits its noun — 이에요/예요/이었어요/였어요 — beside 있어요/있었어요 in the same tense). 랑/이랑 share a role with `form`s, so the batchim branch covers them; 하고 is deliberately never offered beside them, since it is always correct too. Adding a new option means giving it a `role` and covering that role in those tables
- In `particles.html`, keep each sentence unambiguous — the drill only works if exactly one particle is natural. Write the `explanation` to say *why* that particle wins (verb type, 있다/없다, batchim), not just what it means. Compound cards get one explanation per blank
- In `verbs.html`, conjugation answer checking normalizes both sides (lowercase, strip whitespace/hyphens/punctuation) then compares against the normalized hangul OR romanization — either accepted. Add new tenses by extending the `TENSES` array and adding a matching key to every verb's `conjugations` (or `null` if the form doesn't apply); `future` is never `null`, because the Full drill assumes every verb has the whole `CHAIN`

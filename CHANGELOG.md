# Changelog

## [1.6.1] - 2026-12-09

### Changed
- Picks up game-common 1.26.0: countdowns and timers measure fractions of a
  second (a round ends on time), and in the board zoom several short drags
  add up.

## [1.6.0] - 2026-12-09

### Added
- Twice as many English words: 80 per category and level instead of 40,
  5,760 in all (was 2,880), written by hand like the French list doubled
  in 1.5.0. The no-repeat history (6,000 words) already covers them.

### Changed
- Picks up game-common 1.25.0: board zoom with clue bands on every side,
  board refreshes through the screen.
- Brand names are replaced by the generic thing, so word counts are
  unchanged. English: Frisbee, Thermos, Vespa, Jet ski, Meccano set and
  Nerf dart become Shuttlecock, Vacuum flask, Motor scooter, Water
  scooter, Metal construction set and Foam dart. French: Frisbee, Thermos,
  Walkman, Polaroid, Vespa, Jeep, Jet ski, Mobylette, Solex, Zodiac, Jeep
  lunaire, Jacuzzi extérieur and Meccano become Volant de badminton,
  Bouteille isotherme, Lecteur de cassettes, Appareil photo instantané,
  Vélo cargo, Tout-terrain, Scooter des mers, Cyclomoteur, Vélomoteur,
  Canot pneumatique, Buggy lunaire, Spa extérieur and Jeu de construction
  en métal.

## [1.5.9] - 2026-12-09

### Changed
- Picks up game-common 1.24.0: a shared Display setting in the menu (larger
  text, thicker grid lines, landscape controls on the left; one choice for
  every game), and the Records screen and Daily Challenge solves where the
  game reports them.

## [1.5.8] - 2026-12-09

### Fixed
- The countdown refreshes only its own box each second instead of the whole
  screen: less ghosting and less work on the reader.
- The countdown reads the clock instead of counting ticks: a slow repaint no
  longer makes the turn longer, and the time the reader sleeps no longer
  counts.

### Changed
- Picks up game-common 1.23.0: timers and play time stop while the reader
  sleeps, and a saved game that can no longer be read offers to start a new
  one instead of keeping the game from opening.


## [1.5.7] - 2026-12-09

### Changed
- Picks up game-common 1.22.1: the category table knows the games released
  on 2026-11-30. No change to this game.

## [1.5.6] - 2026-11-30

### Changed
- Picks up game-common 1.22.0: grid topology and hexagon drawing for the new
  board variants, and the Daily Challenge's board of the day. No change to
  this game.

## [1.5.5] - 2026-11-24

### Changed
- Picks up game-common 1.20.0: a deferred action (timer tick, computer's
  move, card flip) no longer runs once the game is closed or a new game has
  started, and the game is saved a few seconds after a move instead of after
  every one, and at once on close, suspend or power-off.

## [1.5.4] - 2026-11-24

### Changed
- Picks up game-common 1.19.0: with the Dashboard installed, the title bar's
  close icon becomes a house that goes back to it.

## [1.5.3] - 2026-11-24

### Changed
- Picks up game-common 1.18.0: a status line cut off with "…" opens in full
  when tapped, so a long hint can be read.

## [1.5.2] - 2026-11-18

### Changed
- Picks up game-common 1.17.0 (a board redraw fix used by chess, binairo and
  tatami; no change in this game).

## [1.5.1] - 2026-11-12

### Changed
- Picks up game-common 1.16.0: games for two readers (new Two readers
  category) and the shared Start / Join dialog.

## [1.5.0] - 2026-11-10

### Added
- Twice as many French words: 80 per category and level instead of 40,
  5,795 in all (was 2,880). The game remembers the last 6,000 words it
  dealt (was 3,000), so it goes through all of them before repeating.

All notable changes to this project will be documented in this file.

## [1.4.3] - 2026-11-09

### Fixed
- The game now starts in KOReader's language (English when KOReader is in
  English) instead of always French; a language picked in the game holds
  until KOReader's language changes.

## [1.4.2] - 2026-11-04

### Fixed
- A game no longer crashes when an outdated plugin is installed alongside:
  shared modules left behind by an older plugin are replaced by this
  plugin's own copy instead of being used as they are.

## [1.4.1] - 2026-11-04

### Changed
- Uses less memory: the game loads when you open it, not when KOReader
  starts, so it no longer takes memory or startup time while unplayed.
- Uses less memory: the word lists load when the game opens, only for the
  language played, and are freed when it closes.

## [1.4.0] - 2026-11-03

### Changed
- A word no longer comes back during a game: words already drawn are
  remembered (per language, across games too) and only come back once every
  word of the chosen category and difficulty has been drawn.

## [1.3.0] - 2026-11-02

### Changed
- Renamed from "Pictionary Party" to "Draw & Guess" (FR « Dessine et devine »): it is listed under Tools → Games → Party & quiz, so "Party" said nothing, and the new name is not a trademark. The plugin id and settings are unchanged.

## [1.2.1] - 2026-11-02

### Changed
- Listed under **Tools → Games**, grouped by category, instead of its own
  entry in the Tools menu (game-common 1.9.1).

## [1.2.0] - 2026-10-30

### Changed
- The interface text now follows KOReader's language; the Language setting
  only picks the words to draw. Default team names ("Team 1") follow
  KOReader's language too.
- The "Settings" submenu is replaced by direct entries in the title-bar
  menu, each showing its current value: New game, "Difficulty: …",
  "Language: …", "Teams: …", "Timer: …", "Category: …", Rules.
- New game resets the scores and gives the first team the turn; it replaces
  the old "Reset scores" entry.
- Redesigned play screen, in line with the other games: a full-width action
  bar, and the team name, word and timer sized to the room available. The
  status line shows the scores ("Team 1: 3 · Team 2: 1") and wraps in
  landscape instead of being cut off.
- New README screenshot.

### Fixed
- Text was sized in pixels and then scaled again by the screen DPI, so on a
  high-DPI reader the team name, word and timer came out about twice too big
  and ran off the screen edges. Long words and team names now shrink to fit,
  and "Pass the device to the drawer" wraps instead of being cut off in
  French.

## [1.1.15] - 2026-10-07

### Fixed
- The Tools menu entry is translated again. `main.lua` took `_` from
  KOReader's `gettext`, which knows nothing of this plugin's strings, so the
  menu label stayed English while the game's own screen, which goes through
  `i18n`, was translated. `_` now comes from `i18n` here too.
- `i18n_fr.lua` shipped to the device but was never loaded: nothing called
  `i18n.extend()` on it, so the whole table was dead weight. main.lua now
  merges it in before the menu entry is built.


## [1.1.14] - 2026-10-01

### Fixed
- Picks up game-common v1.5.0. Play statistics were recorded under a key no
  tool could match: `ReaderUI`/`FileManager:registerModule()` rewrite a plugin
  instance's `name` to `reader<id>` / `filemanager<id>` right after it is
  built, so this game's sessions were split across two rows and neither
  carried its plugin id. Rows written under the old keys are merged back on
  first read. The same release brings the `stopPlugin()` /
  `deletePluginSettings()` hooks KOReader 2026.07 calls when a plugin is
  deleted from the device (PR #15240).

  No change to this plugin's own code -- it inherits all of it from the
  shared library.

## [1.1.13] - 2026-09-30

### Added
- A spec over the word list: every category has an id, a name and all three
  difficulty buckets, no bucket is empty, every entry is a non-empty string
  without stray whitespace, and ids are unique. A missing bucket used to
  surface only when a team drew that category mid-round.
- The duplicate check is per-category on purpose: categories overlap by
  design -- "Shark" belongs to both ocean and animals -- so only a word
  repeated inside one category is a defect. There are none.

## [1.1.8] - 2026-07-29

### Changed
- Word picking draws uniformly at random with no repeat-avoidance, so
  the old bank of exactly 10 words per category/difficulty tier meant a
  repeat was likely within just a few rounds. Each category (French and
  English) now carries roughly 40 words per easy/medium/hard tier
  instead of 10.

### Added
- 16 new categories per language — transport, human body, clothing,
  music, technology, space, fantasy, movies and TV, celebrations,
  school, house, toys, ocean, weather, tools, and birds — bringing each
  language from 8 categories to 24.

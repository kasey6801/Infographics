# Slam School: How This Was Made

A companion document for [`index.html`](index.html), the Caribbean dominoes game in the
Entertainment section of the Infographics collection. It explains what the page does, how the
game works inside, what was changed for this site, and how to recreate it from a single prompt.

## What it is

Slam School teaches partner dominoes as played in Jamaica, Cuba, and Puerto Rico, then lets you
play it. Everything runs in the browser from one HTML file, and it works offline.

| Tab | What you do there |
|---|---|
| **Learn** | 14 short lessons, 7 on the basics and 7 on strategy, with bones to tap and questions to answer |
| **Puzzles** | 12 positions with every hand face up and exactly one winning play |
| **Play** | Full matches against three computer players, with an optional coach and count sheet |
| **Open table** | Move for all four seats, take plays back, and see one hand scored three ways |

There are eight table themes, a 2D and a 3D table, and sound generated in the browser.

## Where it came from

The game was first built with Claude as a claude.ai artifact, a page that runs inside Claude. This
version was made from that artifact. The rules, lessons, puzzles, and computer players are the same.

| Changed for this site | Why |
|---|---|
| Google Fonts removed | The collection uses system fonts only. Headings use Arial Black where available, otherwise the system font at its heaviest weight. |
| Three.js built into the page | The artifact downloaded this 3D library from a content delivery network (CDN). It is now stored in the file, so the page makes no outside requests. |
| Phone layout adjusted | System fonts are wider than the originals, so the score bar and a few buttons were resized to fit. |
| Site links added | A link back to the guides, this document, and the license. |

The game keeps its own table themes instead of the collection's Royal violet palette.

## The rule sets

| Rule set | Bones | How a match is won |
|---|---|---|
| Jamaica, partner | Double-six, 7 each | One point a hand. Six wins in a row while the other side has none. Losing a hand resets the score. |
| Jamaica, cut-throat | Double-six, 7 each | No partners. First to six while at least one player still has no wins. |
| Cuba, *doble nueve* | Double-nine, 10 each, 15 unused | Winners score the pips left in the opponents' hands. First to 100. |
| Puerto Rico, *quinientos* | Double-six, 7 each | Winners score every unplayed pip, plus bonuses. First to 500. |

House rules vary. These are the versions this game uses, not an official standard.

## How it works

**Rules engine.** Deals the bones, lists legal plays, detects a blocked game, and scores each hand
under the chosen rules. It is separate from the display, so it can be tested on its own.

**Computer players.** There are three levels:

- **Beginner** plays a random legal bone about half the time and its heaviest bone otherwise.
- **Regular** scores each play. It prefers to unload heavy bones and doubles, keep numbers it can
  follow, and play numbers the next opponent has already knocked on.
- **Shark** imagines possible deals that fit what it has seen, including who knocked on what. It
  plays each option through to the end (60 deals for double-six, 36 for double-nine) and picks the
  play that does best on average. It does not choose by looking at your hand.

**Coach.** Uses the Shark method to choose a play, then explains it in plain language, such as "It
gets a double out while its number is open."

**Puzzle solver.** With every hand visible, the solver searches every line of play to the end. After
you play, it also moves for the other seats, so a wrong answer is met with the best defence.

**3D table.** Three.js is stored as plain text inside the page and runs only when you choose 3D. If
3D is not available, the game stays in 2D.

**Saved settings.** Theme, sound, finished lessons, and solved puzzles are kept in your browser under
the key `slam-school`. Nothing is sent anywhere. A match in progress is not saved when you close the
page.

## Testing

These checks were run on 2026-12-06, before this version was published:

- **Puzzles:** all 12 have exactly one winning play, and it matches the listed answer.
- **Lessons:** all 37 steps use legal positions with no duplicated bones, and every bone listed as a
  correct answer can be played.
- **Matches:** 492 simulated matches (11,719 hands) across the four rule sets finished with no
  illegal plays and no lost bones.
- **Browser:** every lesson step, one puzzle, one hand under each rule set, the open table, the
  settings, and the 3D table were run in Chrome at desktop and phone sizes. There were no game
  errors and no outside requests.

The lessons' rules and Spanish terms were not checked against outside sources.

## Regenerate this page

```text
Build a single self-contained HTML file called "Slam School" that teaches and plays Caribbean
partner dominoes. Inline all CSS and JavaScript. Use system fonts only, no CDN links, no trackers,
and no network requests. If you use Three.js for a 3D table, store it inside the file and run it
only when the player chooses 3D.

TABS
- Learn: 14 short interactive lessons. Basics: the bones, matching ends, doubles and the pose,
  knocking, going out and the block, partners and turn order, three ways to keep score. Strategy:
  counting to eight, posing from strength, reading a knock, feeding your partner, playing doubles
  early, locking the game, and the sharp finish. Each step shows bones and asks the player to tap a
  bone, play a bone, or answer a question, with feedback on wrong answers.
- Puzzles: 12 positions with all hands visible and exactly one winning play. Use an exact solver to
  verify each one and to play the best defence.
- Play: one player against three computer players at Beginner, Regular, or Shark level, with a coach
  hint that explains its choice and a count sheet of hidden numbers.
- Open table: move for every seat, undo, and score the finished hand under all three countries' rules.

RULES
- Four seats, counter-clockwise, no drawing. A player who can play must play.
- Jamaica partner: double-six, one point a hand, six in a row to win, a loss resets the score, two
  points for going out with the key bone. A block goes to the lowest single hand.
- Jamaica cut-throat: no partners, first to six while someone still has none.
- Cuba: double-nine, ten each, winners score the opponents' pips, first to 100.
- Puerto Rico: double-six, winners score all unplayed pips, first to 500. Bonuses of 100 for a
  capicu or chuchazo, and 100, 75, 50, and 25 for going out in the first four hands. A block goes to
  the team with the lower total.

LOOK
- A one-screen app where the table is the stage. Eight table themes: three island, two classic, and
  three science fiction or fantasy. Drawn bones, a snaking line, slam effects, and generated sound.
- Works on phones, supports the keyboard, and respects reduced-motion settings.

Test the rules engine on its own with simulated matches before finishing.
```

## File map

| File | Purpose |
|---|---|
| `index.html` | The whole game, including Three.js r128 |
| `Slam-School-Explained.md` | This document |

Released under the [MIT License](https://github.com/kasey6801/Infographics/blob/main/LICENSE).
Three.js is copyright 2010-2021 Three.js Authors, also under the MIT License. Its notice is kept
inside the page.

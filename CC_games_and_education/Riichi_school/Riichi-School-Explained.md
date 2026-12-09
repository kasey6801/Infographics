# How Riichi School was made

A companion document for [`index.html`](index.html), the Japanese mahjong game in the Entertainment section of the Infographics collection.

Riichi School is a single web page that teaches Japanese (riichi) mahjong: 16 lessons, 14 puzzles, a table against three computer players, and a hand lab. It was built in one working session on 28 November 2026 from a one-line request. This note records what was decided, how it was built, how it was checked, and what was not checked.

## What changed for this site

The game was first built as a claude.ai artifact, a page that runs inside Claude. This version was made from that artifact in December 2026. The rules, computer players, tile art and puzzles are the same.

| Change | Why |
|---|---|
| Google Fonts removed | The collection uses only fonts already on the reader's device. Headings use the fallback serif font the page already listed. |
| Three.js built into the page | The artifact downloaded this 3D library from a content delivery network (CDN). It is now stored in the file, so the page makes no outside requests and works offline. |
| Two lesson sentences corrected | They disagreed with the game's own scoring. The three-colour straight and pure straight are worth one han, not two, in an open hand. When another player wins by self-draw, the dealer pays about twice what the others do, not one and a half times. |
| One hand lab example corrected | It loaded 12 tiles instead of 13, so it showed no result. |
| Deep Orbit theme adjusted | The round name ran into the scores beside it. |
| Site links added | A link back to the guides, this document and the licences. The three classic themes also follow the light or dark choice made elsewhere on the site. |

The game keeps its own six table themes instead of the collection's Royal violet palette.

The rest of this note describes the original build, updated where this version differs.

## The request

> "Following the concept of the chess teacher artifact, create one for mahjong."

The chess teacher was found by searching existing artifacts and past chats: **Knight School**, a chess tutor with lessons, puzzles, a computer opponent, a sandbox, switchable themes and a 3D board. It is a separate page, not the Chess Tutor in this collection. The first part of its page was read to reuse its design approach (colour and font settings per theme, a framed playing surface on the left, a text panel on the right).

## Decisions made before building

"Mahjong" covers several different games, so four questions were asked first. The answers set the scope:

| Question | Choice |
|---|---|
| Which variant | Riichi (Japanese) |
| Modes | Lessons, puzzles, play vs computer, hand lab |
| Table view | 2D by default, 3D toggle |
| Themes | Three mahjong classics plus three carried over from Knight School |

## Tools used

| Tool | What it is | What it did here |
|---|---|---|
| Node.js | Runs JavaScript outside a browser | Ran the rules engine through automated tests and simulated games |
| Python | General scripting language | Assembled the final page and drove the browser checks |
| Playwright | Controls a real browser from a script | Opened the page in headless Chromium, clicked through it, took screenshots at phone and desktop sizes, reported script errors |
| fontTools | Python library that reads font files | Pulled the outlines of 16 Chinese characters out of a font so tiles draw the same on every device |
| Three.js | JavaScript library for 3D graphics | Draws the 3D table; stored in the page and run only when the 3D view is first opened |

## How it is put together

Everything was written from scratch as separate source files, then merged into one page of about 172 KB. The version here is about 780 KB, because Three.js is stored inside it. The source files are not published separately, but each script is marked by name inside `index.html`.

| File | Lines | Job |
|---|---|---|
| `engine.js` | 359 | Rules: how far a hand is from ready, what it waits on, yaku (scoring patterns), fu (points for the shape of a hand), final points |
| `game.js` | 361 | A four-player hand from deal to result, plus the three computer skill levels |
| `tiles.js` | 96 | Draws all 34 tile faces as vector graphics |
| `content.js` | 204 | Lesson text, exercises and puzzles |
| `table3d.js` | 226 | The 3D table and its three cameras |
| `app.js` | 848 | The interface: modes, themes, animation, coach, hand lab |
| `style.css` | 299 | Layout and the six themes |

Three design choices are worth knowing:

- **Tile faces are drawn, not typed.** The character outlines come from Noto Serif CJK (SIL Open Font License) and are stored as shapes. A phone without Chinese fonts still shows correct tiles, and each theme can recolour them.
- **Every tile has an identity.** The game tracks all 136 tiles individually. That is what lets a discard slide from a hand to the pond in 2D and lets the 3D table animate the same moves.
- **Puzzle answers are computed.** Wait and discard puzzles ask the rules engine for the answer at run time, so the page cannot disagree with its own rules.

## How it was checked

**Rules engine.** About 30 hands with known values were scored and compared: for example 3 han 30 fu on a discard is 3,900, a dealer yakuman is 48,000, an open hand with no yaku is refused.

**Simulated games.** The computer players played 150 full games (850 hands) against each other. After every hand the test confirmed that all 136 tiles were accounted for, that points lost equalled points won, that the table still held 100,000 points, and that every discard was legal.

**Content.** A validator ran all 63 lesson steps, 26 exercises and 14 puzzles against the engine.

**In the browser.** A script played a complete East round through the real interface, with the human seat driven automatically. Screenshots were reviewed for lessons, puzzles, hand lab, play, the result card, three 3D camera views, and all six themes across those screens.

### Checked again for this site

These checks were run on 8 December 2026 on the version published here:

- **Rules.** 19 hands with known values were scored. The "tiles from ready" count was checked on 1,387 random hands, and payments were compared with a points table entered separately for the test.
- **Rare rules.** Robbing a kan, the four-kan limit, the closed-kan restriction after riichi and all three kinds of furiten were tested with hands set up for the purpose.
- **Simulated games.** 600 games (3,255 hands) finished with every tile and point accounted for and no illegal plays.
- **In the browser.** All 63 lesson steps, 26 exercises and 14 puzzles were completed through the real controls in headless Chrome, along with a full East round at phone size. The six themes, the three 3D cameras and the fallback to 2D were also checked. There were no script errors and no outside requests.

### What the original checks caught

| Problem | Found by | Fix |
|---|---|---|
| A tile was counted twice after a kan | Simulated games | Corrected the replacement-tile bookkeeping |
| A lesson called a closed four-triplet hand "All triplets"; it is really a yakuman | Content validator | Reworded the example as an open hand and added the fact to the lesson |
| A draft wait exercise had a third winning tile the answer key missed | Engine check on draft hands | Replaced the hand |
| A draft "discard the stray" exercise used a hand that was already complete | Engine check on draft hands | Replaced the hand |
| One scoring puzzle left the winning tile out of the hand | Content validator | Added it |
| Three lesson rows failed to display because of a notation slip | Content validator | Corrected the notation |
| Sideways tiles overlapped their neighbours | Screenshot | Added spacing for the tile's edge shadow |
| 3D table looked washed out and sat small in its frame | Screenshot | Corrected colour handling, moved the camera |
| Info bar wrapped to three lines on a phone | Screenshot | Moved the riichi-stick count into the table centre |
| Green "correct" ring was invisible on green felt | Screenshot | White-edged ring plus a tick badge |
| Picking a lesson from the list left a phone user scrolled to the bottom | Screenshot | Page now scrolls back to the table |

## What was not checked

- **Browsers.** Only headless Chromium and Chrome were used. Safari and Firefox were not tried.
- **3D on real hardware.** The 3D view was rendered in software inside the test browser, not on a phone's graphics chip.
- **Computer player strength.** The opponents were tested for legal and sensible play, not tuned against human results. In simulation only about 6% of hands ended in a draw, which suggests they push harder and fold less than experienced players do.
- **Outside sources.** The lesson text was checked against the game's own rules, not against a published rulebook.

One known limit: a hand that could only be completed by a fifth copy of a tile it already holds four of is treated as ready. Rule sets differ on this. It did not come up in a separate run of 2,161 simulated hands.

## Rules left out on purpose

East round only. No red fives. One winner per discard. No abortive draws, no liability payments, no nagashi mangan. These are listed in the app under Play, "Rules at this table".

## One-shot prompt to recreate it

The original session took a one-line request, four planning answers and several rounds of fixes. The prompt below folds all of that into a single message, so a fresh session can build without stopping to ask. It has been updated to match this version, with no web fonts or CDN. It will produce the same game in scope and behaviour, not an identical copy: lesson wording, tile artwork and layout details will differ from run to run.

Paste it as the first message in Claude Code, or in a new chat with code execution available.

```text
Build "Riichi School": a single-page web app that teaches Japanese (riichi)
mahjong to a complete beginner. Deliver one self-contained HTML file with all
CSS and JavaScript inside it: system fonts only, no CDN links, no trackers and
no network requests. Every decision is made below, so do not ask planning
questions; build, test, then report.

WHO IT IS FOR
An adult who has never played mahjong and cannot read Chinese numerals. Most
use will be on a phone in portrait, so design for a 390px-wide screen first
and let it widen to a two-column layout on desktop: playing surface on the
left, text panel on the right.

FOUR MODES (tabs)
1. Learn: 16 short lessons, in this order: the three suits; winds and
   dragons; terminals and simples; sequences and triplets; the winning shape
   (four sets and a pair); a turn (draw, discard); ready hands and waits;
   building a hand efficiently; calling chi, pon and kan; yaku (riichi, all
   simples, value tiles); riichi; more common yaku; dora; furiten and safe
   tiles; scoring (han and fu); seats, rounds and the dealer.
   Each lesson is 3 to 5 steps. Mix three step types: tiles shown with a
   short explanation; an animated demo where tiles slide between hand, pond
   and open sets with a caption per frame and a Replay button; and an
   exercise (tap the right tile or tiles, or pick one of several answers)
   with specific feedback for right and wrong. Exercises can be skipped.
2. Puzzles: 14 puzzles of three kinds, easy to hard: find every wait of a
   ready hand; choose the best discard from 14 tiles; score a finished hand
   or decide whether it can win at all. Include a "Show answer" button.
3. Play: one human at the bottom against three computer players. Three
   skill levels (Novice, Club, Sharp; Sharp folds against riichi using safe
   tiles). Game length: one hand or a full East round. A coach panel shows
   how many tiles the hand is from ready, the current waits with copies
   left, warnings for furiten and for a ready hand with no yaku, and what
   each candidate discard would leave. Tap a tile to select, tap again to
   discard. Offer Ron, Tsumo, Riichi, Pon, Chi, Kan and Pass as buttons when
   legal. End each hand with a result card: the winning hand, every yaku
   with its han, fu, points, and how each player's score moved.
4. Hand lab: build any hand from a 34-tile palette, with open sets, ron or
   tsumo, riichi on or off, and seat wind. Show live: tiles from ready and
   which tiles help; for a ready hand, each wait and what it would score;
   for a complete hand, yaku, fu breakdown and points. Include a full yaku
   reference table and a button that loads example hands.

RULES
East round only, 25,000 starting points. No red fives. Open all-simples
allowed. One winner per discard (nearest in turn order). Include riichi,
double riichi, ippatsu, ura dora, kan dora, all three kinds of kan, robbing
a kan, furiten (permanent, temporary and riichi), swap-calling restriction,
exhaustive draw with ready payments, dealer repeats and repeat counters.
Score all standard yaku and yakuman, fu, and limit hands. Leave out abortive
draws, liability payments and nagashi mangan. List these house rules in the
app.

TILES
Draw all 34 tile faces as vector graphics so they look the same on every
device. Do not rely on the device having Chinese fonts: convert the needed
character outlines to shapes from an openly licensed font. Provide a
"Number hints" switch that prints a small digit or wind letter on each tile.

TABLE VIEWS
2D by default: square table, four discard ponds around a centre box showing
round, tiles left and scores, opponents' hands face down along the edges,
the player's hand large below the table. Animate tiles moving between
places. Add a 3D toggle with Seat, Overhead and Orbit cameras using
Three.js, stored inside the file and run only when 3D is first opened; fall
back to 2D with a plain message if 3D is not available. In 3D, opponents' hidden tiles
must stay hidden from every camera angle. The player still discards from
the 2D hand strip below the table.

THEMES
Six switchable table themes that restyle the whole page, tiles included:
three classic (green felt, rosewood, pale jade) that follow the viewer's
light or dark setting, and three cinematic and always dark (neon noir,
space opera, high fantasy) with a subtle animated background. Respect
reduced-motion settings.

BUILD AND CHECK BEFORE FINISHING
- Write the rules engine as its own module and test it outside the browser:
  score at least 25 hands with known values, then have the computer players
  play at least 100 full games against each other, checking after every
  hand that all 136 tiles are accounted for, points sum to 100,000 and
  every discard was legal.
- Compute puzzle answers from the engine at run time, and validate every
  lesson exercise and puzzle against the engine before finishing.
- Open the finished page in a headless browser at phone and desktop sizes,
  play one full game through the real interface with the human seat
  automated, confirm there are no script errors, and look at screenshots of
  each mode, the result card, the 3D views and every theme. Fix what you see.

SAVE AND REPORT
Remember lesson and puzzle progress, theme and settings in the browser
only. When done, give a short summary of what was built, what was tested,
and what was not tested.
```

Two things to adjust if the result drifts:

- **Scope too large for one pass.** Drop the 3D paragraph and ask for it as a second message once the 2D game works. That is how the chess version was built.
- **Different variant.** Replace the RULES block and the lesson list. The rest of the prompt does not depend on riichi.

## File map

| File | Purpose |
|---|---|
| `index.html` | The whole game, including Three.js r128 |
| `Riichi-School-Explained.md` | This document |

Released under the [MIT License](https://github.com/kasey6801/Infographics/blob/main/LICENSE). Three.js is copyright 2010-2021 Three.js Authors, also under the MIT License, and its notice is kept inside the page. The tile characters are outlines from Noto Serif CJK, under the SIL Open Font License.

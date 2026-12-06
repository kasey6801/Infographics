# How to Read a Research Paper: How This Was Made

A companion document for two pages in the AI for Knowledge Workers section of the Infographics
collection: the [guide](index.html) and its [presentation](presentation/index.html). It explains
what they cover, how the guide was tested, what was changed for this site, and how to recreate both
from a single prompt.

## What they are

| Page | What it holds |
|---|---|
| **Guide** | Six steps for reading a paper, 11 tips for first-time readers, two diagrams, tables of study designs and warning signs, a 29-item checklist, test results, and sources |
| **Presentation** | 16 slides with speaker notes, covering the same steps in pictures, plus where to find research |

The advice covers clinical, qualitative, business, and artificial intelligence (AI) research,
because each tends to fail in different ways.

## Where they came from

Both were first built with Claude on claude.ai in November 2026: the guide as a document, and the
presentation as a slide deck. The starting point was a blog post and TikTok videos by Melanie Byrd
(@mellythesciencegeek), extended with published reading guides: mainly Keshav's three-pass method,
Greenhalgh's *How to Read a Paper* series, and Carey, Steiner, and Petri's ten rules. The guide lists
every source.

## How the guide was tested

The guide was used to read nine AI papers in two rounds. Each round exposed gaps, and the guide was
revised to close them. The paper-by-paper results are in the guide.

**Added after the first round (six papers)**

- An overview with the six-step diagram
- Where to find the test details in computer science and AI papers
- A check of peer-review status before the first pass
- Method, benchmark, and audit papers as study designs
- Machine learning questions on data leakage, repeated runs, baselines, benchmark subsets, and code
- Checklist items for review status and AI papers

**Added after the second round (three papers)**

- The 11 tips for first-time readers
- Position papers, with questions for judging an argument
- Questions on AI graders and on how many independent units sit behind a large count
- Checklist items for AI grading, results that are mentioned but not shown, and position papers

Not every paper was read in full. One was read from its abstract only, and the guide says which.

## What changed for this site

| Change | Why |
|---|---|
| Rebuilt as two self-contained web pages | The originals only run inside claude.ai. These pages load nothing from other sites. |
| Royal violet colors, system fonts, and dark mode | To match the rest of the collection. Red and green appear only where a slide contrasts a validated grader with an unvalidated one, or gives a warning. |
| Icons and arrows redrawn | The originals used parts that only exist in the claude.ai slide editor. |
| "Common oversimplifications" section reworded | It now describes common shortcuts in general terms. One statistic that could not be verified was left out. |
| CONSORT, STROBE, and PRISMA checked and linked | The original named these reporting checklists from memory. Their names and purposes were confirmed on the EQUATOR Network site. |
| Two slide statements corrected | They went further than the guide. One said no AI paper fit the clinical design tree, where the guide says they rarely do. The other said only one paper checked its AI graders, when the second had done spot checks. |
| Two links updated | The Association for Information Systems and Chartered Association of Business Schools pages had moved. |
| Abbreviations spelled out | Both pages also have a full list. |

The rest of the wording follows the originals.

## Limits

- Facts were checked on 3 November 2026. Preprints, journal lists, and conference details can change.
- The nine papers were not read again for this version.
- Some publisher sites block automated checks, so not every source link could be opened by script
  when this version was published.

## How the pages work

**Guide.** Plain HTML with two drawn diagrams. On phones, the diagrams become lists and the tables
become stacked entries. Checklist ticks are not saved. "Print the checklist" prints it on one page.

**Presentation.** Each slide is drawn at 1920 by 1080 and scaled to fit the window.

| To | Use |
|---|---|
| Move | Arrow keys, the buttons, the slide menu, or a swipe |
| Show or hide speaker notes | The button or the N key |
| Go full screen | The button or the F key, where the browser allows it |
| Save as PDF | Print, then save. Each slide fills one page. |
| Link to one slide | Add its number to the address, such as `#5` |

The only thing either page saves is your light or dark setting, in your own browser.

## Regenerate these pages

```text
Build two self-contained HTML pages that teach people to read research papers critically. Inline all
CSS and JavaScript. Use system fonts only, no CDN links, no trackers, and no network requests.
Support light and dark mode. Spell out every abbreviation on first use and list them all at the end.

PAGE 1: GUIDE, "How to Read a Research Paper"
- Overview: six steps (set your goal, ten-minute first pass, identify the design, appraise the
  methods, read the results, judge and record), with a diagram that highlights step 4.
- Tips for first-time readers: 11 habits, each with an example from a real paper.
- Anatomy of a paper: a table of sections, how much weight each deserves, and what to watch for.
- Reading strategy: Keshav's three passes and five Cs, and how to check peer-review status.
- Study designs: a three-question decision tree after Oxford's Centre for Evidence-Based Medicine, a
  table of designs, and the types common in AI research (method, benchmark, audit, and position).
- Judging the methods: questions on sample, comparison, measures, analysis, and conclusions, with a
  separate set for machine learning papers.
- Qualitative research, business research, and common oversimplifications.
- A checklist readers can tick and print on one page.
- Test the guide on recent papers. Report what it caught, what it missed, and which papers were not
  read in full.
- Cite sources in APA style with links. Open every page you cite. Say so if you could not verify a
  claim.

PAGE 2: PRESENTATION, 16 slides at 1920 by 1080 with speaker notes
- One picture per slide: the process, time per pass drawn to scale, section weights as bars, the
  design tree, AI paper types, five method questions, percentages turned into counts, big numbers
  built on few independent units, who did the grading, preprint or reviewed, where to find research
  (general and for a business doctorate), how to check what you find, six habits, and a three-sentence
  summary.
- Arrow keys, swipe, a slide menu, full screen, and notes that can be hidden. On phones, show the
  notes under the slide. Print one slide per page.
```

## File map

| File | Purpose |
|---|---|
| `index.html` | The guide |
| `presentation/index.html` | The presentation |
| `Reading-Research-Papers-Explained.md` | This document |

Released under the [MIT License](https://github.com/kasey6801/Infographics/blob/main/LICENSE).

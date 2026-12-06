# The Seven Patterns of AI Field Guide: How It Was Made

A build log for `7-Patterns-AI-project-management/index.html`, the field guide to the Seven
Patterns of AI for project managers. It records the sources, the process, and a one-shot
prompt that can recreate the guide from scratch.

## 1. What it is

A single, self-contained HTML page that turns PMI's Seven Patterns of AI into a working
reference for portfolio, program, and project practitioners. The page combines four sources:

1. **PMI's Seven Patterns of AI: Quick Reference Guide (2026)**, the companion resource to
   PMI Essentials: Seven AI Project Patterns. This supplies the per-pattern field kit:
   definition, common uses, three key data considerations, three helpful perspectives
   (who to involve), and three responsible-use considerations.
2. **The Standard for Artificial Intelligence in Portfolio, Program, and Project Management
   (PMI, 2026, ANSI/PMI 26-007-2028)**. This supplies the "In project work" applications,
   cited inline by page: the ring diagram (Figure 6-1, p. 206), the problem-domain framing
   (pp. 205-206), the human-in-the-loop pairing (pp. 206-207), the automating-assisting-
   augmenting spectrum (Figure 1-2, p. 9), the application-areas list (p. 64), AI-as-a-
   deliverable examples (Table 1-1, p. 8), agentic AI virtual team members (pp. 9-10), and
   portfolio use cases such as anomaly exception alarms and predicted landing positions
   (pp. 149-150).
3. **PMI's Seven Patterns of AI blog post** (pmi.org/blog/seven-patterns-of-ai), cited as a
   reference; its content overlaps the quick reference guide.
4. **IIL's practitioner taxonomy** (Kopko, "The 7 AI Patterns Every Project Professional
   Should Know"). This supplies the project-management use cases (schedule variance
   monitoring, EAC forecasting, meeting summarization, resource optimization, construction
   progress vision), the CRISP prompt framework, and the adoption advice: problem before
   tool, and data quality governance before pattern selection.

The page also notes the PMI-CPMAI exam tie-in: pattern-to-problem mapping is an enabler in
Domain II, Identify Business Needs and Solutions, which carries 26% of scored questions,
and the Seven Patterns is a listed exam reference (PMI-CPMAI Examination Content Outline,
September 2025).

## 2. The build process, step by step

### Step 1: Gather and reconcile the sources

The quick reference guide and the standard use slightly different pattern names
(Conversation and Human Interaction versus Conversational and Human Interaction,
Hyperpersonalization versus Hyper-Personalization, Predictive Analytics and Decisions
versus Predictive Analytics and Decision Support). The guide uses the standard's Figure 6-1
names in the diagram and notes the variants once in the figure caption. IIL's taxonomy uses
different labels entirely (anomaly detection, classification, forecasting, NLP,
optimization, recommendation, computer vision); those were mapped onto the PMI patterns in
the "Other names you will see" table rather than presented as a competing framework.

### Step 2: Give every pattern the same field kit

Each of the seven patterns is a collapsible section with an identical structure: definition,
common uses, three data-consideration chips, who to involve, responsible use, and an
"In project work" callout. Uniform structure is the point of a pattern language; a reader
should be able to compare any two patterns row by row.

### Step 3: Write with citation discipline

Quick-reference-guide content is paraphrased and attributed as (PMI, 2026a). Everything
sourced from the standard carries an inline page citation as (PMI, 2026b, p. X). IIL
content is attributed as (Kopko, n.d.). Nothing is quoted at length; the sources are PMI
member benefits and the page paraphrases with citations, the same approach as the
PMI-Standard-for-AI-in-PPPM overview in this collection.

### Step 4: Rebuild the figure

The ring diagram is an original inline SVG adapted from the standard's Figure 6-1
(p. 206), reusing the SVG conventions of the PMI-Standard-for-AI-in-PPPM page so both
diagrams render identically in light and dark themes.

### Step 5: Verify against the sources

Every page citation was checked against the licensed PDF of the standard. The per-pattern
content was checked line by line against the quick reference guide.

### Step 6: Restyle to the collection's design language

The page follows STYLE_GUIDE.md: one self-contained file, system fonts only, no external
resources, Royal violet palette via CSS variables, hard offset shadows, mono uppercase
labels, `<details>` sections with expand/collapse toolbar, shared `theme` localStorage key
with a no-flash head script, and the MIT license footer.

## 3. The tech, in plain language

- One HTML file, roughly 550 lines, with all CSS and JavaScript inline. No CDNs, no web
  fonts, no trackers. It works offline and prints cleanly (the print stylesheet forces all
  sections open and hides the controls).
- Light and dark themes share one set of CSS variables; a fixed toggle persists the choice
  to localStorage under the site-wide `theme` key, so the whole collection switches
  together.
- The diagram is hand-written SVG using theme-variable fills, so it recolors with the
  theme instead of being a baked image.
- Accessibility: the SVG has `role="img"` and a `<title>`, buttons have aria-labels, and
  focus outlines are visible.

## 4. How to adapt it

- To reskin for another brand, change the CSS variables in `:root` and
  `[data-theme="dark"]`.
- To add a pattern (if PMI ever extends the taxonomy), copy any `<details>` block and add a
  node to the SVG ring.
- To turn it into a one-glance poster, delete the `<details>` bodies and keep the
  summaries, tiles, diagram, and the "Using the patterns" cards.

## 5. One-shot prompt to recreate this

> Build a single self-contained HTML infographic called "The Seven Patterns of AI: A Field
> Guide for Project Managers". Sources: PMI's Seven Patterns of AI Quick Reference Guide
> (2026) for per-pattern content, The Standard for AI in PPPM (PMI, 2026) for project-work
> applications cited inline by page, PMI's seven-patterns blog post, and IIL's "The 7 AI
> Patterns Every Project Professional Should Know" for PM use cases and adoption advice.
>
> Structure: (1) header with mono eyebrow, date, and version; (2) a "Why patterns, not
> tools" lede: the patterns classify AI by the type of insight it produces, and the
> strategic question is "which pattern fits this problem?"; (3) four stat tiles: 7 patterns,
> 1 question to ask first, 3 responsible-use checks each, 26% CPMAI exam domain; (4) an
> inline SVG ring diagram of the seven patterns around a central hub, adapted from the
> standard's Figure 6-1 (p. 206); (5) seven collapsible `<details>` sections, one per
> pattern (Recognition; Conversational and Human Interaction; Predictive Analytics and
> Decision Support; Patterns and Anomalies; Hyper-Personalization; Goal-Driven Systems;
> Autonomous Systems), each with definition, common uses, three data-consideration chips,
> who to involve, responsible use, and an "In project work" callout citing the standard by
> page; (6) a taxonomy-mapping table titled "Other names you will see"; (7) a "Using the
> patterns" close with four cards: problem before tool, data before patterns, the
> automate-assist-augment spectrum (p. 9), and humans in the loop (pp. 206-207), ending
> with the quote "AI is a supplement that augments human capabilities rather than replacing
> them" (p. 207); (8) an APA references footer with an MIT license line.
>
> Design rules: system font stack only, no external resources, Royal violet palette
> (#E4DEF3 page, #1B191F ink, #6840A6 violet accent, #2E6149 green accent), 1.5px ink borders
> with hard offset shadows, mono uppercase section labels, dark mode via
> `[data-theme="dark"]` variable overrides with a no-flash head script and a fixed
> top-right toggle persisting to localStorage key `theme`, expand/collapse-all toolbar for
> the details sections, no em dashes anywhere in the prose, and a print stylesheet that
> opens all sections.

## 6. Publishing checklist

- [x] `index.html` in its own folder for a clean URL
- [x] This companion `.md`
- [x] Landing-page card in the Project, Program and Portfolio Management section with "Open guide" and "How this was made"
      links
- [x] Landing page "Last Updated" date bumped
- [ ] Commit and push (deliberately left for a manual review pass; preview locally with
      `python3 -m http.server 8000` from the collection root)

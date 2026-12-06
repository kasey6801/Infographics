# How this was made: Reading China's Five-Year Plans

## Source material

The request was to research China's Five-Year Plans from the Wikipedia overview and highlight
the investment opportunities they imply, plus the global impact. The starting point was
[Five-year plans of China](https://en.wikipedia.org/wiki/Five-year_plans_of_China), used only
as a finding aid. No figure on the page is cited to Wikipedia.

**Official statistics and instruments**

- National Bureau of Statistics, [Industrial producer price indexes, March 2026](https://www.stats.gov.cn/english/PressRelease/202604/t20260413_1963289.html)
- National Bureau of Statistics, [Industrial producer price indexes, July 2026](https://www.stats.gov.cn/english/PressRelease/202608/t20260810_1965017.html)
- The State Council, [Renewables account for over 60 pct of China's power capacity in 2025](https://english.www.gov.cn/archive/statistics/202601/30/content_WS697cb463c6d00ca5f9a08da7.html)
- Ministry of Finance and State Taxation Administration, Cai Shui [2026] No. 1, announced
  9 January 2026, via [MSA Asia](https://msadvisory.com/export-tax-refunds-in-china/)

**Institutional analysis**

- [Carbon Brief](https://www.carbonbrief.org/qa-what-does-chinas-15th-five-year-plan-mean-for-climate-change/), energy and climate targets
- [CSIS](https://www.csis.org/analysis/chinas-nuclear-energy-priorities-under-its-15th-five-year-plan), nuclear priorities
- [MERICS](https://merics.org/en/comment/deciphering-15th-five-year-plan), continuity and shift analysis
- [FPRI](https://www.fpri.org/article/2026/05/decoding-chinas-15th-five-year-plan/), draft versus final text
- [DigiChina, Stanford](https://digichina.stanford.edu/work/forum-technology-in-chinas-15th-five-year-plan/), technology expert forum
- [Green Finance & Development Center](https://greenfdc.org/chinas-15th-five-year-plan-2026-2030-a-comprehensive-analysis-for-chinas-green-transition-in-climate-emissions-energy-industry-metals-and-finance/), green transition figures
- [Global Energy Monitor](https://globalenergymonitor.org/report/chinas-solar-and-onshore-wind-capacity-reaches-new-heights-while-offshore-wind-shows-promise/), annual capacity additions
- [Fastmarkets](https://www.fastmarkets.com/insights/base-metals-demand-outlook-under-chinas-15th-five-year-plan-reactive-analysis/), base metals
- [Asia Society Policy Institute](https://asiasociety.org/policy-institute/chinas-next-move-economic-priorities-and-policy-shifts-2026), structural issues

**Trade press and advisory**, attributed inline wherever used: China Briefing
([targets](https://www.china-briefing.com/news/chinas-15th-five-year-plan-key-insights-for-foreign-investors/),
[recommendations](https://www.china-briefing.com/news/chinas-15th-five-year-plan-recommendations-key-takeaways-for-foreign-businesses/)),
[The Diplomat](https://thediplomat.com/2026/03/chinas-5-year-plan-has-moved-beyond-the-chip-war-washington-hasnt-noticed/),
[ESS News](https://www.ess-news.com/2026/07/17/china-targets-battery-and-solar-overcapacity-with-new-consumption-taxes/),
[Tom's Hardware](https://www.tomshardware.com/tech-industry/china-drafts-295-billion-plan-to-build-a-national-ai-data-center-grid-running-on-80-percent-domestic-chips),
[World Economic Forum](https://www.weforum.org/stories/2026/03/what-china-new-5-year-plan-mean-global-trade-and-investment/).

## Process

1. **Scoped the deliverable.** Chose an HTML review in this collection over a written report,
   a forward-focused treatment weighted to the 14th and 15th plans, and a sector and thematic
   map with no named securities.

2. **Gathered first-pass research.** Fetched the plan overviews, analyst commentary and
   sector coverage. This pass produced a complete draft plan, and it was wrong in ways that
   were not visible from inside it.

3. **Adopted a source validation policy before writing anything.** Four tiers: official
   statistics and instruments; institutional analysis with named authors; trade press, usable
   only with inline attribution; and aggregators and content farms, not usable at all. Rules:
   load-bearing figures need two independent sources, a figure restated by two outlets from one
   analyst counts as one source, Wikipedia is never a citation, nothing that failed to fetch may
   be cited, state outlets are usable for official target values but never for assessment, and
   anything that will not confirm is cut rather than softened.

4. **Ran a verification pass against that policy.** It changed the substance of the page. Three
   findings reversed or materially weakened claims that were in the approved plan:

   - **The exported-deflation thesis was stale and backwards.** The first draft led on "39
     consecutive months of producer price deflation", sourced from a search snippet pointing at
     a content farm. National Bureau of Statistics releases show producer prices turned positive
     in March 2026 at 0.5 percent and reached 3.5 percent by July 2026, with mining and
     quarrying at 16.4 percent. The section was rewritten around the reversal, with the
     month-on-month decline and base-effect caveats stated rather than buried.
   - **The RMB 2 trillion AI computing grid is not in the plan.** It was the headline figure on
     the strongest sector card, presented as a plan commitment. It is a separate initiative
     drafted and reported in June 2026, three months after adoption. It now sits in a visually
     distinct block labelled "reported, not adopted".
   - **The emissions estimate is one analyst, not two sources.** Carbon Brief and greenfdc both
     carry the 3 to 6 percent figure and both trace to Lauri Myllyvirta, so it is attributed by
     name rather than presented as a consensus finding.

   Corrected in the same pass: carbon intensity 17 percent rather than 17.7, the non-fossil
   baseline 21.7 percent rather than 20.8, LGFV debt about 50 percent of GDP per the IMF rather
   than 45, the digital economy baseline 10.5 percent, and R&D growth stated as above 7 percent
   rather than 7.1. The grain capacity and PM2.5 figures had unit errors and would not confirm,
   so they were cut. Growth of 4.5 to 5 percent was demoted from a plan target to an analyst
   expectation, because the Outline sets no numeric five-year GDP figure.

   Five sources were struck from the reference list for never returning content: HKTDC, BCG,
   Neuberger Berman, HSF Kramer, and the Congressional Research Service brief, whose PDF is a
   signature-only file with no text layer.

   The pass also added material the first draft lacked: the 110 GW nuclear target confirmed
   independently by Carbon Brief and CSIS, 8 GW of fast reactors, 100 GW of offshore wind,
   420 GW of cross-regional transmission, and the exact Ministry of Finance instrument behind
   the tax changes. Solar additions were corroborated by summing annual figures, 55 plus 88 plus
   216 plus 278 plus 315 GW, giving about 952 GW against the 951 GW claim.

5. **Set the prose register.** This repo has no writing guide; `STYLE_GUIDE.md` is a design
   reference whose only prose rule is "no em dashes". The governing register was therefore taken
   from `CAD-NATO-Defense-Spending/index.html`, the neighbouring page in the Topic Explorer section and
   the closest analogue in subject. Its signature is explicit epistemic labeling, separating
   confirmed from reported from estimated, and a caveats block naming every soft figure. Both
   were carried over.

6. **Wrote the page and audited it.** Checked for em dashes, external asset loads, source labels
   on every numeric claim, absence of the five struck sources, both themes, and responsive
   behaviour.

7. **Added the acronym rule to the style guide and applied it.** `STYLE_GUIDE.md` gained a hard
   rule requiring every acronym to be spelled out on first use with the short form in
   parentheses, covering figure captions and source labels as well as body prose, plus an
   Abbreviations block for pages carrying many short forms. Auditing this page against the new
   rule found GW, GDP, USD, RMB, AI, CO<sub>2</sub>, t sce, R&D, 6G and WTO undefined, and ICAS
   used in a caption and a source label without being expanded or listed in the references
   anywhere. Two ordering problems surfaced that a reading pass would have missed: WTO first
   appeared inside an SVG band label, ahead of the caption that defined it, and the same figure's
   `aria-label` carried the old wording, so the screen reader text and the visible text had
   drifted apart. The band label was reworded, the caption now introduces the term, and
   references for ICAS and for the Xinhua target reporting were added.

## Build

Follows [`STYLE_GUIDE.md`](../STYLE_GUIDE.md): one self-contained HTML file, no CDN links, no
external scripts or stylesheets, no web fonts, no runtime network calls, inline CSS and minimal
inline JS, system font stack, MIT License footer, and the shared `localStorage` theme key so
dark mode stays in sync across the collection.

Structure and components are taken from
`falling-for-flattery-stakeholder-engagement/index.html`; the `.fig` figure treatment and SVG
theming classes are taken from `PMI-Standard-for-AI-in-PPPM/index.html`. Two components are new:
`.reported`, a dashed-border block that keeps drafted policy visually separate from adopted
policy, and `.meter`, the five-block signal indicator repeated across the sector cards.

All three figures are hand-authored inline SVG, themed through CSS classes so they follow dark
mode, each with `role="img"`, an `aria-label` and a `<title>`. The producer price chart plots
only verified months and shows the unverified April to May interval as a dashed segment rather
than interpolating across it.

**Prepared:** 2026-08-16 with Claude Code.

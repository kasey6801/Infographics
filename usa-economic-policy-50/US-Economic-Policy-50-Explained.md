# Fifty Years of U.S. Economic Policy: How This Was Made

This is a companion document for the [report](index.html) in the Infographics collection. It explains
what the report covers, where its numbers come from, how they were calculated and checked, and how to
recreate it from a single prompt.

## What it is

The report covers the United States (U.S.) economy from 1976 to 2026. It shows what changed under each
president, and what peer-reviewed research says about which policies caused those changes.

| Section | What it holds |
|---|---|
| Summary | Five headline numbers and seven main findings, including the wealth shares of the wealthiest 1% and the bottom 50% |
| How to read this report | Key terms, a link to the financial terms section, and why an event during a term does not prove that a policy caused it |
| The 50-year record | Output per person, inflation, unemployment and recessions, the top income and corporate tax rates and the top rates on short-term and long-term capital gains beside the budget balance, and taxes on labor income and capital income beside the budget balance and growth (Figures 1 to 4, Table 1) |
| Policy periods | Eight periods from Carter to the second Trump term: the main laws, the results, and events outside the government's control. Each period ends with a box of the same measures for each president: the top income and corporate tax rates, private-sector jobs, and the shares of net worth held by the wealthiest 1% and the bottom 50% of households. |
| The federal budget | Deficits, debt, the change from surplus to deficit after 2001, and the largest tax laws (Figures 5 and 6, Tables 2 and 3) |
| Jobs by presidential term | Private-sector jobs by term and by party, and how the counting method changes the result (Figure 7, Table 4) |
| Who received the gains | Productivity, household income, weekly earnings, wealth shares by presidency, and the research debate on inequality (Figures 8 and 9) |
| What research says about cause | Peer-reviewed findings on growth, taxes, tariffs and inflation (Table 5) |
| Financial terms explained | 36 terms for readers who are new to the topic, in six groups: output and growth; prices, jobs and income; the federal budget and debt; taxes; money and finance; and how the report calculates. A government source supports each definition. |
| Limits, sources, abbreviations | What the report does not cover, 69 sources in five groups, and every abbreviation spelled out |

## Where it came from

The report was built with Claude Code on 8 December 2026 and revised on 9 and 12 December 2026 (see
Revisions). The brief asked for a report on U.S. economic progress, supported by government data and
peer-reviewed research, with about 80% of the text in Simplified Technical English.

The report is neutral by design:

- It applies the same dates, measures and tests to presidents of both parties.
- It uses "during" and "under" only to describe timing.
- It states a cause only when a cited source gives evidence for that cause.
- Where researchers disagree, it cites both sides.

## Sources

The report cites 69 sources in five groups.

| Group | Count | Includes |
|---|---|---|
| Government data | 13 | Agency data series published through Federal Reserve Economic Data (FRED), Treasury Fiscal Data, Internal Revenue Service (IRS) tables of income tax rates and of corporate tax rates, Office of Management and Budget (OMB) tables of receipts by source, a Treasury table of taxes paid on capital gains, and archived Social Security Administration (SSA) pages of payroll tax rates |
| Government reports and records | 25 | Congressional Budget Office (CBO) outlooks from 1993 and 2000, Congressional Research Service (CRS) reports, including three on capital gains taxes, Treasury tax tables, IRS instructions for the corporate tax return (2003 to 2017), House roll calls, the Financial Crisis Inquiry Commission conclusions, a 2026 Supreme Court opinion, public laws, and Federal Reserve History essays |
| Peer-reviewed research | 13 | Journal articles on presidents and growth, tax changes, monetary policy, inequality, the mortgage crisis, import competition, government spending, tariffs and pandemic-era inflation |
| Commissioned journal articles and other analysis | 6 | Three *Journal of Economic Perspectives* articles, the Urban-Brookings Tax Policy Center, the Penn Wharton Budget Model, and National Public Radio (NPR) |
| Definitions | 12 | Glossary and guide pages from the Bureau of Economic Analysis (BEA), the Federal Reserve, FRED, Treasury Fiscal Data, CRS reports on budget procedure and on the tax system, the IRS, the Securities and Exchange Commission (SEC) Investor.gov glossary, the Consumer Financial Protection Bureau (CFPB), the International Trade Administration (ITA), and the Census Bureau |

**Source rules**

- Government data and peer-reviewed research come first.
- Every source was opened before it was cited. Statements that no source confirmed were cut.
- Wikipedia is never cited.
- The financial terms section was to use Investopedia for its definitions. Investopedia refuses
  automated access, so government glossaries and guide pages supply every definition instead. The
  section also cites data sources from the main list, such as BLS for the unemployment rate.
- Each definition is in the report's own words, in Simplified Technical English. None is a quotation.
- The *Journal of Economic Perspectives* commissions most of its articles, so the report lists them
  apart from the peer-reviewed research.

**Debates where both sides are cited**

| Question | Sources |
|---|---|
| How much did income inequality increase? | Piketty, Saez and Zucman (2018); Auten and Splinter (2024) |
| Which borrowers drove mortgage defaults? | Mian and Sufi (2009); Adelino, Schoar and Severino (2016) |
| What caused the 2008 financial crisis? | The Financial Crisis Inquiry Commission's conclusions, and its dissenting members as reported by NPR |

**Sites that refuse automated access**

- The CBO website refuses automated access. The two CBO reports and one Treasury paper come from the
  University of North Texas (UNT) web archive, which keeps copies of federal websites.
- The SSA website also refuses automated access. Its payroll tax rate history and its page on the
  contribution and benefit base come from UNT archive copies dated 25 February 2025. The archive
  sometimes returns a server error, so the download script tries each file again.
- Some CRS reports come from EveryCRSReport.com, which republishes them.
- Investopedia refuses automated access, so the report does not use it (see Source rules).
- Publisher websites also block automated reading. For this reason, most journal articles were read
  as abstracts through the Crossref and OpenAlex metadata services.

## Data

All series were downloaded from FRED as comma-separated values (CSV) files on 8 December 2026. A fresh
download on 9 December 2026 was identical, file for file. FRED republishes data from the agencies
listed below: the Bureau of Labor Statistics (BLS), the Bureau of Economic Analysis, the Office of
Management and Budget (OMB), the Treasury, the Census Bureau, the Federal Reserve Board, the National
Bureau of Economic Research (NBER), and the Internal Revenue Service (IRS). GDP is gross domestic
product, and Q3 2026 is the third quarter of 2026.

| Measure | FRED series | Agency | Frequency | First value | Latest value |
|---|---|---|---|---|---|
| Private-sector jobs | USPRIV | BLS | Monthly | 1939 | Nov 2026 |
| Total nonfarm jobs | PAYEMS | BLS | Monthly | 1939 | Nov 2026 |
| Unemployment rate | UNRATE | BLS | Monthly | 1948 | Nov 2026 |
| Consumer Price Index | CPIAUCSL | BLS | Monthly | 1947 | Oct 2026 |
| Output per hour | OPHNFB | BLS | Quarterly | 1947 | Q3 2026 |
| Median weekly earnings, after inflation | LES1252881600Q | BLS | Quarterly | 1979 | Q3 2026 |
| Real GDP | GDPC1 | BEA | Quarterly | 1947 | Q3 2026 |
| Real GDP per person | A939RX0Q048SBEA | BEA | Quarterly | 1947 | Q3 2026 |
| Budget balance, dollars | FYFSD | OMB | Fiscal year | 1901 | FY2026 |
| Budget balance, % of GDP | FYFSGDA188S | OMB | Fiscal year | 1929 | FY2025 |
| Debt held by the public, % of GDP | FYGFGDQ188S | Treasury, OMB | Quarterly | 1970 | Q2 2026 |
| Gross federal debt, dollars | GFDEBTN | Treasury, OMB | Quarterly | 1966 | Q2 2026 |
| Gross federal debt, % of GDP | GFDEGDQ188S | Treasury, OMB | Quarterly | 1966 | Q2 2026 |
| Median household income, after inflation | MEHOINUSA672N | Census Bureau | Yearly | 1984 | 2025 |
| Share of net worth, top 1% | WFRBST01134 | Federal Reserve Board | Quarterly | 1989 | Q2 2026 |
| Share of net worth, bottom 50% | WFRBSB50215 | Federal Reserve Board | Quarterly | 1989 | Q2 2026 |
| Recession months | USREC | NBER | Monthly | 1854 | Nov 2026 |
| Top income tax rate | IITTRHB | IRS | Yearly | 1913 | 2018 |

**Documents used for Figure 4**

Figure 4 also uses tables and pages from outside FRED. A script downloaded them on 12 December 2026,
together with fresh copies of GDPC1, FYFSGDA188S and USREC. A second download into a separate folder
on the same day was identical, file for file. The script reads each rate from its document and
checks 47 passages. It stops if one passage is missing. Figure 3 uses the same rates on long-term
capital gains as Figure 4. Its rates on short-term capital gains, and the text on the rates that
most people pay, come from the documents below.

| Measure | Document | Agency | Years used |
|---|---|---|---|
| Payroll, corporate and individual income tax receipts, % of GDP | Historical Table 2.3, Budget for FY2027 | OMB | FY1976 to FY2025 |
| The same receipts in dollars (check) | Historical Table 2.1 | OMB | FY1976 to FY2025 |
| GDP for each fiscal year (check) | Historical Table 1.2 | OMB | FY1976 to FY2025 |
| Top income tax rate, and the maximum tax on earned income | Statistics of Income Historical Table 23 and its notes | IRS | 1976 to 2018 |
| Top income tax rate | CRS report RL34498 (December 2026) | CRS | 2019 to 2026 |
| Top rate on long-term capital gains | CRS report R47113 (2022), history of the tax | CRS | 1976 to 1990, 2013 to 2022 |
| Top rate on long-term capital gains, and the Treasury effective rate (check) | Taxes paid on capital gains, 1954 to 2014, and its notes | Treasury Office of Tax Analysis | 1991 to 2014 (rates), 1976 to 2014 (check) |
| Net investment income tax of 3.8% | Net investment income tax page; CRS report IF13231 (May 2026) | IRS, CRS | 2013 to 2026 |
| Short-term gains taxed as ordinary income, and the one-year holding period | Topic 409; CRS reports R47113 (2022) and 96-769 (2017) | IRS, CRS | 1976 to 2026 (Figure 3) |
| Rates that most people pay on long-term gains, and the income limits for each rate | Topic 409; net investment income tax page | IRS | 2025 (Figure 3 text) |
| The 2012 law that made the rates of 15% and lower permanent, except for very high incomes | CRS reports R47113 (2022) and 96-769 (2017) | CRS | 2013 to 2026 (Figure 3 text) |
| Medicare tax rates | Tax rate history (archived copy, 25 February 2025); Topic 751; Questions and answers for the Additional Medicare Tax | SSA, IRS | 1976 to 2026 |
| Medicare wage limit | Contribution and benefit base (archived copy, 25 February 2025) | SSA | 1976 to 1993 |
| Yearly real GDP growth (check) | FRED series A191RL1A225NBEA | BEA | 1976 to 2025 |

**Checked against the agencies' own data services**

| Value | FRED | Agency | Result |
|---|---|---|---|
| Private-sector jobs, November 2026 | 135,892 thousand | BLS application programming interface (API) | Same |
| Federal deficit, fiscal year (FY) 2026 | $1.992 trillion | Monthly Treasury Statement | Same |
| Gross federal debt, 30 September 2026 | Quarterly only | Treasury historical debt data: $40.17 trillion | Same as the report |

**Data traps**

- October 2025 has no unemployment or price values. Averages skip the missing month, so the 2025
  averages use 11 months.
- The top income tax rate series stops in 2018. Later rates come from a CRS report on tax brackets.
- No data series gives the top corporate tax rate for every year. The rates come from the documents
  listed under Method.
- Household income starts in 1984, weekly earnings in 1979, and wealth shares in 1989. Figure 8 starts
  in 1984 for this reason.
- The budget balance as a share of GDP ends with FY2025, so the budget bars in Figures 3, 4 and 5 end
  there.
- The IRS series gives a top income tax rate of 69.125% for 1981. Figure 3 and its data table show
  this value as published. A note to IRS Table 23 explains it: the 1981 rates are after a 1.25%
  tax credit, and 70% less 1.25% of 70% is 69.125%.
- Agencies revise recent values. The report shows the retrieval date.

For Figure 4:

- The OMB tables have a row for the transition quarter, July to September 1976, when the fiscal
  year moved to October. It is not a fiscal year, so the build skips it.
- OMB marks 2026 and later years as estimates. The receipts lines stop at FY2025.
- The OMB receipt shares divide by GDP for the fiscal year. The FRED budget balance (FYFSGDA188S)
  divides by GDP for the calendar year, so the two sources differ a little. For FY2025, FRED gives
  -5.75% and OMB Table 1.2 gives -5.9%. Figure 4 takes the budget balance from FRED, the same as
  Figure 3, and its caption states the difference.
- OMB's "social insurance and retirement receipts" include more than Social Security and Medicare
  taxes. They also include unemployment taxes, railroad retirement taxes and contributions to
  federal employee retirement. The figure calls the line "Payroll tax", and the caption lists the
  parts.
- Before 1994, the Medicare tax applied only to wages up to a limit: the Social Security limit to
  1990, then $125,000, $130,200 and $135,000 in 1991 to 1993. Wages above the limit paid no
  Medicare tax, so the Medicare part of the top rate on wages is zero to 1993.
- From 1972 to 1981, a maximum tax of 50% applied to earned income. The 70% top rate applied to
  other income. IRS Table 23 gives the 50% in a note, not in its rate column. Figure 4 uses 50% for
  wages in 1976 to 1981. Figure 3 keeps the top rate from the rate column.
- The Treasury table of taxes paid on capital gains has a column of maximum rates. Its notes define
  the maximum rate as "the effective rate applying to high-income taxpayers", and in many years it
  is higher than the statutory rate: for example, 39.875% in 1976 and 1977, and 25.102% in 2013 and
  2014. Figure 4 plots the statutory rate. The build uses the effective rate only as a check: it
  must be equal to or higher than the statutory rate in every year.
- The sources read for the report do not state the statutory rate on gains for 1976 and 1977 as one
  number. CRS report R47113 gives a 50% exclusion of gains and a top rate of 70%. The build
  calculates 0.5 times 70% = 35%, the same method that R47113 uses for 1978 ("0.4 times 0.7").
- The rate on gains changed during 1978, 1981, 1997 and 2003. In Figures 3 and 4, the line shows the
  rate at the end of the year. The crosshair and the data table show both rates. For 1981, the
  crosshair shows "28%, then 20%" and the data table shows "28 / 20".
- Real GDP growth for 2026 is not available (N/A), because 2026 has data for three quarters only.
- From the quarterly data, growth in 1993 rounds to 2.8%. BEA publishes 2.7%. Every other year
  matches BEA to one decimal place.
- No table gives the top rate on short-term gains. The tax law treats short-term gains as ordinary
  income, so the build takes the Figure 3 top income tax rate and adds the 3.8% net investment
  income tax from 2013: 43.4% in 2013 to 2017 and 40.8% from 2018. The build first checks that the
  Figure 3 income rates match IRS Table 23 and CRS report RL34498 in every year.
- A gain is short-term when the owner held the asset for one year or less (IRS Topic 409). CRS
  report 96-769 says that one year "has typically applied". The 1997 law set 18 months for the
  lowest rate, and a 1998 law moved it back to one year. Figure 3 does not show these changes in
  the holding period.
- In 1988 to 1990, the top income tax rate and both rates on gains were 28%, so three lines meet.
  Figure 3 labels this "All three 28%". In 2003 to 2012, the income, short-term and corporate rates
  were all 35%.
- CRS updated report RL34498 on 10 December 2026, with a new title that runs to 2027. Its passage
  on the seven tax rates since 2018 did not change. The source list now names that edition.
- IRS Topic 409 gives the income limits for one tax year. On 12 December 2026, it gave the limits
  for 2025, so the text gives the 2025 limits. The build reads each limit from the page and checks
  that the 15% band starts where the 0% band ends.
- The American Taxpayer Relief Act has 2012 in its name. The notes to the Treasury table give 2013
  as the first year of the 20% rate.

## Method

- **Terms.** Each term runs from the January when the president took office to the January when the
  term ended. The second Trump term runs to the latest month in the data, which is November 2026 for
  jobs.
- **Yearly rates.** The compound average yearly change between the first and last value.
- **Debt by term.** Debt held by the public, from the first quarter of a term to the first quarter
  after it ended (Table 2).
- **Jobs.** Private-sector jobs from the BLS payroll survey. Table 4 tests three start dates (1977,
  1981 and 1989) and two time lags (none and 12 months). A 12-month lag gives the first year of each
  term to the president before. The text also separates the pandemic losses and the recovery from new
  growth.
- **Box at the end of each policy period.** Each period ends with a box that gives the same
  measures for each president.
- **Tax rates in the boxes and in Figure 3.** The top income tax rate and the top corporate tax
  rate. The boxes give the rates in the year before the presidency and in its last year. Figure 3
  gives them for every year from 1976 to 2026. Figure 3 also gives the top rates on short-term and
  long-term capital gains. The long-term rate is the same series as Figure 4 (see the Figure 4 table
  below). A top rate is the rate on the highest band of taxable income. The build reads each rate
  from its source and checks the passage:

| Rate | Years | Source |
|---|---|---|
| Income | 1976 to 2018 | IRS series IITTRHB |
| Income | 2019 to 2026 | CRS report RL34498 (December 2026): seven rates since 2018, the highest 37% |
| Corporate | 1976 to 2002 | IRS Statistics of Income table of corporate tax rates, 1909 to 2002 |
| Corporate | 2003 to 2017 | IRS instructions for Form 1120, one edition for each year (for 2003 to 2006, the instructions for Forms 1120 and 1120-A): 35% on income over $18,333,333 |
| Corporate | 2018 to 2026 | CRS report IN12690 (May 2026): the 2017 law "permanently lowered the corporate income tax rate to 21%" |
| Short-term capital gains | 1976 to 2026 | IRS Topic 409 and CRS report R47113: taxed as ordinary income. The income rate above, plus the 3.8% net investment income tax from 2013 (IRS page on that tax) |

- **Jobs in the boxes.** The change in private-sector jobs, the average yearly rate, and the rank of
  that rate among the eight completed presidencies from Carter to Biden. The two Trump terms count
  separately. The second Trump term is not complete, so its box gives the count to the latest month
  but no rank. The boxes for 2017 to 2021 and 2021 to 2025 also state the effect of the pandemic on
  the count. Every value in the boxes matches the Figure 7 data table.
- **Wealth in the boxes.** The shares of household net worth held by the wealthiest 1% and the
  bottom 50%, from the Federal Reserve Distributional Financial Accounts (FRED series WFRBST01134
  and WFRBSB50215). The values are for the quarter when the presidency started and the quarter when
  it ended, the same method as the debt table. The second Trump term uses the latest quarter, the
  second quarter of 2026. The data start in the third quarter of 1989. For this reason, the Carter
  and Reagan boxes have no wealth shares, and the G. H. W. Bush box starts in 1989.
- **Figure 3.** Two panels on one time scale: the top tax rates above, and the budget balance as a
  percentage of GDP below. The two measures have different units, so the figure does not put them
  on two y-axes of one plot. The rates are step lines, because each rate holds for a whole year. The
  budget balance is one bar for each fiscal year. Shaded bands are recessions, and one crosshair
  shows all five values for a year. The text under the figure states that it shows timing, not
  cause. The two capital gains lines were added on 12 December 2026. The build first redrew the
  income and corporate lines from the Figure 3 data table and checked that they match the page
  exactly. The new lines thus use the same scale. The short-term line follows the income line to
  2012, and the build draws it over the income line, so both stay visible. The text after the
  figure gives the rates that most people pay on long-term gains, with the 2025 income limits for
  each rate, from IRS Topic 409 and the IRS page on the net investment income tax. It also compares
  the long-term rate with the corporate rate. Before it writes that sentence, the build checks the
  comparison in every year, with both parts of a split year.
- **Figure 4.** Three panels on one time scale, with the same year positions as Figure 3. No panel
  has two y-axes.
  - Panel A gives two top federal tax rates as step lines. The rate on wages is the top income tax
    rate plus the Medicare tax on top wages, both the worker's share and the employer's share: 0%
    to 1993, 2.9% from 1994, and 3.8% from 2013. For 1976 to 1981 it uses the 50% maximum tax on
    earned income. The rate on long-term capital gains is the statutory top rate, plus the 3.8% net
    investment income tax from 2013.
  - Panel B gives tax receipts and the budget balance as percentages of GDP, on one axis. Payroll
    tax receipts (labor) and corporate income tax receipts (capital) are lines. Individual income
    tax receipts are a third line, labeled "mixed", because that tax applies to wages and to
    capital income. The budget balance is one bar for each fiscal year.
  - Panel C gives real GDP growth by year as bars, with shaded bands for recessions. Growth is the
    average real GDP of a year compared with the year before, the method that BEA uses.
  - One crosshair shows all seven values for a year. One paragraph describes timing only and ends
    "The figure shows timing, not cause." A callout under the figure states the limits: receipts
    do not split cleanly into labor and capital, and top rates are not the rates that most people
    pay.

| Figure 4 rate | Years | Source |
|---|---|---|
| Wages: income tax part | 1976 to 1981 | IRS Table 23, note on the 50% maximum tax on earned income |
| Wages: income tax part | 1982 to 2026 | The top income tax rates in the table above |
| Wages: Medicare part | 1976 to 1993 | SSA contribution and benefit base: a wage limit applied, so 0% on top wages |
| Wages: Medicare part | 1994 to 2026 | SSA tax rate history and IRS Topic 751: 1.45% each from the worker and the employer; IRS questions and answers: an additional 0.9% from 2013, with no employer share |
| Capital gains | 1976 to 1977 | CRS report R47113: a 50% exclusion; 0.5 times the 70% top rate is 35% |
| Capital gains | 1978 to 1990 | CRS report R47113: 28% (0.4 times 0.7) after a change during 1978, 20% (0.4 times 0.5) after a change during 1981, and 28% from 1987 |
| Capital gains | 1991 to 2014 | Treasury Office of Tax Analysis table notes: 28% from 1991, 20% from May 1997, 15% from May 2003, and 20% from 2013 |
| Capital gains | 2013 to 2026 | IRS page on the net investment income tax (3.8% from 1 January 2013); CRS reports R47113 and IF13231: 23.8% in total |

- **Figure 9.** Two panels on one time scale: the share of net worth held by the wealthiest 1%
  above, and the share held by the bottom 50% below. The top 1% share is near 30% and the bottom
  50% share is under 5%. On one scale, the bottom 50% line would be almost flat. Each panel has its
  own scale, both start at zero, and the caption says that the scales differ. Each value is placed
  at the end of its quarter. Dashed vertical lines mark each change of president, with the name and
  party letter above. Dots mark the quarters that the policy period boxes use.
- **Tax laws.** Table 3 comes from the Treasury Office of Tax Analysis tables. It lists every law from
  1978 to 2010 whose average yearly effect in its first four years was 0.35% of GDP or more, as an
  increase or a cut.
- **Financial terms.** Each definition gives a short meaning and, where it helps, how the report
  uses the term. Each one cites its government source. The last group, "How this report
  calculates", explains median, average yearly rate, percentage point and the 1984 = 100 index. These
  are the report's own methods, so that group has no citations.
- **Citations.** When two or more citations sit side by side, the build puts them in number order.
- **Party marking.** The letters D (Democratic) and R (Republican), and the style of each bar: solid
  for Democratic presidents, outlined for Republican presidents. The charts do not use red and blue.
  Red is kept for warnings.
- **Numbers.** Python scripts download the data, calculate every figure from it, draw the charts as
  inline Scalable Vector Graphics (SVG), and put the numbers into the text. The scripts also read the
  tax rates in the period boxes, Figure 3 and Figure 4 from their source documents. Other numbers from
  documents, such as vote counts, are typed into the text with a citation. The build stops if a
  source in the list is not cited in the text.
- **Chart colors.** Lines use three chart colors: violet, teal and gold. Each mode has its own
  values, chosen with a palette checker (see How it was checked). Each line also has its own style
  (solid, dashed or dotted) and a direct label, so no line depends on color alone. In Figure 3, gold
  marks the two rates on capital gains: a dash-dot line for short-term gains and a dotted line for
  long-term gains. Their patterns and direct labels tell them apart. In Figure 4, the line style
  marks the type of income in panels A and B: solid violet for labor, dashed teal for capital, and
  dotted gold for mixed. Gold is a line in both figures, so their bars use a fourth color, a gray
  violet. Before 12 December 2026, the Figure 3 bars were gold. The bars in Figures 5 and 7 use the
  report's violet accent.

| Line or bar | Light mode | Dark mode |
|---|---|---|
| First line (solid) | `#6840A6` violet | `#9887ef` violet |
| Second line (dashed) | `#00876c` teal | `#00a888` teal |
| Third line (dotted) | `#a87400` gold | `#d28e05` gold |
| Short-term gains in Figure 3 (dash-dot) | `#a87400` gold | `#d28e05` gold |
| Bars in Figures 3 and 4 | `#8e80b6` gray violet | `#63649d` gray violet |

## Writing rules

Simplified Technical English (STE) is a controlled form of English. It is defined in the ASD-STE100
specification of the Aerospace, Security and Defence Industries Association of Europe (ASD). The
report follows its writing rules:

- Descriptive sentences of 25 words or fewer
- Active voice and simple tenses
- One term for each idea, defined before first use
- Paragraphs of six sentences or fewer

The report does not limit its words to the STE dictionary. Economic terms such as "median",
"productivity" and "fiscal year" stay, and the report defines each one in its financial terms
section. That is the part of the text that is not strict STE.

A script checks the report text. It leaves out charts, tables, data tables and the source list.

| Measure | Result |
|---|---|
| Sentences checked | 472 |
| Sentences over 25 words | 0 |
| Probable passive voice | 0 |
| Average sentence length | 11.8 words |
| Paragraphs over six sentences | 0 |

The script does not treat the periods in initials, such as G. H. W. Bush, as the ends of sentences.
It also lists causal words such as "caused" and "because" for a manual check. Seven sentences
use them, and each was read again by hand. Four of them use "due" or "since" for money owed or for
a time, not for a cause.

The 79 sentences added on 12 December 2026, for Figure 4 and for the capital gains rates in Figure
3, average 14.5 words. The checker counts the text in captions and callouts for these new sentences.
None is over 25 words, and none uses a causal word. A broader passive-voice test also looks for
"not" and irregular verbs. It finds no passive voice in the new sentences. On the whole page, it
finds four older sentences: "jobs that were lost" (twice), "were read as abstracts" and "are not
included".

The passive-voice test matches word patterns. It does not parse grammar. These results approximate
STE. They are not a certified ASD-STE100 review.

## How it was checked

| Check | Result |
|---|---|
| Numbers | On 9 December 2026, after the first revision, the scripts ran again in a separate folder with freshly downloaded data. The new page was identical to the current page, byte for byte. On 12 December 2026, the scripts for Figure 4 and for the Figure 3 capital gains lines did the same after each change that day, with the same result. |
| Agency data | Jobs, the deficit and the debt match the agencies' own data services (see Data). |
| Figure 4 data | OMB Table 2.1 dollars divided by GDP for each fiscal year (OMB Table 1.2) agree with the Table 2.3 shares to within 0.05 points, and the Table 2.1 parts add up to the total. The budget balance matches the Figure 3 data table in all 51 years, and the recession bands match Figure 3. Growth matches the BEA yearly rate to within 0.1 point. The Treasury effective rate on gains is equal to or higher than the statutory rate in every year. The Figure 3 income rates match IRS Table 23 and CRS report RL34498 in every year, so the short-term rate starts from the same values. The long-term rate is lower than the corporate rate in every year to 2017, and higher from 2018, as the text says. |
| Cited findings | Each finding was matched to the passage read in its source. For Figures 3 and 4, the build checks 47 passages in the source documents. |
| Balance | The same dates, measures and tests for both parties. A scan for causal words, each checked by hand. |
| Links | Every source and data link opens. Publisher and FRED sites block fast automated checks, so the links were tested again one at a time. On 12 December 2026, a script opened all 114 external links one at a time: 96 opened at once, and two UNT archive pages opened on a second try. The 16 digital object identifier (DOI) links return "forbidden" (403) from the publishers to automated checks. The doi.org handle service confirms that each DOI is registered and leads to its journal page. Every link inside the page leads to a target on the page. |
| Chart colors | A palette checker tested the three chart colors on the chart background in both modes: lightness, color strength, separation for common types of color blindness, separation for normal vision, and contrast. Every pair passes in both modes. The bar color of Figures 3 and 4 has a contrast of 3.0 to 1 on the chart background in both modes, and the checker finds it well apart from each line color, for normal vision and for common types of color blindness. |
| House rules | No em dashes, nothing loaded from other websites, system fonts, every abbreviation defined, and the MIT License in the footer |
| Display | Viewed in Chrome in light mode, dark mode and at a phone width of 390 pixels. The crosshairs were tested on 2009 in Figures 3 and 4, on 1981 in Figure 3 (a year with two rates on long-term gains), on 2015 in Figure 3 (when the short-term and income rates differ), and on the fourth quarter of 2010 in Figure 9. The data tables of Figures 3 and 4 were also viewed open. |

## What the checks changed

| Change | Why |
|---|---|
| The debt table starts with Carter, not 1993 | So that every term from 1977 is treated the same way. The text now also covers the rise in debt from 1981 to 1993. |
| A sentence about income data was rewritten | It said that researchers agree on how to adjust tax data. The two cited studies make different adjustments and get different results, and the text now says so. |
| One paper on 1980s monetary policy was dropped | Its abstract could not be opened. Romer and Romer (2004) supports the section on Federal Reserve policy instead. |
| Table titles moved out of their scroll boxes | On phones, the scroll box cut the titles off. |
| The first column of the tax table wraps | The table was wider than a phone screen. |
| The corporate rates for 2003 to 2017 come from the IRS instructions for each year | Figure 3 needs a rate for every year. Before, the report used only the 2008 and 2016 editions. |
| Figure 9 has dashed lines, not shaded bands, for each presidency | Since 1989, every change of president was also a change of party. Shaded bands for every second term would shade only the Republican terms, which would mark party by color. |
| Citations side by side are in number order | The financial terms section first showed some in the order they were typed, such as [57] [26] [15]. |
| The chart lines changed from violet, dark green and gray to violet, teal and gold | The first colors failed the palette checker in both modes. The gray and green were too hard to tell apart, and the green looked washed out. Gold replaced an orange that also passed, because the orange looked too much like the red that the site keeps for warnings. |
| Figure 4 has no label on its largest surplus, and the payroll label sits at the right end of its line | In panel B, a "+2.3%" label on the 2000 bar sat on the corporate tax line. At the left end, the payroll label was close to two lines and could be read as either one. |
| Some new sentences for Figure 4 were made shorter | The checker found sentences over 25 words in the first draft. |
| In Figure 3, the "Long-term gains 23.8%" label sits at the 2013 step, not at the right end | At the right end, the label would cross the corporate line where it drops in 2018. |
| In Figure 3, "Corporate 21%" moved below its line | From 2018, the capital gains line runs just above the corporate line. |
| In Figure 3, "Corporate 48%" stayed where it was | A test moved it closer to its line, and on a phone the corporate line ran through the text. |
| In Figure 3, "Income 37%" moved below its line | From 2013, the short-term line runs just above the income line. |
| In Figure 3, "Both 35%" and "Both 28%" became "All three" | The short-term line meets the other lines there too. |
| The abbreviation list now includes N/A (not available) | The data tables of Figures 3 and 4 use it, and the list did not define it. |
| The download script tries each file again after a server error | The UNT archive returned a server error for one SSA page during the second download. The build stopped because a passage was missing, as designed, and the page was not changed. |

## Revisions

The first version had six charts, 52 sources and no boxes at the end of the policy periods. On 9
December 2026, these changes followed review of that version:

| Change | What it added |
|---|---|
| Chart colors | Violet, teal and gold lines, after a palette check (see What the checks changed). |
| Period boxes | The same box at the end of each policy period for each president: the top income and corporate tax rates, and private-sector jobs with a rank. The boxes make the periods easy to compare. |
| Financial terms | A section that defines 32 terms for readers who are new to the topic, and a fifth source group with 10 government glossaries and guides. |
| Figure 3 | The top tax rates and the budget balance on one time scale, in The 50-year record. The old Figures 3 to 6 became Figures 4 to 7 (now Figures 5 to 8). |
| Wealth | The net worth shares of the wealthiest 1% and the bottom 50% in each period box, Figure 8 (now Figure 9) by presidency, and a headline number and a finding in the Summary. |

On 12 December 2026, a second revision added a figure on taxes on labor income and capital income,
the rates on short-term and long-term capital gains in Figure 3, and text on the rates that most
people pay:

| Change | What it added |
|---|---|
| Figure 4 | Taxes on labor income and capital income, the budget balance and real GDP growth, in three panels on one time scale, after Figure 3 in The 50-year record. The old Figures 4 to 8 became Figures 5 to 9, and every reference to them changed. |
| Figure 3 | The top rates on short-term capital gains (a gold dash-dot line) and on long-term capital gains (a gold dotted line, the same series as Figure 4), with columns in the data table, values in the crosshair, and a paragraph on each rate. The budget bars changed from gold to gray violet, because gold is now a line. The caption became two paragraphs, and it states that most people pay lower rates, such as 15% or less on long-term gains. |
| Text | A section, "Taxes on capital income and labor income", with one paragraph on timing only, and a callout on the limits of the figure. After Figure 3, two paragraphs on the rates that most people pay on long-term gains, with the 2025 income limits for each rate, and a sentence that compares the long-term rate with the corporate rate. |
| Financial terms | Labor income, capital income, payroll tax and capital gains tax, each with a government source. The capital gains tax term defines short-term and long-term gains. The section now has 36 terms. |
| Sources | Seven new sources: OMB Historical Tables 2.1 and 2.3, the Treasury table of taxes paid on capital gains, the archived SSA tax rate pages, and four CRS reports. The IRS Table 23 entry, the BEA glossary entry and the IRS entry gained links. The CRS report on tax brackets now names its December 2026 edition. The list now has 69 sources. |
| Limits | A limit on taxes on labor and capital, and the retrieval date of the Figure 4 data and the Figure 3 capital gains rates. |
| Abbreviations | N/A (not available), which the data tables of Figures 3 and 4 use. |

## Limits

- Values are from 8 December 2026, and a fresh download on 9 December 2026 matched them. The
  Figure 4 values and the Figure 3 capital gains rates are from 12 December 2026. Agencies revise
  their data.
- Most journal articles were read as abstracts. An abstract gives the main result, but not every
  condition and test.
- No source in the list measures how much the pandemic relief laws added to inflation.
- Housing, health, regional differences, and differences by race and gender are not covered.
- The wealth data start in 1989, so the wealth measures do not cover the Carter and Reagan
  presidencies.
- Top tax rates do not show surtaxes, minimum taxes or deductions. Some middle bands of corporate
  income had a higher rate than the top band. For example, the 2016 rate was 39% on income from
  $100,000 to $335,000.
- The individual income tax applies to wages and to capital income, so its receipts do not split
  cleanly into taxes on labor and taxes on capital. Figure 4 shows them as a separate line, labeled
  "mixed".
- Top rates are not the rates that most people pay. A top rate applies only to the highest band of
  income. The rates on gains in Figures 3 and 4 are statutory rates. They leave out the minimum tax
  of 1969 to 1978, limits on deductions and special rates, such as the rates on collectibles.
- The holding period that separates short-term and long-term gains was not one year in every year.
  Figure 3 gives the top rate for each type of gain, not the holding period.
- The income limits for the rates on long-term gains are for 2025, the latest year on IRS Topic 409
  on 12 December 2026. The limits for other years can differ.
- The payroll tax line in Figure 4 also includes unemployment taxes, railroad retirement taxes and
  contributions to federal employee retirement, because the OMB tables group them together.
- The build scripts ran in a temporary folder and are not in this repository. The prompt below
  recreates the page.

## How the page works

- The theme button switches between light and dark mode. On a first visit, the page follows your
  device setting. Your choice is saved in your own browser.
- **Figures 1 to 6, 8 and 9:** move the pointer over a chart to see the values for one date. With a
  keyboard, tab to a chart, move along it with the left and right arrow keys, and press Escape to hide
  the values.
- **Figure 7** prints the value on every bar.
- Each figure has a "Show the data table" control.
- On phones, charts and wide tables scroll sideways.
- The page loads nothing from other websites. The only thing it saves is your light or dark setting.

## Regenerate this page

```text
Build a self-contained HTML report, "Fifty Years of U.S. Economic Policy", on the U.S. economy from
1976 to 2026 and what research says about the role of policy. Inline all CSS, JavaScript and SVG
charts. Use system fonts only, no CDN links, no trackers, and no network requests. Use the Royal
violet palette with light and dark mode, saved in localStorage under "theme". No em dashes. Spell out
every abbreviation on first use and list them all at the end. MIT License in the footer.

LANGUAGE
- Follow Simplified Technical English (ASD-STE100) writing rules in about 80% of the text:
  descriptive sentences of 25 words or fewer, active voice, simple tenses, one term per idea, and
  paragraphs of six sentences or fewer. Keep economic terms and define each one.
- Write a script that measures sentence length and flags probable passive voice and causal words.
  Report the results.

NEUTRALITY
- Apply the same dates, measures and tests to presidents of both parties.
- Use "during" and "under" only for timing. State a cause only when a cited source gives evidence.
- Mark party with letters (D, R) and solid or outlined bars, not red and blue. Keep red for warnings.

DATA
- Download from FRED as CSV with curl: USPRIV, PAYEMS, UNRATE, CPIAUCSL, OPHNFB, LES1252881600Q,
  GDPC1, A939RX0Q048SBEA, FYFSD, FYFSGDA188S, FYGFGDQ188S, GFDEBTN, GFDEGDQ188S, MEHOINUSA672N,
  WFRBST01134, WFRBSB50215, USREC, IITTRHB.
- Check the latest private jobs value against the BLS API, and the latest deficit and debt against
  the Treasury Fiscal Data API.
- Skip missing months in averages. Show the retrieval date.
- Calculate every number from data with a script.
- Top income tax rates: the IRS series to 2018, then CRS report RL34498. Top corporate tax rates:
  the IRS Statistics of Income table to 2002, the IRS Form 1120 instructions for each year from 2003
  to 2017, then CRS report IN12690. Read each rate from its source document and check the passage
  in the build.
- Receipts by source as percentages of GDP: OMB Historical Table 2.3 for the values, and Tables 2.1
  and 1.2 as a check. Skip the 1976 transition quarter, and stop at the last actual year, because
  later years are estimates. Payroll tax receipts are "social insurance and retirement receipts".
- Real GDP growth by year: the yearly average of GDPC1 over the year before. Check it against the
  BEA yearly rate (FRED series A191RL1A225NBEA).
- Top rate on wages: the top income tax rate plus the Medicare tax on top wages, both the worker's
  and the employer's shares (2.9% from 1994, 3.8% from 2013). Before 1994, a wage limit applied,
  so the Medicare part is zero. For 1976 to 1981, use the 50% maximum tax on earned income from the
  IRS Statistics of Income Historical Table 23 notes. Medicare rates and limits: the SSA tax rate
  history and contribution and benefit base (archived copies), IRS Topic 751, and the IRS questions
  and answers for the Additional Medicare Tax.
- Top rate on long-term capital gains: the statutory rate in every year, from CRS report R47113 to
  1990, the notes to the Treasury Office of Tax Analysis table of taxes paid on capital gains from
  1991, plus the 3.8% net investment income tax from 2013 (IRS page, CRS reports R47113 and
  IF13231). Use the Treasury effective rate only as a check. In a year with a change, plot the rate
  at the end of the year and show both rates in the crosshair and the data table.
- Top rate on short-term capital gains (Figure 3 only): the top income tax rate, plus the 3.8% net
  investment income tax from 2013. IRS Topic 409 and CRS report R47113 state that short-term gains
  are taxed as ordinary income.
- Rates that most people pay on long-term gains: read the income limits for the 0%, 15% and 20%
  rates for the latest tax year from IRS Topic 409, and the limits for the net investment income
  tax from the IRS page on that tax. Check each passage in the build.

SECTIONS
1. Summary: five headline numbers and about seven findings. Include the net worth share of the
   wealthiest 1% as a headline number, and a finding on the shares of the top 1% and bottom 50%.
2. How to read this report: terms, a link to the financial terms section, and why timing does not
   prove cause.
3. The 50-year record: real output per person with recession bands; inflation and unemployment; a
   table of growth and unemployment by period; a figure with two panels on one time scale, the top
   income and corporate tax rates and the top rates on short-term and long-term capital gains (step
   lines) above the budget balance as a share of GDP (bars). After that figure, state that most
   people pay 15% or less on long-term gains, give the income limits for each rate, and compare the
   long-term rate with the corporate rate.
   Then a figure on taxes on capital income and labor income, with three panels on one time scale:
   (A) the top federal tax rates on wages and on long-term capital gains (step lines); (B) payroll,
   corporate income and individual income tax receipts as a share of GDP (lines labeled labor,
   capital and mixed) over the budget balance (bars), on one axis; (C) real GDP growth by year
   (bars) with recession bands. Use one line style for each type of income in panels A and B.
   Under the second figure, write one paragraph on timing only. For both figures, state that they
   show timing, not cause. State that individual income tax receipts do not split cleanly into
   labor and capital, and that top rates are not the rates that most people pay.
4. Policy periods: Carter; Reagan and G. H. W. Bush; Clinton; G. W. Bush; Obama; Trump first term;
   Biden; Trump second term. For each: main laws, measured results, outside events. End each
   period with the same box for each president: the top income and corporate tax rates in the year
   before the presidency and in its last year, the change in private-sector jobs, the average yearly
   rate, and the rank among the completed presidencies. Do not rank an incomplete term. In
   the 2017 to 2021 and 2021 to 2025 boxes, state the effect of the pandemic on the count. Also
   give the net worth shares of the wealthiest 1% and the bottom 50% in the quarter when the
   presidency started and the quarter when it ended, for example: "The wealthiest 1% of households
   held 24.0% of net worth in early 1993 and 26.0% in early 2001. The share of the bottom 50%
   decreased from 3.8% to 3.2%." Say when a term has no wealth data.
5. The federal budget: deficit and debt as a share of GDP, debt by presidential term, the sources of
   the change from surplus to deficit after 2001 (CRS report RS22550), and the largest tax laws from
   the Treasury Office of Tax Analysis tables.
6. Jobs by presidential term: private-sector jobs by term (change and yearly rate), totals by party,
   and a table that varies the start date (1977, 1981, 1989) and the lag (none, 12 months). Separate
   pandemic losses and recovery from new growth.
7. Who received the gains: productivity, median household income and median weekly earnings indexed
   to 1984 = 100; wealth shares of the top 1% and bottom 50%, with a figure of both shares by
   presidency (two panels on one time scale, each from zero, a dashed line at each change of
   president, and no shading by party); the inequality debate between Piketty, Saez and Zucman and
   Auten and Splinter.
8. What research says about cause: a table of question, finding and limit from peer-reviewed studies
   on presidents and growth, tax changes, tax cuts by income group, tax cuts for the rich, the 2017
   business tax cuts, tariffs, the mortgage crisis, and pandemic-era inflation.
9. Financial terms explained: define every financial term in the report for a reader new to the
   topic, in groups (output and growth; prices, jobs and income; federal budget and debt; taxes;
   money and finance; how this report calculates). Include labor income, capital income, payroll
   tax, capital gain and capital gains tax. Write each definition in your own words in STE and cite
   a government glossary or guide page for it.
10. Limits; sources in five groups (government data; government reports and records;
    peer-reviewed research; commissioned articles and other analysis; definitions); abbreviations.

CHARTS
- Nine charts. Never two y-axes on one plot: measures with different units go in separate panels
  on one time scale. Thin lines, a legend plus direct labels, and line styles or bar fills so that
  identity never depends on color. A hover crosshair with keyboard support, and a data table under
  each chart. Charts scroll sideways on phones.
- Line colors: violet, teal and gold, with separate values for light and dark mode. Test them with
  a palette checker against the chart background in both modes, all pairs, before you publish.
  When gold is a line in a figure, draw its bars in a fourth color, a gray violet, and test that
  color against the background and each line color. In Figure 3, draw both capital gains rates in
  gold, short-term as dash-dot and long-term as dotted.

SOURCES
- Government data and peer-reviewed research first. Open every source before citing it. Cut
  statements that no source confirms. Never cite Wikipedia. Where researchers disagree, cite both
  sides. Use archived copies where agency sites block access. Test every link.
```

## Abbreviations

API: application programming interface · ASD: Aerospace, Security and Defence Industries Association
of Europe · BEA: Bureau of Economic Analysis · BLS: Bureau of Labor Statistics · CBO: Congressional
Budget Office · CDN: content delivery network · CFPB: Consumer Financial Protection Bureau · CRS:
Congressional Research Service · CSS: Cascading Style Sheets · CSV: comma-separated values · D:
Democratic · DOI: digital object identifier · FRED: Federal Reserve Economic Data · FY: fiscal year ·
GDP: gross domestic product · HTML: HyperText Markup Language · IRS: Internal Revenue Service · ITA:
International Trade Administration · MIT: Massachusetts Institute of Technology · N/A: not
available · NBER: National Bureau of Economic Research · NPR: National Public Radio · OMB: Office of
Management and Budget · Q: quarter of a calendar year · R: Republican · SEC: Securities and Exchange
Commission · SSA: Social Security Administration · STE: Simplified Technical English · SVG: Scalable
Vector Graphics · U.S.: United States · UNT: University of North Texas

## File map

| File | Purpose |
|---|---|
| `index.html` | The report |
| `US-Economic-Policy-50-Explained.md` | This document |

Released under the [MIT License](https://github.com/kasey6801/Infographics/blob/main/LICENSE).

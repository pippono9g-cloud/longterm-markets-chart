# Stocks, Bonds & Cash Over the Long Run

Interactive historical chart with monthly data through November 2026.

Live: https://pippono9g-cloud.github.io/longterm-markets-chart/

## Explore events

- Choose any combination of categories; matching uses OR across explicit tags.
- Search within the visible period, independently of category selection. Zoom out or Reset view to search a wider period.
- Select all and Clear remain separate controls. Major events limits results to editorial tiers 1–2.
- Matches in the visible period appear in a chronological list that updates during mouse-wheel zoom, pinch and pan. Select a row or chart annotation to read a Thai event summary, scoped references when available, and related events. Focus the chart on that period from the detail card.
- A dark ring identifies the event being viewed; selection survives chart redraws.
- Mouse-wheel and two-finger pinch zoom update the visible-period count while moving, not only on release.
- Chart labels are limited by available width; narrow screens use the event list instead.
- Use time-frame buttons, + / −, or mouse wheel to zoom. Drag to pan; Reset view restores full history.
- Both % and dollar values rebase at the beginning of the visible period; the summary displays that baseline.

## Series picker and calendar years

- Tick boxes above the chart choose which of the four series are drawn (all ticked by default; at least one stays) and whether Calendar year is shown. The choice is not remembered after a reload.
- Calendar year returns sit under the chart, one bar chart per ticked series, all on one Y scale. A year runs December to December of the same series as the main chart; the current year runs to the latest month (lighter bar). Stocks and gold therefore compare monthly averages, not year-end closes.
- They follow the visible period. Clicking a year shows that year in the main chart and keeps the calendar's years; clicking it again goes back, and any other zoom or time-frame change drops the selection.
- The Hide / Show Calendar bar button beside the heading and the Calendar year tick box are one setting; hidden keeps the heading and the button.
- The bars' plot area uses the main chart's left and right margins, so the two time axes line up (narrow screens keep at least 40px for the Y labels).

## Data and interpretation

The single self-contained `index.html` embeds `events.json` and `series.json`.
Event rows are `[decimalYear, label, displayDate, type, icon, importance, metadata]`.
Metadata contains a stable `id`, explicit `groups` (first tag is primary), `summaryTh`, `summaryBasis`, and scoped `sources`. Some entries also have event-specific `contextTh`, displayed within the same summary.
Categories do not depend on icon selection or title matching. Keep embedded and external data synchronized.

Dates and importance are editorial. Thai summaries are editorial explanations of the existing index. Linked references support only their stated scope; entries without references have not received individual source verification.

The 1988 recovery card adds Federal Reserve economic context; its title avoids an unverified claim that most losses were recovered. Fannie/Freddie conservatorship is corrected from July to September 2008 using FHFA.
Annotations provide context, not proof of causation. Existing historical return inputs are unchanged.
Stocks use the S&P 500 monthly average of daily closes, excluding dividends; cash compounds 3-month Treasury-bill rates; gold is the XAU/USD monthly average (row index 5, official ~$35 peg before 1968, price return only).
Bonds use AGG total returns from 2003, VBMFX for 1987–2003, and a yield model before that.
These series are not on an identical income basis. See the chart footnote for methodology.

## Weekly refresh

The Codex weekly task checks for a complete new calendar month every Monday at 10:00
Asia/Bangkok. It updates performance only after all inputs are available: the S&P 500
monthly average from FRED, XAU/USD monthly average (World Gold Council/LBMA), TB3MS and GS10 monthly rates from FRED, and AGG monthly
total return from a consistent pair of month-end prices plus iShares distributions
(or verified adjusted close data). It does not append a partial current month.
Update `series.json`, then replace the embedded `series-data` JSON in `index.html`
with the same rows and update visible through-date/source wording. Leave `events.json`
and its embedded copy untouched unless a significant new event has been verified and
sourced separately. Run `pnpm test`, commit and push this deployment repository, then
confirm the public page serves the new data; the Fund Hub embeds that page in an iframe.
If any input is missing or inconsistent, retain the previous published month and report
the blocker rather than inventing a return.

September 2026 inputs: S&P 500 monthly average 7,669.41; FRED TB3MS 3.94% and GS10
4.99%; AGG month-end closes $97.41 (Aug 31) and $94.54 (Sep 30), with the issuer's
$0.337062 Sep 1 distribution. The AGG factor `(94.54 + 0.337062) / 97.41` rounds to
0.973997. Sources: [FRED S&P monthly average](https://fred.stlouisfed.org/graph/?g=1CZKn),
[TB3MS](https://fred.stlouisfed.org/series/TB3MS),
[GS10](https://fred.stlouisfed.org/series/GS10),
[iShares distribution](https://www.ishares.com/us/products/239458/ishares-core-us-aggregate-bond-etf?periodCd=m),
and [AGG historical closes](https://www.financecharts.com/etfs/AGG/summary/price).

## Validation

Run `pnpm install` then `pnpm test` for DOM-based interaction and data consistency checks.
These checks do not replace visual browser or real-device testing.

## October 2026 refresh (verified 9 November 2026)

- S&P 500 monthly average: **7,726.69**, [FRED](https://fred.stlouisfed.org/graph/?g=1CZKn).
- TB3MS: **4.05%**, [FRED](https://fred.stlouisfed.org/series/TB3MS); GS10: **5.13%**, [FRED](https://fred.stlouisfed.org/series/GS10).
- AGG adjusted closes: **93.87** on September 30 and **96.02** on October 30 (last trading day). Factor `96.02 / 93.87 = 1.022904` after rounding to six decimals. Both endpoints verified against [Stock Analysis](https://stockanalysis.com/etf/agg/history/) and [FinancialContent](https://www.financialcontent.com/quote/NY:AGG/historical), accessed November 9. These are dividend-adjusted prices; no distribution is added again. Published prices have cent precision.
- Gold monthly average: **$4,105/troy oz**, [World Bank November 2026 Pink Sheet, page 2](https://thedocs.worldbank.org/en/doc/74e8be41ceb20fa0da750cda2f6b9e4e-0050012026/related/CMO-Pink-Sheet-November-2026.pdf). This primary-source fallback is explicitly disclosed because the World Gold Council workbook returned HTTP 403. Historical rows are unchanged.
- No incomplete November data or new events added. The former sibling `/Users/pippono/dev/longterm-stock-bond-cash` is absent on this machine, so synchronization was limited to this canonical deployment repository.

## November 2026 refresh (verified 5 December 2026)

- S&P 500 monthly average: **7,390.20**, the mean of the 20 November daily closes in FRED [SP500](https://fred.stlouisfed.org/series/SP500) (the same calculation reproduces the September and October rows).
- TB3MS: **4.12%**, [FRED](https://fred.stlouisfed.org/series/TB3MS); GS10: **4.97%**, [FRED](https://fred.stlouisfed.org/series/GS10).
- AGG: closes **96.36** on October 30 and **96.20** on November 30, with the **$0.34238** distribution (ex-date November 2). Factor `(96.20 + 0.34238) / 96.36 = 1.001893` after rounding to six decimals. Closes verified against [Stock Analysis](https://stockanalysis.com/etf/agg/history/) and [FinancialContent](https://www.financialcontent.com/quote/NY:AGG/historical); distribution from [Stock Analysis](https://stockanalysis.com/etf/agg/dividend/) only. The two sites' dividend-adjusted closes use different adjustment dates; their monthly factors (1.001875 to 1.001881) agree with this one within 0.002 percentage points.
- Gold monthly average: **$3,821/troy oz**, [World Bank monthly prices, December 2026 release](https://thedocs.worldbank.org/en/doc/74e8be41ceb20fa0da750cda2f6b9e4e-0050012026/related/CMO-Historical-Data-Monthly.xlsx) (the same file gives 4,105 for October and 4,319 for September, matching the existing rows). The World Gold Council workbook was not retried this month.
- No incomplete December data or new events added.

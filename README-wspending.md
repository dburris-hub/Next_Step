# D1 Women's Soccer Program Spending (wspending.html)

Companion to `wfinder.html` (Program Finder) and `wtracker.html` (Transfer Tracker), and the women's counterpart to `mspending.html`. Same design, structure, data format and features as the men's page.

## Files

```
wspending.html              the page (nav links: wfinder.html, wtracker.html, mspending.html)
wspending-data/
  programs.js               120 programs, 16 conferences; names and conferences match wfinder/wtracker
  cpi.js                    CPI-U by July–June year (same table as the men's page)
  men-spp.js                men's soccer total expenses and players, per year, for schools on both pages
  eada-2015-16.js … eada-2024-25.js   one file per EADA year, keyed by unitid
```

Put `wspending.html` and the `wspending-data/` folder in the same folder as the other pages. The page needs no server code. GitHub Pages serves it as is.

## Data

**EADA (all ten years).** Downloaded from ope.ed.gov/athletics in Chrome and parsed in the page (`Schools.xlsx` for the women's soccer line, `InstLevel.xlsx` for all-women's-team totals). Row = `[cls,p,op,rv,x,hc,ac,aid,rec,hcs,acs,um,mx]`:

| field | column |
|---|---|
| p, op, rv, x | PARTIC_WOMEN, OPEXPPERTEAM_WOMEN, REV_WOMEN, EXP_WOMEN (soccer line) |
| hc, ac | WOMEN_TOTAL_HDCOACH, WOMEN_TOTAL_ASTCOACH (soccer line) |
| aid, rec | STUDENTAID_WOMEN, RECRUITEXP_WOMEN (all women's teams) |
| hcs, acs | HDCOACH_SAL_FTE_WOMN, ASCOACH_SAL_FTE_WOMN (average per FTE, all women's teams) |
| um, mx | UNDUP_CT_PARTIC_WOMEN, IL_EXP_WOMEN (all women's teams, excluding coed) |

The field names `um` and `mx` are kept from the men's files so the page code is the same.

The same extraction code, switched to the men's columns, rebuilt the men's 2024–25 and 2020–21 files exactly: every column total and row count matched.

**Checks for each year** (rows in Schools.xlsx / InstLevel.xlsx, soccer lines, tracked programs found):

| year | Schools | InstLevel | soccer lines | programs |
|---|---|---|---|---|
| 2015-16 | 17,345 | 2,076 | 1,658 | 116 |
| 2016-17 | 17,414 | 2,062 | 1,660 | 117 |
| 2017-18 | 17,628 | 2,079 | 1,671 | 117 |
| 2018-19 | 17,772 | 2,074 | 1,674 | 117 |
| 2019-20 | 62,168 | 2,073 | 1,984 | 117 |
| 2020-21 | 14,381 | 1,844 | 1,286 | 111 |
| 2021-22 | 17,644 | 2,028 | 1,644 | 116 |
| 2022-23 | 17,886 | 2,040 | 1,661 | 117 |
| 2023-24 | 17,959 | 2,040 | 1,675 | 117 |
| 2024-25 | 18,045 | 2,037 | 1,680 | 117 |

The 2019-20 sport file is laid out with many more rows than other years, but each school has exactly one soccer line. In every year, column totals of the extracted rows matched the totals computed when the file was parsed, and no school had duplicate rows.

Gaps (also in each year's `note`): Kansas State 2015-16 (team began play fall 2016); 2020-21 Penn State and Harvard not in the file, and Brown, Princeton, Penn and UC San Diego with no soccer line; Penn State not in the 2021-22 file. Army, Navy and Air Force don't file EADA reports.

**NCAA Membership Financial Reports, fiscal 2025** (`ncaa` object in `eada-2024-25.js`, women's soccer lines): North Carolina, Virginia, California, Indiana, Ohio State, Washington, Wisconsin, West Virginia (the schools in the men's version that are also on this page), plus New Mexico, Georgia, Utah, Colorado, Tennessee, Kansas, Iowa State and Washington State. Each entry has the report URL. Fields: aid, eq (total equivalencies), rcp (players receiving aid), hcp / acp (head / assistant coach pay paid by the university), acn (assistant coaches), tp (third-party pay, none so far), rec, tot.

## Adding a year

1. Download the new EADA zip in Chrome, then parse it the same way.
2. Add `wspending-data/eada-YYYY-YY.js` and one `<script>` line in `wspending.html`.
3. Add that year's CPI to `cpi.js` (keep it in step with the men's page).
4. Rebuild `men-spp.js` from the men's new year file.

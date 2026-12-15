# mspending data

Data behind `mspending.html` (D1 Men's Soccer Program Spending). Every year file is keyed by the program's EADA/IPEDS **unitid**, so names and conferences can change without breaking the history.

| File | What it holds |
|---|---|
| `programs.js` | The 213 tracked programs: name (same as mfinder/mtracker), current conference, unitid, EADA name, state, public/private code |
| `cpi.js` | CPI-U averaged over each July–June year, used for the "Adjust for inflation" option |
| `eada-YYYY-YY.js` | One EADA year: soccer team figures, men's-program totals, and any soccer-only NCAA report figures (`ncaa`) for that fiscal year |
| `raw/EADA_YYYY-YYYY.csv` | The rows pulled from the Department of Education's bulk file for that year (archive copy; last line is a column-sum check) |
| `raw/ncaa-sources.csv` | Where each NCAA Membership Financial Report came from and when it was read |

## Adding a year (each fall, when EADA publishes)

1. Download `EADA_YYYY-YYYY.zip` from ope.ed.gov/athletics (Data files). Use `Schools.xlsx` (sport rows, "Soccer") and `InstLevel.xlsx` (men's totals).
2. Make `raw/EADA_YYYY-YYYY.csv` and `eada-YYYY-YY.js` in the same format as the existing files, for the unitids in `programs.js`.
3. Add that year's July–June CPI-U average to `cpi.js`.
4. Add one `<script src="mspending-data/eada-YYYY-YY.js">` line to `mspending.html`, after the others.
5. If a program joins the list, add it to `programs.js`; earlier years simply show no figures for it.

## Adding NCAA soccer-only figures

Put them in the `ncaa` object of the matching year file, keyed by unitid:
`{"aid":…, "eq":…, "rcp":…, "hcp":…, "acn":…, "acp":…, "tp":…, "rec":…, "tot":…, "src":"URL", "by":"who posted it"}`
(aid = athletic aid, eq = equivalencies, rcp = recipients, hcp/acp = head/assistant coach compensation, acn = assistant count, tp = third-party pay, rec = recruiting, tot = total operating expenses). Add a line to `raw/ncaa-sources.csv`, and keep a saved PDF of the report (records requests especially) since posted copies can disappear.

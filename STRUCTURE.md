# Structure

The law of the Cayman Islands from legislation.gov.ky, laid out by kind and year.

```
constitution/                  The Constitution of the Cayman Islands (Schedule 2 to the Constitution Order 2009):
                               preamble.md, then sec-001.md to sec-129.md
constitution-order-2009/       The Cayman Islands Constitution Order 2009 (UKSI 2009/1379) itself: art-001.md to
                               art-009.md and schedule-1.md
acts/<year>/<year>-<NNNN>-<slug>/
                               A principal Act (Law), by the year and number legislation.gov.ky files it under
                               (LEGISLATION/PRINCIPAL/<year>/<year>-<NNNN>/), one file per section or schedule
acts/<year>/<slug>/            The eight Acts held in every Law Revision since 1995 (penal-code, companies-act, ...),
                               under the same year, named by their short title
subsidiary/<year>/<year>-<NNNN>-<slug>/
                               A regulation, order, rule or notice, by its year and number
data/                          Tables (commits.csv, laws.csv, versions.json) and paths.json
tools/                         on.py (the law on a day), check_repo.py, append.py and the builders' scripts
vulnerabilities/, visualisations/
                               global-law's detectors and charts
```

Files: `sec-NNN.md` (section NNN, `sec-045-a.md` for 45A), `schedule-N.md`, `preamble.md`; each act's `README.md`
lists its provisions and when each last changed.

## Layout changes

On 17 December 2026 the eight Acts that sat at the top of the repository moved into `acts/<year>/`, keeping their
names: `acts/1961/companies-act/`, `acts/1963/interpretation-act/`, `acts/1975/penal-code/`,
`acts/1975/criminal-procedure-code/`, `acts/1978/evidence-act/`, `acts/1979/contracts-act/`,
`acts/1979/sale-of-goods-act/` and `acts/1987/labour-act/`. The year is the one in each Act's source link on
legislation.gov.ky. The Constitution Order stays at the top, beside `constitution/`: it is the instrument that made
the Constitution, not an Act. The move is one commit of pure renames (`Kind: documentation`); commits before it hold
these Acts at their old paths. `data/paths.json` maps each old folder (the act id) to its folder now, and
`tools/on.py` reads an act by either name across the move (`python tools/on.py 2020-01-01 labour-act 14`).

# Free ASX Daily Data From 1990
Daily Australia Stock data

One CSV file per trading day for every company and index, from 1990-05-21. Updated automatically each morning
(Australian time) with the previous trading day. The code that produces the data is in
[guidebee/asx_data](https://github.com/guidebee/asx_data).

# data directory

```
data/
├── company/
│   ├── companies.json      all companies
│   └── sectors.json        the sector tree
├── index/YYYY/MM/stock_index_YYYY_MM_DD.csv
├── price/YYYY/MM/stock_price_YYYY_MM_DD.csv
└── simulation/daily_stock_price.csv
```

## company
  - sectors.json list all sectors (284, including `Unclassified`)
  - companies.json list all companies (3,191, of which 3,168 have a sector)

  Both files are in the format of Django's `dumpdata`. A company's `sector` is the `pk` of an entry in
  sectors.json, and `code` is its code with the `ASX:` prefix.

  Entries are only ever added, and the `pk` of an entry never changes, so a `pk` can be used as a company ID.
  These IDs are those of this file: they differ from the IDs in the maintainer's database. Companies that were
  delisted stay in the file. ETFs and other funds are included, and most of them are in the `Unclassified` sector
  because the source lists them there.

## index
  store all ASX index based on date

  [code, index_date, index_open, index_close, index_high, index_low]

  The six indexes are `ASX20`, `ASX50`, `ASX100`, `ASX200`, `ASX300` and `ALL ORD`.

## price
  store all price based on date

  [code, price_date, price_open, price_close, price_high, price_low, stock_volume]

  `code` is lower case and has no `ASX:` prefix (`cba`, not `ASX:CBA`). No header row. A company that did not trade
  on a day has no row.

## simulation
  `daily_stock_price.csv` was last updated in June 2020 and is no longer maintained.

# About the data

* **Prices are adjusted for capital events as of the day they were downloaded**, and earlier files are not
  restated. A share consolidation or similar event can therefore show as a jump in the price series, not
  necessarily on the day of the event. Allow for this when computing returns.
* **Companies added in 2026.** 1,148 companies that had not been tracked since 2020 were added on 2026-12-01, with
  their history back to the listing (from 1996-12-31 at the earliest).
* **Renamed companies.** The source gives a renamed company's new code the history of its old code. Where the
  history of a new code repeated days already filed under the old code, the repeats were removed. The history of
  a renamed company is therefore split between its old and new codes.
* **Gaps.** About 40 trading days between 2020 and 2023 and between 11 and 27 March 2026 were missing and were filled
  in on 2026-12-01 from the source, with prices rescaled to match the days around them. A few days (for example
  2020-06-23) still have fewer companies than usual. A company delisted after 2026-06-04 has no rows after that
  date, because the source no longer returns it.

# Open AI Gym Env for ASX stock
  [https://github.com/guidebee/asx_gym](https://github.com/guidebee/asx_gym)

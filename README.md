# Cryobank inventory scraper

Tracking donor-vial inventory over time to infer demand.

A sperm bank publishes a searchable catalog: each donor has a set of attributes
and a live count of vials available in each product type. Those counts move only
when someone buys. Observe the catalog repeatedly and the **day-over-day differences
recover the transactions** — a demand panel for a market that does not
publish one.

This repository holds the scraper, the dated panel exports, and the notebook
that turns them into transaction deltas.

## Method

1. **Scrape** the public [Fairfax Cryobank](https://fairfaxcryobank.com) search
   results and each donor's profile page — Selenium, Helium and BeautifulSoup
   driving headless Chrome, built to run on Google Colab.
2. **Accumulate** daily observations into a donor-by-day panel. The data here
   covers 28 February to 13 June 2022, growing from 407 donors in the April 28
   file to 441 by June 13.
3. **Difference** consecutive days per donor and product type. A drop in
   available vials is an inferred purchase.
4. **Aggregate** by donor attribute (ancestry, and the other catalog traits) and
   plot the trend with Plotly/Dash.

## Data

Each `Aggregaged_Numbers_bydate*.csv` is the **cumulative donor-by-day panel as
it stood on the date in its filename** — not a single snapshot. The April 28 file
already holds 20,260 rows covering 28 February to 28 April; each later file
extends the same panel.

| Column | Meaning |
|---|---|
| `ID` | The bank's public catalog number for the donor |
| `Date` | The day the row describes |
| `IUI Number` | Vials available, intrauterine insemination |
| `IUI ART Number` | Vials available, IUI, ART-prepared per the catalog's own labels |
| `ICI Number` | Vials available, intracervical insemination |
| `ICI ART Number` | Vials available, ICI, ART-prepared |

Column meanings follow the bank's catalog labels; the repository has no data
dictionary of its own, so read them as the scraper's best reading of the site.

`times.csv` is the same panel schema; `df_final_cross.csv` is the cross-section
joined to donor attributes.

## Notebooks

| File | Purpose |
|---|---|
| `Cryo_Bank_Scraper.ipynb` | Scrapes the search-results listing |
| `Fairfax_Cryo_Bank_Scraper_Each_Profile.ipynb` | Walks each donor profile for attributes and inventory |
| `Working_*` | Working copies of the two scrapers |
| `ScraperDatatoCSV.ipynb` | Normalizes scraped output into the dated CSVs |
| `TransactionsDelta.ipynb` | Computes day-over-day deltas and builds the Dash trend app |

## Scope and ethics

This uses only publicly displayed catalog fields: anonymous donor numbers and
the attributes and stock levels the bank shows any visitor. It holds nothing
about recipients or families, and it is not connected to or endorsed by the
bank. Research use. The site's terms govern any reuse, and anyone re-running the
scrapers should pace requests considerately.

## Author

Philip Strumine — <https://prubinstreit.github.io>

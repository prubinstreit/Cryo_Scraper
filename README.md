# Cryobank inventory scraper

Tracking donor-vial inventory over time to infer demand.

A sperm bank publishes a searchable catalog: each donor has a set of attributes
and a live count of vials available in each product type. Those counts move only
when someone buys. Snapshot the catalog repeatedly and the **differences between
snapshots recover the transactions** — a demand panel for a market that does not
publish one.

This repository holds the scraper, the dated snapshots, and the notebook that
turns them into transaction deltas.

## Method

1. **Scrape** the public [Fairfax Cryobank](https://fairfaxcryobank.com) search
   results and each donor's profile page — Selenium, Helium and BeautifulSoup
   driving headless Chrome, built to run on Google Colab.
2. **Snapshot** on a schedule. Runs here span 28 April to 13 June 2022.
3. **Difference** consecutive snapshots per donor and product type. A drop in
   available vials is an inferred purchase.
4. **Aggregate** by donor attribute (ancestry, and the other catalog traits) and
   plot the trend with Plotly/Dash.

## Data

Each `Aggregaged_Numbers_bydate*.csv` is one dated snapshot:

| Column | Meaning |
|---|---|
| `ID` | The bank's public catalog number for the donor |
| `Date` | Snapshot date |
| `IUI Number` | Vials available, intrauterine insemination |
| `IUI ART Number` | Vials available, IUI prepared for assisted reproductive technology |
| `ICI Number` | Vials available, intracervical insemination |
| `ICI ART Number` | Vials available, ICI prepared for ART |

`times.csv` and `df_final_cross.csv` are the stacked panel and the cross-section
joined to donor attributes.

## Notebooks

| File | Purpose |
|---|---|
| `Cryo_Bank_Scraper.ipynb` | Scrapes the search-results listing |
| `Fairfax_Cryo_Bank_Scraper_Each_Profile.ipynb` | Walks each donor profile for attributes and inventory |
| `Working_*` | Working copies of the two scrapers |
| `ScraperDatatoCSV.ipynb` | Normalizes scraped output into the dated CSVs |
| `TransactionsDelta.ipynb` | Computes inter-snapshot deltas and builds the Dash trend app |

## Scope and ethics

This uses only the catalog information the bank publishes openly: anonymous
donor numbers and the attributes and stock levels shown to any visitor. It
contains no identifying information about donors, recipients or families, and it
is not connected to the bank. Research use; the site's terms govern any reuse,
and anyone re-running the scrapers should pace requests considerately.

## Author

Philip Strumine — <https://prubinstreit.github.io>

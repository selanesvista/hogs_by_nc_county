# Hog Inventory by North Carolina County, 2022

![Map of hog inventory by North Carolina county, 2022](nc_hogs_by_county.png)

A county-level map of hogs and pigs in NC, built with Python from USDA data.
Six of North Carolina's 100 counties hold about 70% of the state's reported hogs.
Sampson and Duplin counties each hold roughly 1.9 million.

This is project 3 in a series of farmed-animal data visualizations.
Project 1 maps breeding hogs by state against gestation crate laws:
[hogs-by-state-gestation-crates](https://github.com/selanesvista/hogs-by-state-gestation-crates).

## What the map shows

- Total hogs and pigs (all ages, all purposes) on farms in each NC county, inventory as of Dec 31, 2022.
- The six highest counties are labeled with their counts.
- Gray counties are ones USDA withheld or that have no data reported (see "Data notes"). 

## What it does not show

- **It does not show crates or confinement.** The data counts hogs, not housing
  systems, so it says nothing about how any county's hogs are kept.
- **It is not the breeding herd.** The figure includes breeding sows, market hogs,
  and piglets. It is not comparable to the breeding-inventory figures in project 1,
  which come from a different USDA survey.

## Data

| Source | Use |
|---|---|
| USDA NASS Quick Stats API, 2022 Census of Agriculture, "HOGS - INVENTORY", county level | Hog counts |
| USDA NASS Quick Stats API, same measure, state level | Reconciliation check |
| U.S. Census Bureau cartographic boundary file (`cb_2025_us_county_500k`) | County shapes |

## Data notes

- USDA withholds a value (shown as "(D)") when publishing it could reveal an
  individual farm's data. 16 of 100 counties were withheld, and 4 of the 100 counties had no data reported. I left the 20 counties as missing
  rather than zero and drew them in gray.

- 80 counties reported a value. They sum to 7,927,842 hogs against a state total
  of 8,191,751. The 263,909 difference (about 3%) is the 16 withheld counties plus
  any hogs in the 4 counties with no data. Spread across the 16 withheld counties, that
  is about 16,500 each: far above the median reported county (434.5 hogs) but well
  below the average reported county (about 99,000). They are likely mid-size producers,
  but this data can't rule out that one or two are larger.
  
- The 70% figure is the top 6 counties as a share of the reported total.


## Validation

- Confirmed the 20 gray counties are the 16 withheld values plus 4 counties with no
  row (Camden, Hyde, New Hanover, Dare), with no counties dropped or duplicated in
  the join (100 rows in, 100 out).

- Reconciled the sum of county values to the state total from the same source.


## How it was built

1. Pulled county and state values from the NASS Quick Stats API with `requests`.
2. Cleaned values with pandas (`pd.to_numeric(errors="coerce")` so "(D)" becomes null).
3. Loaded county shapes with GeoPandas, filtered to North Carolina (state FIPS 37), and
   left-joined hog counts on county FIPS code.
4. Drew the choropleth with Matplotlib and labeled the top counties.

## Run it yourself

1. Get a free API key at https://quickstats.nass.usda.gov/api
2. In Google Colab, add it as a secret named `NASS_KEY` (never paste a key into a cell).
3. Open `hogs_by_north_carolina_counties.ipynb` and choose Run all.

## Files

- `hogs_by_north_carolina_counties.ipynb`: the notebook
- `nc_hogs_by_county.png`: the final map

## Next

- Interactive version with hover tooltips (county name and count)
- Overlay congressional districts

---
Made by Dana Leota · [LinkedIn](https://www.linkedin.com/in/dana-leota-fl)
Data: USDA NASS, 2022 Census of Agriculture · Boundaries: U.S. Census Bureau

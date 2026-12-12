# India's pharmaceutical exports (HS 30), 2010-2025

Concentration, sources of growth and specialisation, using UN Comtrade data.

**Author:** Priyanshu Patra , Delhi Technological University | priyanshupatra12@gmail.com

## Question
I wanted to understand how India's pharma exports have changed since 2010. I looked at three things: how dependent India is on the US market (concentration), where the growth in exports came from (growth source), and whether India is more specialised in pharma than the rest of the world (specialisation). I also compared two parts of pharma: vaccines and immunological products (HS 3002) and packaged medicines (HS 3004). This is descriptive analysis only. I did not test why things changed.

## Data
All data is from UN Comtrade (comtradeplus.un.org).
- **India pull:** India's exports of HS 30 (pharmaceutical products) to every partner country, 2010-2025.
- **World pull:** exports of HS 30, 3002, 3004 and all goods (TOTAL) from every reporting country (197 reporters), 2010-2025. This is used to calculate RCA.
- **Filters:** exports only, total transport mode, total customs procedure.

Checks before using the data:
- I checked for duplicate rows and removed the "World" rows from the partner data so nothing was counted twice.
- The World total equals the sum of all partners (ratio 1.0 in every year).
- India's HS 30 numbers in the world download match my separate India download (ratio 1.0 in every year).
- Two non country groupings (such as "Areas, nes") were flagged and left out of HHI. They are 0.06-0.46% of value.
- I found that 2024 and 2025 are incomplete. Only 149 and 130 countries reported all-goods exports, against about 170 in earlier years, so I treat those two years as provisional.

## Method
- **HHI** measures how concentrated exports are across destination countries. I add up each country's squared share, so one big buyer pushes it up.
- **CAGR** is the average yearly growth rate from 2010 to 2025 (15 year-to-year steps).
- **Growth contribution** shows how much of the total increase in dollars from 2010 to 2025 came from each destination.
- **RCA** (Balassa index) is India's share of world exports of a product divided by India's share of world exports of all goods. Above 1 means India is relatively specialised in that product.

Robustness checks:
1. RCA with India removed from the world total. This made almost no difference (HS 30 in 2025: 1.39 vs 1.40).
2. RCA using only the 117 countries that reported in every year (a fixed sample). The shape of the results was the same, but this check showed that missing reporters in 2024 and 2025 pull the RCA down a little.

## Key findings
- Exports grew from US$6.1B (2010) to US$25.8B (2025), a CAGR of 10.1% (nominal US dollars).
- The US share of India's HS 30 exports rose from 27.5% to 37.8%, peaking at 39.8% in 2016 and staying between about 34% and 39% since 2017.
- The US supplied 40.9% of the growth between 2010 and 2025. 99.3% of growth came from destinations India already exported to in 2010. No other single destination contributed more than about 2.6%.
- Concentration among all destinations rose (HHI 0.089 to 0.150), but concentration excluding the US fell slightly (about 0.024 to about 0.020).
- India's RCA for HS 30 was about 1.0 in 2010, 1.7 in 2020 and 1.4 in 2025.
- India is specialised in packaged medicines (HS 3004: RCA about 2.2 in 2025) and not in vaccines and immunological products (HS 3002: about 0.3).
- Vaccines and immunological products rose from 19% to 39% of world HS 30 exports between 2010 and 2025. This pulled India's overall pharma RCA down in 2021, together with India's overall exports rebounding faster than its pharma exports that year.

## Limitations
- HS 30 is not all pharma. Bulk drugs and active ingredients are mostly in other chapters. HS codes are customs categories and do not map exactly to "biologics" or "generics".
- Values are in nominal US dollars. They are not adjusted for inflation or exchange rates.
- Years are calendar years, not India's April-March fiscal year.
- World totals are the sum of reporting countries. Coverage is lower in 2024 and 2025. The missing reporters (such as the UAE, Vietnam and Taiwan) are large in total trade but only about 0.3-0.6% of world HS 30 exports, so RCA is probably slightly understated in those years.
- The growth decomposition compares only two years (2010 and 2025), so it is sensitive to those end points.
- This is descriptive analysis. It does not show causes and has no regression or statistical inference.

## Repository structure
```
01_india_exports_concentration_growth.ipynb   Part 1: merge, clean, concentration, growth
02_world_data_rca.ipynb                       Part 2: world data, RCA, robustness checks
data/clean/                                   Summary tables produced by the notebooks
requirements.txt
```
Raw Comtrade downloads are not included (see below).

## How to reproduce
1. Download the data from UN Comtrade with these settings, for all years 2010-2025, and save the files as CSV:
   - **India pull** in `data/raw/`: reporter India (699), flow Export, commodity 30, partners all, mode of transport total, second partner World, customs C00.
   - **World pull** in `data/raw_world/`: reporter all, partner World, commodities TOTAL, 30, 3002 and 3004, mode of transport total, second partner World, customs C00.
   - If the site limits rows, split the download by year range and save several files in the same folder.
2. Install the packages: `pip install -r requirements.txt`
3. Run notebook 01, then notebook 02 (it uses a file created by notebook 01).

## note
Data source: UN Comtrade. Please check their terms of use before reusing the data.

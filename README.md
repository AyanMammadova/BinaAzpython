# Bina.az Real Estate Price Analysis

Exploratory analysis of ~100,000 property listings scraped from Bina.az, Azerbaijan's largest real estate marketplace. The goal is to understand how listing prices vary by city, property category, building height, renovation status and over time.

## Data

`house_sale.csv.gz` contains the raw scraped listings (gzip-compressed to fit GitHub's file size limit; pandas reads it directly). Key fields: price, price per m², city, location, category, floor, room count, area, land size, renovation status, mortgage availability, seller type and listing date.

## Cleaning steps

- Selected 23 relevant columns from the raw scrape
- Converted listing dates (`day_y`) to datetime for monthly trends
- Filled missing categorical values where missing has a clear meaning: no `repair` value → not renovated (Təmirsiz), no `mortgage` → no mortgage option, no `vip` → regular listing, no `products_label` → not an agency, no `bill_of_sale` → no ownership document
- Filled missing seller/shop and building type fields with "Qeyd edilməyib" (not specified)
- Cleaned `unit_price` from text ("1 850 AZN/m²") to numbers and filled missing values with the median
- Converted land size from text ("6 sot") to a numeric `Torpaq` column (in sot) and dropped the original text `Torpaq sahəsi` column after creating the numeric version
- Converted room count (`Otaq sayı`) to integer
- Split `Mərtəbə` ("3 / 5") into `floor` and `total_floors`
- Filled missing floor values with "1/1", room counts with 1 and land size with "0 sot"

## Key findings

### 1. Prices over time
![Median listing price by month](images/monthly_price.png)

TODO: one sentence on the trend.

### 2. Price by city
![Average listing price by city](images/price_by_city.png)

Bakı is clearly the most expensive market, with an average listing price of roughly 340k AZN, about 2.5x Xırdalan (~135k AZN). Cities with fewer than 30 listings are left out of this chart, and only three pass that bar, so the market in this data is heavily concentrated around Baku.

### 3. Price by category
![Median price by category](images/price_by_category.png)

TODO: which category is most and least expensive.

### 4. Price by building height
![Median price by number of storeys](images/price_by_storeys.png)

Building heights with fewer than 30 listings are left out. TODO: do taller buildings mean higher prices?

### 5. Renovation status
![Repair status share](images/repair_share.png)

About 81% of listings are renovated.

### 6. Mortgage availability
![Mortgage option share](images/mortgage_share.png)

TODO: share of listings offering a mortgage.

## Limitations

Missing floor values were filled with "1/1" and missing room counts with 1, which inflates those groups. Prices are asking prices, not final sale prices.

## Tools

Python, pandas, matplotlib, Jupyter (VS Code)

## How to run

```bash
git clone https://github.com/AyanMammadova/BinaAzpython.git
cd BinaAzpython
python -m venv .venv
.venv\Scripts\activate        # Windows
pip install -r requirements.txt
jupyter notebook analyse.ipynb
```

Run all cells. Charts are saved to `images/`.

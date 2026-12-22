# Bina.az House Sale Price Analysis

Exploratory data analysis of about 100,000 property sale listings scraped from [bina.az](https://bina.az), Azerbaijan's largest real estate marketplace. The goal is to see how asking prices change with property size, category, renovation status and over time, and who the most active agencies are.

## Data

`house_sale.csv.gz` holds the raw scrape: 100,775 listings and 51 columns, all from the `/alqi-satqi` (for sale) pages, with listing dates from January to December 2024. 

The file is gzip-compressed to fit GitHub's file size limit, and pandas reads it directly.

## Cleaning

I kept 19 of the 51 columns (price, location, category, area, land size, repair, mortgage, seller and agency fields, views and listing date) and converted the listing date `day_y` to datetime.

Missing values were filled where a missing value has a clear meaning. No `repair` value was treated as not renovated (Təmirsiz), no `mortgage` as no mortgage option, no `vip` as a regular listing, no `products_label` as not an agency, and no `bill_of_sale` as no ownership document. Missing agency names became "Qeyd edilməyib" (not specified), and missing land size became 0 sot. Rows with no `owner_title` were dropped (657 rows).

Text columns were turned into numbers: land size ("6 sot") into a numeric `Torpaq` column and area ("85 m²") into `area`.

The raw prices had obvious errors, from 11 AZN up to 600 million AZN. I removed outliers in two steps: first everything outside the 1st and 99th percentiles of `total_price`, then everything outside the IQR bounds (Q1 − 1.5·IQR, Q3 + 1.5·IQR). The before and after scatter plots are at the end of the notebook.

The data was scraped twice: `price` comes from the listing pages and `total_price` from the detail pages, scraped later. Where the two differed, the price had probably changed between scrapes, so I kept only the rows where they match.

After cleaning, 91,836 listings remain, with prices between 28,500 and 620,000 AZN and a median of 205,000 AZN. The cleaned data is saved as `house_sale_clean.csv`.

## Key findings

### 1. Prices were flat through 2024
![Median listing price by month](images/monthly_price.png)

The monthly median price stayed between 195k and 210k AZN all year, with no clear upward or downward trend. The lowest months were March and October (195k) and the highest was November (210k). The y-axis runs from 180k to 220k, so these small changes look bigger than they are. Listing volume varied a lot more than price, from about 700 listings in October to over 10,000 in August and November.

### 2. Bigger properties cost more, but the gain slows down
![Median price by area](images/price_by_area.png)

The median price rises steadily from 110k AZN for properties under 50 m² to 350k AZN at 150–200 m². Above 200 m² the curve flattens (415k at 200–300 m², 435k at 300–500 m²), partly because the price filter cuts off the most expensive listings.

### 3. New builds are the largest and one of the priciest categories
![Median price by category](images/price_by_category.png)

New builds (Yeni tikili) make up 60% of the cleaned listings, with a median of 239k AZN, compared with 145k for old builds (Köhnə tikili). Offices (345k) and commercial objects (270k) have the highest medians, but offices have fewer than 100 listings, so that number is less reliable. Garages are the cheapest at about 40k.

### 4. Renovation matters for houses, less for new builds
![Median price by category and repair status](images/price_category_repair.png)

Renovated houses and villas (Həyət evi/Bağ evi) have a median of 198k against 160k for unrenovated ones. For new builds the pattern reverses: unrenovated flats have a higher median (255.5k) than renovated ones (235k). A likely reason is that unrenovated new-build flats are often in new, more expensive complexes, so location and building age matter more than the renovation itself. This chart shows medians only and doesn't control for area or district.

### 5. Most listings are renovated, a third offer a mortgage
![Repair and mortgage share](images/repair_mortgage_share.png)

83% of listings are renovated and 33% offer a mortgage option.

### 6. Agencies dominate the market
![Top 10 agencies by number of listings](images/top_agencies.png)

72% of cleaned listings have an agency name. The most active agency is Real Əmlak Yeni Yasamal with 2,217 listings, and several branches of the Real Əmlak and EVA Group networks are in the top 10, so a few agency networks post a large share of all listings.

### 7. Ağ şəhər is the most expensive location in Baku
![Top 3 most expensive locations in Baku by median price](images/top3_locations.png)

Ağ şəhər has the highest median price at 445k AZN, more than double the overall median of 205k. Mərdəkan (340k) and Nizami metro (315k) come next. Only Baku locations with at least 100 listings are compared.

## Limitations

These are asking prices, not final sale prices. The IQR filter sets an upper limit of about 620k AZN, so luxury properties are excluded and medians for the largest properties and for offices are pulled down. Missing `repair` values were treated as unrenovated, which also puts all land and garage listings in the unrenovated group. Months with few listings, such as October, give less reliable medians. Almost every listing is in Baku, so the results don't describe other regions.

## Tools

Python, pandas, matplotlib, Jupyter (VS Code)

## How to run

```bash
git clone https://github.com/AyanMammadova/BinaAzpython.git
cd BinaAzpython
python -m venv .venv
.venv\Scripts\activate        # Windows
pip install pandas matplotlib jupyter
jupyter notebook analyse.ipynb
```

Run all cells. Charts are saved to `images/`.

# BigBasket retail analysis

I got two different answers for the average discount on BigBasket. It was **11.82%** across all valid prices and **21.39%** when I looked only at items on offer.

[Notebook](Big_basket.ipynb) · [Dataset](Power_Bi_Dashboard/BigBasket_Products_Cleaned.csv) · [Power BI dashboard](Power_Bi_Dashboard/Bigbasket_PowerBi.pbix) · [Dashboard previews](Power_Bi_Dashboard/README.md)

## 1. Univariate analysis

I started with 27,555 listings across 11 categories. Beauty & Hygiene had the most listings (7,867). Fresho was the most common brand (638).

I found 354 repeated rows after I left out the index. I kept them because I couldn't tell which listings were accidental duplicates.

### Prices and discounts

Six listings had no sale price and five had a sale price above the market price. I left those 11 out of the price comparisons. I calculated each discount by dividing the price difference by the market price and multiplying by 100.

| Price check | Listings | Share of valid prices |
|---|---:|---:|
| Full price | 12,321 | 44.73% |
| Discounted | 15,223 | 55.27% |
| At least 30% off | 3,810 | 13.83% |

The last row is part of the discounted group. The 12,321 full-price listings count as zero in the overall average.

### Ratings

The average was 3.94 out of 5. I left 8,636 missing ratings blank. Of the 18,919 listings with a rating, 12,345 scored at least 4.

## 2. Bivariate analysis

### Which category had the biggest discounts?

Fruits & Vegetables had the most frequent offers. I found a discount on 97.49% of its valid listings. Kitchen, Garden & Pets had fewer offers (77.47%) but a higher average discount (22.16% compared with 21.25%).

![Average discount by category, including full-price listings](figures/category_discount.png)

### Which categories had low ratings?

All 557 listings in Fruits & Vegetables and all 350 in Eggs, Meat & Fish had no rating. I couldn't compare their averages.

![Share of listings with ratings by category](figures/rating_coverage.png)

Beauty & Hygiene had the most ratings below 3. When I divided by the number of rated listings in each category, Kitchen, Garden & Pets had a higher share.

| Category | Below 3 | Rated listings | Share below 3 |
|---|---:|---:|---:|
| Beauty & Hygiene | 491 | 5,462 | 8.99% |
| Kitchen, Garden & Pets | 328 | 2,508 | 13.08% |

## 3. Multivariate analysis

### Did items on offer get better ratings at similar prices?

Most sale prices were below 500. I used `pd.cut` with the same cutoffs as the dashboard (100, 250, 500 and 1,000). I then compared the average ratings of discounted and full-price items within each group.

![Ratings for discounted and full-price items in five sale price groups](figures/ratings_by_price.png)

Below 100, the two averages were 4.03 and 4.02. At 1,000 and above, the 468 rated items on offer averaged 3.71. The 165 rated full-price items averaged 3.87.

## What I found

The average discount nearly doubled when I left out full-price items. Bigger discounts didn't tell me much about ratings. The correlation was −0.0714 across 18,913 listings with valid prices and a rating.

I'd need sales quantities and dates to check whether an offer helped a product sell more.

## Run the notebook

The CSV is already in the dashboard folder. From the project folder, run

```bash
python -m pip install -r requirements.txt
python -m jupyterlab Big_basket.ipynb
```

In Colab, upload `BigBasket Products.csv` or `BigBasket_Products_Cleaned.csv` to the Files panel and run all cells. You can also keep `BigBasket Products.csv` in MyDrive.

The [earlier Colab export](Big_basket_code.pdf) used different steps for missing ratings and unusual prices. I used the original recorded values in the current notebook.

I made this as an independent portfolio project. I have no affiliation with BigBasket.

# How I checked the BigBasket numbers

[Open the dashboard file](Bigbasket_PowerBi.pbix) · [Get the CSV](BigBasket_Products_Cleaned.csv)

![Power BI overview with listing, brand, price and rating totals](previews/overview.png)

[Assortment](previews/assortment.png) · [Pricing and discounts](previews/pricing.png) · [Ratings](previews/ratings.png) · [Product explorer](previews/product_explorer.png)

Open the PBIX file in Power BI Desktop to use the filters. If Power BI asks for the data source, select the CSV in this folder.

## What does one row represent?

One row is a catalogue listing. I counted 27,555 rows and 23,540 distinct product names. A name can appear more than once. For example, the notebook counts 26 listings called “Turmeric Powder/Arisina Pudi”.

I found 11 categories, 90 subcategories, 2,313 brands and 426 product types. I used listing counts when calculating each category’s share of the catalogue.

## How I checked the percentages

The [notebook](../Big_basket.ipynb) starts from the original ten columns. I recalculated the measures there so I could compare them with the extra fields in the dashboard CSV.

| Measure | Calculation |
|---|---|
| Valid price | Sale price is present, at least zero and no higher than the positive market price. |
| Discount | Subtract the sale price from the market price, then divide by the market price. A value of 0.20 in the CSV means 20%. |
| Share discounted | Divide the number of discounted listings by the number with valid prices. |
| Rating coverage | Divide the number of recorded ratings by all listings in the category. |
| Share rated 4 or higher | Divide the number rated at least 4 by the number with a recorded rating. |

For example, 5,462 of the 7,867 Beauty & Hygiene listings had ratings. I used 7,867 to calculate coverage and 5,462 to calculate the share with a rating below 3.

### Why the percentages differ

The overview counts 15,223 items on offer out of all 27,555 listings (55.25%). In Python I left out the 11 invalid prices. That gave me 15,223 out of 27,544 (55.27%).

I also checked the sale price groups in the notebook against the dashboard CSV.

| Sale price | Listings |
|---|---:|
| Under 100 | 7,554 |
| 100 to below 250 | 9,236 |
| 250 to below 500 | 6,570 |
| 500 to below 1,000 | 2,818 |
| 1,000 and above | 1,366 |

The median sale price was 190.32 for all recorded prices and 190.01 for the valid pairs.

## Rows I’d check before removing anything

Once I excluded the row index, 354 rows repeated an earlier record. I kept them because I couldn’t verify which listings were accidental duplicates.

The IQR check flagged 2,205 sale prices, 2,147 market prices and 1,312 ratings. That adds up to 5,664 individual values. One listing can contribute more than one flag. I kept the recorded values and checked price validity separately.

[Back to the main findings](../README.md)

# BigBasket retail analysis

I got two different answers when I calculated the average discount on BigBasket. One was **11.82%** and the other was **21.39%**.

The difference came down to one question. Should I include products selling at full price?

[Python notebook](Big_basket.ipynb) · [Power BI dashboard](Power_Bi_Dashboard/Bigbasket_PowerBi.pbix) · [Dashboard PDF](Power_Bi_Dashboard/BigBasket_Retail_Analytics_Report.pdf) · [Project report](BigBasket_Retail_Analytics_Report.pdf)

## How I calculated the discount

I started with 27,555 listings. Six had no sale price and five had a sale price above the market price. I left those 11 out of the discount calculations.

| What I wanted to know | Listings I used | Result |
|---|---:|---:|
| What was the average discount across the catalogue? | 27,544 valid prices | 11.82% |
| What was the average discount when an item was on offer? | 15,223 discounted listings | 21.39% |
| How often was an item discounted? | 15,223 of 27,544 | 55.27% |
| How often was the discount at least 30%? | 3,810 of 27,544 | 13.83% |

Full-price listings count as 0% in the first average. I left them out of the second.

## Which category had the biggest discounts?

Fruits & Vegetables had the most frequent discounts. I found a discount on 97.49% of its valid listings. Kitchen, Garden & Pets had fewer offers proportionally, at 77.47%, but its average discount was higher at 22.16% compared with 21.25%.

![Average discount by category, including full-price listings](figures/category_discount.png)

Beauty & Hygiene had the most listings, with 7,867 out of 27,555. That tells me how much space it takes up in this catalogue. I’d need sales quantities to see what people bought most often.

## What did the ratings leave out?

The average rating was 3.94 out of 5. Then I checked how many listings went into that number. **8,636 listings had no rating**, including all 557 in Fruits & Vegetables and all 350 in Eggs, Meat & Fish.

![Percentage of listings with a recorded rating in each category](figures/rating_coverage.png)

Of the 18,919 rated listings, 12,345 scored at least 4. That’s 65.25% of listings with a rating. The file doesn’t give review counts, so each rated listing gets the same weight.

I also checked the listings rated below 3. Beauty & Hygiene had the highest count, but the comparison changed when I divided by the number of rated listings in each category.

| Category | Below 3 | Rated listings | Share below 3 |
|---|---:|---:|---:|
| Beauty & Hygiene | 491 | 5,462 | 8.99% |
| Kitchen, Garden & Pets | 328 | 2,508 | 13.08% |

I’d look at Kitchen, Garden & Pets first to see whether a few product types account for that higher share. I’d also check why two entire categories have no ratings.

## Did bigger discounts go with better ratings?

The correlation was −0.0714 among listings with valid prices and a recorded rating. I found little linear relationship in this sample. To check whether promotions paid off, I’d need dates, sales quantities and costs.

## Run the analysis

The [CSV in the dashboard folder](Power_Bi_Dashboard/BigBasket_Products_Cleaned.csv) already contains the ten original columns. The notebook reads those columns and calculates discounts from the recorded prices. I left missing ratings blank. This is the corrected calculation discussed in the project report.

From the project folder, run

```bash
python -m pip install -r requirements.txt
python -m jupyterlab Big_basket.ipynb
```

In Colab, upload `BigBasket Products.csv` or `BigBasket_Products_Cleaned.csv` to the Files panel and run all cells. You can also keep `BigBasket Products.csv` in MyDrive.

[How I checked the dashboard figures](Power_Bi_Dashboard/README.md) · [Earlier code export](Big_basket_code.pdf)

I made this as an independent portfolio project. I have no affiliation with BigBasket.

BigBasket | Retail Catalogue, Pricing & Customer Rating Analytics
An independent exploratory data analysis (EDA) project investigating product assortment, promotional pricing, customer rating patterns and catalogue data quality using Python and Google Colab.
Project report
[Read the complete PDF case study](BigBasket_Retail_Analytics_Report.pdf)
Business objectives
- Measure catalogue diversity and identify leading categories and brands by listing count.
- Evaluate discount penetration, promotional depth and price patterns.
- Assess observed customer ratings and rating coverage across categories.
- Identify missing values, potential duplicate records, inconsistent prices and statistical outliers.
Dataset and tools
The dataset contains 27,555 product listings and 10 attributes, covering 11 categories, 90 subcategories, 2,313 brands and 426 product types. Tools: Python, Pandas, NumPy, Matplotlib and Google Colab (Seaborn imported).
Key findings (verified original observations)
KPI	Result
Total listings	27,555
Valid pricing records	27,544
Discounted listings	15,223 (55.27%)
Average promotional discount	21.39%
Discounts of at least 30%	3,810 (13.83%)
Mean observed rating	3.94/5
Rated listings with rating >= 4	12,345 (65.25% of rated listings)
Missing rating share	31.34%
Potential duplicate rows	354
IQR-flagged values	5,664


Beauty & Hygiene accounts for 28.55% of listings, while Kitchen, Garden & Pets has the highest average observed discount (22.16%). Fruits & Vegetables and Eggs, Meat & Fish have no observed ratings (907 listings combined). The Pearson correlation between discounts and observed ratings is -0.0714, suggesting negligible linear association.
Methodology
Data ingestion → inspection → data quality audit → separate cleaned copy → feature engineering → category-level analysis → branded visualizations → business recommendations.

The original notebook uses mean-replaced prices and ratings in its valid DataFrame, which changes discount and rating KPIs. The PDF report documents both sets of results and includes the recommended correction: construct valid from original df, not df_clean, and calculate ratings from observed values. Apply this correction before reproducing the verified KPIs.
Business recommendations
Investigate catalogue duplicates and inconsistent prices, improve rating data coverage, and evaluate promotion effectiveness using transaction quantities and product costs. Assortment counts should not be interpreted as sales volumes.
Running the notebook
1. Upload BigBasket Products.csv to Google Drive's MyDrive folder.
2. Open the project notebook in Google Colab and mount Drive.
3. Load the CSV using the configured path and run the cells in order.
4. Apply the validation correction documented in the PDF report for original-data KPIs.
Limitations
The dataset does not contain transaction quantities, dates, costs, customer identifiers or review counts. Revenue, profits, actual best sellers and promotional ROI cannot be measured. This is an independent portfolio project and does not claim actual business impact or affiliation with BigBasket. The charts use a BigBasket-inspired palette.

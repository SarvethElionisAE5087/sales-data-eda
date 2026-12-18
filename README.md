# Product Sales Analysis (EDA)

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/SarvethElionisAE5087/sales-data-eda/blob/main/Sales_Data_EDA_Mugesh.ipynb)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow)

Exploratory data analysis of a product sales dataset. The notebook finds the top products, compares revenue across categories and cities, follows the monthly sales trend, and tests whether price affects the quantity sold. It ends with business recommendations.

## Key findings

| Question | Answer |
|---|---|
| Top product by revenue | **Tennis Ball**, $96,227 |
| Top category | **Sports**, $310,674 (22.7% of revenue) |
| Top city | **Peshawar**, $284,654, narrowly ahead of Islamabad ($281,637) |
| Does price drive quantity sold? | **No.** The correlation is −0.03, so price has almost no effect on units sold |

Revenue is spread across all six categories: Sports leads, and Electronics is lowest at 12.6%.

## Charts

| Top 5 products by revenue | Category revenue share |
|---|---|
| ![Bar chart of the top five products by revenue](images/top-products.png) | ![Pie chart of revenue share by category](images/category-revenue.png) |

| Monthly sales trend | Price vs quantity sold |
|---|---|
| ![Line chart of monthly sales revenue](images/monthly-trend.png) | ![Scatter plot of price against quantity sold with a trend line](images/price-vs-quantity.png) |

## Recommendations

- Focus inventory on the top-performing products.
- Run targeted campaigns in the highest-revenue cities.
- Use the monthly trend to plan inventory.
- Because demand is not price-sensitive, test modest price increases.

## Steps

1. **Cleaning:** removes duplicate rows, fills missing totals with price × quantity, labels missing cities and categories as "Unknown", and parses the order dates.
2. **Summary statistics** for the numeric columns.
3. **Analysis** by product, category, city and month, plus the price–quantity correlation.
4. **Visualisation:** four charts, each followed by a written observation.

## Dataset

The dataset (`product_sales_dataset.csv`) is not included in this repository. It has these columns: Product ID, Product Name, Category, Price (USD), Quantity Sold, Total Sales (USD), Order Date and Customer City.

## Run it

- **In Google Colab:** click the badge above, run the cells, and upload `product_sales_dataset.csv` when the notebook asks for it.
- **Locally:** `pip install -r requirements.txt`. Then remove the `google.colab` import, and in the upload cell replace the `files.upload()` lines with `df = pd.read_csv("product_sales_dataset.csv")`.

## Tech

Python · pandas · NumPy · Matplotlib · Seaborn · Google Colab

## Author

**Mugesh M**: B.E. Computer Science and Engineering, Sathyabama Institute of Science and Technology.

[MIT License](LICENSE)

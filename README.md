# Books Market Analysis

## Project Overview
An end-to-end Python data analytics project exploring book prices, ratings, categories and stock availability. Data was collected from [Books to Scrape](https://books.toscrape.com/) using web scraping.

## Tools and Technologies
Python, Jupyter Notebook, Requests, BeautifulSoup, Pandas, NumPy, Regex, Matplotlib and Seaborn.

## Project Workflow
1. Multi-page web scraping and data collection
2. Data cleaning, regular expressions and data type conversion
3. Feature engineering: price category, rating category and stock status
4. Univariate, bivariate and multivariate exploratory data analysis
5. Business questions, insights and recommendations

## Dataset Summary
| Metric | Result |
|---|---:|
| Raw records | 999 |
| Cleaned records | 999 |
| Missing values after cleaning | 0 |
| Duplicate rows after cleaning | 0 |
| Visualizations | 8 |
| Business questions | 10 |
| Business insights | 8 |
| Business recommendations | 5 |

## Key Findings
- The average book price is £35.06.
- Suspense has the highest category average price (£58.33), while Crime has the lowest (£10.97).
- Nonfiction is the largest clearly defined genre, with 110 books.
- All 999 collected books are listed as available.
- 375 books (37.54%) have four- or five-star ratings.
- Premium (402) and mid-range (401) books outnumber budget books (196).
- Average prices across rating levels vary by only £1.53, with no clear increasing pattern.
- Category averages based on very few books should be interpreted cautiously.

## Exploratory Data Analysis

### Price Distribution
![Price distribution](visualizations/01_price_distribution.png)

### Rating Distribution
![Rating distribution](visualizations/02_rating_distribution.png)

### Category-wise Average Price
![Category average price](visualizations/04_category_average_price.png)

### Price by Rating
![Price by rating](visualizations/06_price_by_rating.png)

All eight charts are available in the [visualizations folder](visualizations/).

## Business Recommendations
- Evaluate opportunities to expand affordable book options.
- Use category-wise pricing benchmarks while considering sample sizes.
- Test promotions featuring highly rated books.
- Monitor stock availability regularly.
- Review generic category labels to improve catalog organization.

## Repository Structure
```text
Books-Market-Analysis/
├── Books_Market_Analysis.ipynb
├── books_raw.csv
├── books_cleaned.csv
├── visualizations/
├── requirements.txt
└── README.md
```

## How to Run
1. Clone or download this repository.
2. Open a terminal in the project folder.
3. Install the dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Launch Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
5. Open `Books_Market_Analysis.ipynb` to explore the analysis. Running the scraping cells requires internet access.

## Limitations
Books to Scrape is a simulated catalog designed for scraping practice. The collected dataset contains 999 records rather than the catalog's usual 1,000. Ratings, prices and availability describe the collected catalog, not actual sales, customer demand or market performance. Business recommendations are illustrative and require validation with real-world data.

## Conclusion
This project demonstrates practical skills in web scraping, data preprocessing, regular expressions, feature engineering, data visualization and business interpretation using Python.

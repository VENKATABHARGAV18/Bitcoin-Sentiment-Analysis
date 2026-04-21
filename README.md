# Bitcoin Sentiment vs Trader Performance Analysis

##  Objective

The goal of this project is to analyze the relationship between Bitcoin market sentiment (Fear/Greed) and trader performance. The study focuses on understanding how sentiment influences profitability, trading behavior, and risk-taking patterns.

---

##  Datasets Used

This project uses two primary datasets:

### 1. Bitcoin Market Sentiment Dataset

* Contains daily sentiment classification
* Columns include:

  * Date
  * Classification (Fear, Greed, Extreme Fear, Extreme Greed, Neutral)

### 2. Historical Trader Data (Hyperliquid)

* Contains detailed trading activity
* Columns include:

  * Account
  * Coin / Symbol
  * Execution Price
  * Trade Size (USD & Tokens)
  * Side (Buy/Sell)
  * Timestamp
  * Closed PnL (Profit & Loss)
  * Other trading-related attributes

---

##  Dataset Access

Due to file size limitations, datasets are not included in this repository.

You can download them from the original sources:

* Historical Data:
  https://drive.google.com/file/d/1IAfLZwu6rJzyWKgBToqwSmmVYU6VbjVs/view

* Fear & Greed Index:
  https://drive.google.com/file/d/1PgQC0tO8XN-wqkNyghWc_-mnrYv_nhSf/view

---

##  Approach

The analysis was performed in the following steps:

1. **Data Cleaning**

   * Converted timestamp columns into datetime format
   * Handled inconsistent date formats
   * Removed invalid or unparseable records

2. **Data Preparation**

   * Extracted date from trade timestamps
   * Standardized sentiment dataset dates

3. **Data Merging**

   * Merged trading data with sentiment data using date alignment
   * Ensured only valid matching records were used

4. **Exploratory Data Analysis (EDA)**

   * Analyzed profit distribution across sentiment categories
   * Calculated average profit and total profit
   * Evaluated win rate (profitable trades %)
   * Studied trading behavior (trade size & activity)

5. **Visualization**

   * Used boxplots to understand profit variability
   * Compared distribution of profits across sentiment phases

---

##  Key Insights

* Most trades across all sentiment categories result in small profits or losses, indicating difficulty in consistent profitability.

* Greed phases show extreme negative outcomes, suggesting that traders take excessive risks during bullish sentiment.

* Fear phases display high positive outliers, indicating that disciplined traders can capture significant gains during market downturns.

* Profit variability is high during both Fear and Greed phases, reflecting increased market volatility.

* Extreme Fear and Neutral phases show lower variability, suggesting reduced trading activity or cautious behavior.

---

##  Strategy Implications

* Traders should avoid aggressive position sizing during Greed phases to prevent large losses.

* Fear phases can offer high-reward opportunities, but require disciplined execution and proper risk management.

* Risk control is more important than sentiment-based decision-making for consistent performance.

* Adaptive strategies (reducing exposure in Greed and selectively trading in Fear) can improve trading outcomes.

---

##  Conclusion

This analysis shows that market sentiment significantly impacts trader behavior and risk exposure rather than guaranteeing consistent profitability. While extreme sentiment phases create opportunities, they also increase volatility. Therefore, disciplined risk management and adaptive strategies are essential for long-term success.

---

##  Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook / VS Code

---

##  Project Structure

* `analysis.ipynb` → Main notebook with code, analysis, and visualizations
* `README.md` → Project documentation

---

## 📌 Notes

* The dataset is not included due to size constraints.
* Please download the datasets from the links provided above before running the notebook.

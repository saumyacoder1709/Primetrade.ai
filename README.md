# Bitcoin Market Sentiment & Trader Performance Analysis

A comprehensive data analysis project exploring the relationship between Bitcoin market sentiment (Fear & Greed Index) and trader performance on Hyperliquid DEX.

## 📋 Project Overview

This project analyzes **211,225 historical trades** across **2,645 days** of market data to uncover how market sentiment influences trading outcomes. The analysis delivers actionable insights for optimizing trading strategies based on psychological market conditions.

### Key Questions Addressed:
- How does market sentiment (Fear/Greed) impact trader profitability?
- What are the optimal trading times and conditions?
- Which trading patterns lead to the best risk-adjusted returns?
- How can traders segment their strategies based on market psychology?

## 🎯 Key Findings

### 1. **Sentiment-Performance Correlation**
- Identified statistically significant relationships between market sentiment and trader PnL
- Quantified performance differences across Fear, Greed, and Neutral market conditions
- Discovered optimal sentiment conditions for position sizing

### 2. **Temporal Trading Patterns**
- Analyzed hourly and daily performance variations
- Identified best/worst trading hours with win rate analysis
- Found day-of-week effects on trading outcomes

### 3. **Risk-Reward Optimization**
- Calculated Sharpe ratios and maximum drawdowns per trader
- Identified optimal trade sizes for different sentiment regimes
- Developed risk metrics for portfolio management

### 4. **Trader Segmentation**
- Clustered traders into distinct behavioral profiles using K-Means
- Characterized Conservative, Aggressive, and Balanced trading personas
- Linked performance characteristics to trading strategies

## 📊 Datasets

### 1. Historical Trader Data (`historical_data.csv`)
- **211,225 trades** from Hyperliquid DEX
- **Columns**: Account, Coin, Execution Price, Size USD, Side, Timestamp, Closed PnL, etc.
- Covers multiple accounts and trading pairs

### 2. Fear & Greed Index (`fear_greed_index.csv`)
- **2,645 daily records** of Bitcoin market sentiment
- **Classifications**: Extreme Fear, Fear, Neutral, Greed, Extreme Greed
- Historical data from 2018 to present

## 🚀 Analysis Workflow

### **Notebook 1: Data Exploration** (`01_data_exploration_colab.ipynb`)
Comprehensive exploratory data analysis including:
- Dataset loading and validation
- Missing value analysis
- Distribution analysis (PnL, trade sizes, sentiment)
- Date overlap verification
- Data quality assessment

**Key Outputs:**
- Summary statistics for 211K+ trades
- Sentiment distribution visualization
- PnL distribution and outlier detection
- Trading activity timeline

### **Notebook 2: Sentiment Analysis** (`02_sentiment_analysis_colab.ipynb`)
Statistical analysis of sentiment-performance relationships:
- Merged sentiment data with trading records by date
- Performance comparison across sentiment categories
- Statistical significance testing (ANOVA/T-tests)
- Correlation analysis between features
- Account-level performance metrics

**Key Outputs:**
- Average PnL by sentiment classification
- Win rates across different market conditions
- Statistical test results (p-values, test statistics)
- Trade size patterns by sentiment
- Correlation heatmaps

### **Notebook 3: Pattern Discovery & Insights** (`03_insights_and_patterns_colab.ipynb`)
Advanced pattern recognition and strategic recommendations:
- Outlier detection using IQR method
- Risk metrics calculation (Sharpe ratio, max drawdown)
- Time-based pattern analysis (hourly/daily)
- Sentiment-timing combination strategies
- K-Means clustering for trader segmentation

**Key Outputs:**
- Risk-adjusted return profiles
- Optimal trading hours and days
- Sentiment × Time interaction heatmaps
- Trader persona clusters
- Actionable strategic recommendations

## 🛠️ Technologies Used

**Languages & Libraries:**
- **Python 3.8+**
- **pandas** - Data manipulation and analysis
- **NumPy** - Numerical computations
- **Matplotlib & Seaborn** - Data visualization
- **SciPy** - Statistical testing
- **scikit-learn** - Machine learning (K-Means clustering)
- **statsmodels** - Advanced statistical analysis

**Platform:**
- **Google Colab** - Cloud-based Jupyter environment
- **Jupyter Notebooks** - Interactive analysis

## 📈 Visualizations

The project includes 15+ professional visualizations:
- Sentiment distribution bar charts
- PnL distribution histograms and box plots
- Time series plots with sentiment overlays
- Correlation heatmaps
- Hourly/daily performance patterns
- Cluster scatter plots
- Risk-reward scatter plots

## 🔍 Methodology

### Statistical Approach:
1. **Descriptive Statistics**: Mean, median, standard deviation, percentiles
2. **Hypothesis Testing**: ANOVA and T-tests for sentiment significance
3. **Correlation Analysis**: Pearson correlation between features
4. **Outlier Detection**: IQR-based method for anomaly identification
5. **Clustering**: K-Means for trader segmentation
6. **Risk Metrics**: Sharpe ratio, maximum drawdown, win rate

### Data Processing:
- Date alignment between sentiment and trading data
- Feature engineering (time features, binary indicators)
- Numeric type conversion and validation
- Handling missing values appropriately

## 💡 Strategic Insights

### Actionable Recommendations:
1. **Sentiment-Based Trading**: Adjust position sizing based on Fear/Greed conditions
2. **Optimal Timing**: Focus trading activity during identified high-performance hours
3. **Risk Management**: Target specific Sharpe ratios and drawdown limits
4. **Trade Sizing**: Use median profitable trade size as benchmark
5. **Persona-Specific Strategies**: Tailor approaches based on trader cluster characteristics

## 📁 Project Structure

```
primetrade.ai/
│
├── notebooks/
│   ├── 01_data_exploration_colab.ipynb       # Data exploration & quality checks
│   ├── 02_sentiment_analysis_colab.ipynb     # Sentiment-performance analysis
│   └── 03_insights_and_patterns_colab.ipynb  # Pattern discovery & insights
│
├── data/
│   ├── historical_data.csv                    # Trader data (211K trades)
│   └── fear_greed_index.csv                   # Sentiment data (2.6K days)
│
├── DATA_STRUCTURE.md                          # Detailed data schema reference
└── README.md                                  # This file
```

## 🚀 Getting Started

### Running on Google Colab:

1. **Open Colab**: Visit [colab.research.google.com](https://colab.research.google.com)

2. **Upload Notebook**: 
   - Click `File → Upload notebook`
   - Select notebook from `notebooks/` folder

3. **Upload Data**:
   - Run the upload cell in the notebook
   - Select both CSV files from `data/` folder

4. **Run Analysis**:
   - Click `Runtime → Run all`
   - Wait 10-15 minutes per notebook

5. **Review Results**:
   - Scroll through visualizations and insights
   - Download generated CSV files if needed

### Running Locally:

```bash
# Clone repository
git clone https://github.com/yourusername/primetrade.ai.git
cd primetrade.ai

# Install dependencies
pip install pandas numpy matplotlib seaborn scipy scikit-learn statsmodels jupyter

# Start Jupyter
jupyter notebook

# Open notebooks from notebooks/ folder
```

## 📊 Results Summary

### Performance Metrics:
- **Total Trades Analyzed**: 211,225
- **Unique Traders**: Multiple accounts
- **Date Range**: 2018 - 2024
- **Statistical Significance**: Confirmed through ANOVA testing

### Key Discoveries:
✅ Market sentiment has statistically significant impact on trading outcomes  
✅ Specific hours and days show consistently better performance  
✅ Trade size optimization varies by sentiment regime  
✅ Three distinct trader personas identified with unique risk profiles  
✅ Sentiment-timing combinations reveal high-probability setups

## 🔮 Future Enhancements

Potential areas for expansion:
- Real-time sentiment tracking and alerts
- Machine learning models for PnL prediction
- Multi-asset sentiment correlation
- Portfolio-level optimization strategies
- Integration with trading APIs for automation

## 📝 Notes

- All analysis conducted in Google Colab for reproducibility
- Notebooks are self-contained with embedded functions
- No external dependencies beyond standard libraries
- Data cleaned and validated for accuracy
- Statistical tests confirm reliability of findings

## 📧 Contact

For questions or collaboration opportunities regarding this analysis:
- **Project**: Bitcoin Sentiment & Trader Performance Analysis
- **Company**: Primetrade.ai

---

**⭐ If you found this analysis valuable, please star this repository!**

---

*This project demonstrates end-to-end data analysis capabilities including data cleaning, statistical testing, machine learning, and deriving actionable business insights from complex trading data.*

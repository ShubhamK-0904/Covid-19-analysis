# 🦠 COVID-19 Data Analysis - India

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/Jupyter-F37726?style=for-the-badge&logo=jupyter&logoColor=white" />
  <img src="https://img.shields.io/badge/Data%20Analysis-FF6B6B?style=for-the-badge" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" />
</p>

---

## 📊 Overview

**COVID-19 Data Analysis - India** is a comprehensive exploratory data analysis project analyzing India's COVID-19 case and testing datasets. Includes data loading, cleaning, descriptive statistics, and visualizations using Pandas, NumPy, and Matplotlib to explore pandemic trends, state-wise case distribution, and testing patterns.

**Perfect for:** Pandemic data analysis, statistical modeling, public health insights, time-series analysis.

---

## 🎯 Project Objectives

- 📈 Analyze COVID-19 case trends in India
- 🧪 Explore testing data and patterns
- 🗺️ State-wise case distribution
- 📊 Temporal trends and growth rates
- 💡 Extract public health insights
- 📉 Identify pandemic hotspots

---

## 📁 Dataset Overview

**Source:** Government of India Health Database

### Key Columns:
| Column | Description |
|--------|-------------|
| `Date` | Case reporting date |
| `State` | State name |
| `Confirmed Cases` | Total confirmed cases |
| `Recovered` | Number recovered |
| `Deaths` | Number of deaths |
| `Active Cases` | Currently active cases |
| `Tests Conducted` | Number of tests |
| `Test Positivity Rate` | % positive tests |

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|-----------|
| **Data Processing** | Pandas, NumPy |
| **Visualization** | Matplotlib, Seaborn |
| **Statistics** | SciPy |
| **Environment** | Jupyter Notebook |
| **Language** | Python 3.8+ |

---

## 📋 Requirements

```bash
pip install pandas numpy matplotlib jupyter seaborn
```

---

## 🚀 Quick Start

### 1. **Clone Repository**
```bash
git clone https://github.com/ShubhamK-0904/Covid-19-analysis.git
cd Covid-19-analysis
```

### 2. **Install Dependencies**
```bash
pip install pandas numpy matplotlib jupyter seaborn
```

### 3. **Run Analysis**
```bash
jupyter notebook Covid-19-analysis.ipynb
```

---

## 📊 Analysis Sections

### **1. Data Loading & Inspection**
- Load COVID-19 dataset
- Display structure
- Check data quality
- Initial statistics

### **2. Temporal Analysis**
- Daily case trends
- Weekly patterns
- Monthly growth
- Wave identification

### **3. State-Wise Analysis**
- Confirmed cases by state
- Recovery rates
- Death rates
- Case fatality rate

### **4. Testing Analysis**
- Tests conducted trends
- Test positivity rate
- Testing per capita
- State-wise testing

### **5. Recovery & Mortality**
- Recovery rate trends
- Mortality rate analysis
- Recovery vs Deaths
- Regional comparisons

### **6. Growth Rate Analysis**
- Daily growth rate
- Exponential growth phases
- Peak identification
- Trend forecasting

### **7. Active Cases**
- Active cases over time
- Peak active cases
- Active cases by state
- Case resolution patterns

---

## 📈 Key Findings (Sample)

> Run notebook for complete analysis

✅ Total confirmed cases: 34M+  
✅ Total recoveries: 33M+  
✅ Total deaths: 442K+  
✅ Recovery rate: 98%+  
✅ Case fatality rate: 1.3%  
✅ Peak wave: April 2021  
✅ Most affected state: Maharashtra  
✅ Highest test positivity: 30%+ (2020)  

---

## 📊 Visualizations

- **Line Charts:** Daily cases, trends over time
- **Bar Charts:** State-wise distribution
- **Area Charts:** Stacked confirmed/recovered/deaths
- **Scatter Plots:** Cases vs tests
- **Histograms:** Case distribution
- **Heatmaps:** State-wise temporal patterns

---

## 💻 Code Examples

### **1. Load Data**
```python
import pandas as pd

df = pd.read_csv('covid_data.csv')
print(df.head())
print(df.describe())
```

### **2. State-Wise Analysis**
```python
state_cases = df.groupby('State')['Confirmed'].sum().sort_values(ascending=False)
print(state_cases.head(10))
```

### **3. Trend Analysis**
```python
df['Date'] = pd.to_datetime(df['Date'])
daily_cases = df.groupby('Date')['Confirmed'].sum()
daily_cases.plot(figsize=(14, 6), title='Daily COVID-19 Cases')
```

### **4. Recovery Rate**
```python
df['Recovery_Rate'] = (df['Recovered'] / df['Confirmed']) * 100
print(f"Average Recovery Rate: {df['Recovery_Rate'].mean():.2f}%")
```

---

## 🎓 Learning Outcomes

Master these concepts:
- ✅ Time-series data analysis
- ✅ Temporal pattern identification
- ✅ Geographic data analysis
- ✅ Statistical comparison
- ✅ Public health metrics
- ✅ Data storytelling
- ✅ Advanced visualizations

---

## 📊 Project Stats

| Metric | Value |
|--------|-------|
| **States Analyzed** | 28 |
| **Days Tracked** | 1000+ |
| **Total Cases** | 34M+ |
| **Data Points** | 28,000+ |

---

## 🚀 Future Enhancements

- [ ] Vaccination data integration
- [ ] Variant analysis
- [ ] Correlation with interventions
- [ ] Predictive modeling
- [ ] Interactive dashboard
- [ ] International comparison
- [ ] Demographic analysis

---

## 🤝 Contributing

Contributions welcome!
1. Fork repository
2. Create feature branch
3. Add improvements
4. Submit pull request

---

## 📝 License

MIT License - see LICENSE file

---

## 👨‍💻 Author

**Shubham Kadam**
- GitHub: [@ShubhamK-0904](https://github.com/ShubhamK-0904)
- LinkedIn: [Shubham Kadam](https://www.linkedin.com/in/shubham-kadam-b8856031a/)
- Email: shubham85kadam@gmail.com

---

<p align="center">
  <strong>⭐ If helpful, give it a star! ⭐</strong>
</p>

<p align="center">
  Made with ❤️ by Shubham Kadam | Last Updated: May 2026
</p>

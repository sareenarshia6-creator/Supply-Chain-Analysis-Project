# Supply-Chain-Analysis-Project

<div align="center">
  
  <h1>📦 End-to-End Supply Chain Delivery Performance Analysis</h1>
  <p>
    <strong>A comprehensive data analytics and machine learning project predicting and analyzing supply chain delivery bottlenecks, delays, and profitability impacts.</strong>
  </p>

  <p>
    <img src="https://img.shields.io/badge/Python-3.8%2B-blue" alt="Python Version" />
    <img src="https://img.shields.io/badge/Pandas-Data_Manipulation-150458" alt="Pandas" />
    <img src="https://img.shields.io/badge/Scikit_Learn-Machine_Learning-orange" alt="Scikit-Learn" />
    <img src="https://img.shields.io/badge/Matplotlib-Data_Visualization-green" alt="Matplotlib" />
  </p>
</div>

---

## 📝 Project Overview

In the global e-commerce sector, the supply chain is the backbone of customer satisfaction and profitability. The goal of this project is to perform an end-to-end data-driven analysis to identify the root causes of chronic late deliveries, quantify their financial impact, and establish a predictive framework for improvement.

Through rigorous Exploratory Data Analysis (EDA) and Machine Learning, this project dissects operational bottlenecks across multiple dimensions (regions, shipping modes, customer segments, and temporal patterns). A **Random Forest predictive model** was subsequently deployed to proactively flag high-risk orders before they enter the shipping phase.

### Key Highlights & Business Impact:
- **Bottleneck Detection:** Identified that **54.71%** of all orders fail to meet their promised delivery windows, putting **$2.1M** in profit at risk.
- **Root Cause Analysis:** Discovered that shipping mode misconfiguration (e.g., First Class shipping having a 100% delay rate) is the dominant operational failure.
- **Machine Learning Integration:** Built and optimized a Random Forest Classifier achieving **74% accuracy** in predicting late deliveries, enabling proactive customer communication and priority handling.
- **Actionable Reporting:** Generated automated KPIs and strategic recommendations to reduce the late delivery rate and safeguard the company's $7.5M profit base.

## 📊 Dataset

The dataset simulates a global e-commerce company's fulfillment records, containing highly detailed order, customer, product, and delivery attributes.

| Feature | Description |
| :--- | :--- |
| `Type` | Payment type (e.g., Debit, Transfer, Payment, Cash) |
| `Days for shipping (real)` | Actual number of days taken to ship the order |
| `Days for shipment (scheduled)` | Promised delivery window timeframe |
| `Late_delivery_risk` | Target variable: `1` indicates Late, `0` indicates On-time |
| `Order Region` | Geographic destination of the order (e.g., Central Africa, Western Europe) |
| `Shipping Mode` | Delivery tier chosen (First Class, Second Class, Standard, Same Day) |
| `Order Profit Per Order` | Net profit generated from the specific transaction |

*Note: The initial dataset underwent rigorous cleaning, dropping high-cardinality and irrelevant columns (like PII and redundant IDs) to isolate the 20 most impactful features representing 172,765 valid orders.*

## 🛠️ Tech Stack & Libraries

**Core Language:**
- **Python**: Primary programming language used for the entire analytical pipeline.

**Data Processing & NLP:**
- **Pandas**: Used for data ingestion, cleaning, handling missing values, and complex aggregations (GroupBys).
- **NumPy**: Leveraged for high-performance numerical computations and conditional logic (`np.where`).

**Data Visualization:**
- **Matplotlib & Seaborn**: Used to create a professional, customized reporting theme. Generated distribution charts, horizontal bar plots for bottleneck detection, and time-series line charts for temporal trends.

**Machine Learning & Predictive Modeling:**
- **Scikit-Learn (`sklearn`)**: Handled data splitting, model training using `RandomForestClassifier`, and performance evaluation (`accuracy_score`, `classification_report`).
- **Imbalanced-Learn (`imblearn`)**: Utilized `SMOTE` (Synthetic Minority Over-sampling Technique) to balance the skewed target classes before model training.

## ⚙️ Detailed Workflow & Steps

### 1. Data Cleaning & Preprocessing
Before extracting insights, the raw data was sanitized to ensure accuracy.
- **Feature Reduction:** Dropped uninformative columns (e.g., Customer Emails, Passwords, Product Images) and duplicated metrics (e.g., `Benefit per order`).
- **Filtering:** Removed canceled orders, as they do not generate valid delivery timeframes.
- **Feature Engineering:** Created new temporal features (`Order Processing Time`, `Delay in Days`, `Order Month/Hour`) by calculating the timedelta between purchase and actual shipping dates.

### 2. Profitability vs. Delay Analysis
Calculated the direct financial toll of inefficient supply chains.
- **Categorization:** Segmented orders into `Profit`, `Loss`, and `Break-even`.
- **Financial Risk Mapping:** Mapped delay days against total profit, revealing that the 18.7% loss-making share is disproportionately concentrated among delayed shipments, with $2.1M currently at risk.

### 3. Bottleneck Detection & Root Cause Analysis
Pinpointed exactly where the logistics chain was breaking down.
- **Regional Deep-Dive:** Identified Central Africa as the highest-delay region (58.7%).
- **Mode Analysis:** Discovered severe SLA failures in premium tiers (First Class at 100% delay, Second Class at 79.8%).
- **Time-Based Patterns:** Found substantial late delivery spikes during August, September (55.4%), and December (55.2%), indicating a lack of seasonal surge capacity.

### 4. Predictive Modeling (Random Forest)
Transitioned from historical reporting to future prediction.
- **Encoding:** Applied frequency encoding to high-cardinality categorical variables (like `Department Name` and `Order Region`) to keep the feature space manageable.
- **Class Balancing:** Addressed the natural imbalance in the dataset by synthesizing minority class records using SMOTE.
- **Model Training:** Trained a Random Forest Classifier to predict the `Late_delivery_risk` based on attributes available at checkout.
- **Evaluation:** Achieved an overall **74% Accuracy** and a strong **78% Precision** on late orders, ensuring the business can confidently trigger targeted interventions without excessive false alarms.

## 🚀 How to Run

1. Clone the repository to your local machine:
   ```bash
   git clone [https://github.com/your-username/supply-chain-analysis.git](https://github.com/your-username/supply-chain-analysis.git)
   cd supply-chain-analysis

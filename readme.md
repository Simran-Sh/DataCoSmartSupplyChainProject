# 📦 Supply Chain Analytics Project (PySpark)

![Python](https://img.shields.io/badge/Python-3.11-blue)
![PySpark](https://img.shields.io/badge/PySpark-3.5.1-orange)
![Java](https://img.shields.io/badge/Java-17-red)
![Pandas](https://img.shields.io/badge/Pandas-3.0-green)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.10-yellow)
![License](https://img.shields.io/badge/License-MIT-lightgrey)
![Status](https://img.shields.io/badge/Status-Active-success)

------------------------------------------------------------------------

## 🎯 Project Objective

The objective of this project is to build a scalable Supply Chain
Analytics workflow using **PySpark** to demonstrate:

-   Performance comparison between Pandas and PySpark
-   Handling medium-to-large datasets efficiently
-   End-to-end data ingestion, cleaning, transformation, and
    benchmarking
-   Environment debugging and production-ready setup practices

This project simulates real-world data engineering challenges on Windows
systems.

------------------------------------------------------------------------

## 🏗 Project Architecture

**Tech Stack Used:**

-   Python 3.11
-   PySpark 3.5.1
-   Java 17
-   Pandas
-   Matplotlib
-   VS Code + Jupyter Notebook

------------------------------------------------------------------------

## 📊 Datasets Used

1.  **DataCo Supply Chain Dataset**
    -   \~180K rows
    -   Order-level transactional data
2.  **Metadata Dataset**
    -   \~52 rows
    -   Documentation reference (not used for analytics)
3.  **Clickstream Logs Dataset**
    -   \~470K rows
    -   Website activity and page view logs

------------------------------------------------------------------------

## ⚙️ Environment Setup & Debugging Workflow

### 1️⃣ Initial Issue

Multiple Python installations caused:

-   PySpark failing to launch JVM
-   matplotlib corruption
-   Packages installing into wrong interpreter
-   Spark worker failing with `python3 not found`

### 2️⃣ Root Cause Identified

-   Microsoft Store Python conflicting with manual installation
-   PATH misconfiguration
-   VS Code using wrong interpreter
-   Spark defaulting to `python3` on Windows

### 3️⃣ Resolution Steps

-   Removed Microsoft Store Python
-   Disabled Windows App Execution Aliases
-   Standardized to Python 3.11.7
-   Installed pip using `ensurepip`
-   Installed stable PySpark 3.5.1
-   Configured Java 17 correctly with JAVA_HOME
-   Explicitly set:

``` python
os.environ["PYSPARK_PYTHON"] = r"E:\Softwares\python.exe"
os.environ["PYSPARK_DRIVER_PYTHON"] = r"E:\Softwares\python.exe"
```

-   Verified interpreter using:

``` python
import sys
print(sys.executable)
```

------------------------------------------------------------------------

## 🚀 Benchmarking Workflow

### Step 1: Load Data Using Pandas

``` python
pd.read_csv(...)
```

### Step 2: Load Data Using Spark

``` python
spark.read.csv(...)
```

### Step 3: Record Load Time

Used Python `time` module to capture execution duration.

### Step 4: Store Results in Spark DataFrame

``` python
spark.createDataFrame(...)
```

### Step 5: Convert to Pandas for Visualization

``` python
BenchmarkResultsSparkDf.toPandas()
```

### Step 6: Visualize Using Matplotlib

Bar chart comparison of:

-   Pandas Load Time
-   Spark Load Time

------------------------------------------------------------------------

## 📈 Key Findings

  Dataset              Rows            Observation
  -------------------- --------------- ------------------------------
  Small (52 rows)      Pandas Faster   Spark overhead dominates
  Medium (180K rows)   Comparable      Spark slightly faster
  Large (470K rows)    Spark Faster    Parallel execution advantage

### Insight:

-   Spark shows scalability benefits as data size increases.
-   Pandas performs better for small datasets due to lower startup
    overhead.

--

### Performance-Critical Aggregations
- Heavy aggregations were performed using optimized Spark functions:
  - `groupBy`
  - `avg`
  - `count`
- Metrics such as average delivery delay and late delivery counts were calculated.

**Outcome:**
- Efficient distributed aggregations on large datasets.
- No Python loops were used, ensuring optimal Spark execution.

---

### Spark Window Functions
- Spark Window Functions were implemented to perform advanced analytics without collapsing data.
- Calculated:
  - Running totals
  - Rolling averages
- Used `Window.partitionBy()` and `Window.orderBy()`.

**Outcome:**
- Enabled cumulative and rolling analysis while preserving row-level data.

---

### DAG Analysis & Optimization
- Spark execution plans were reviewed using **Spark UI (DAG Visualization)**.
- Shuffle operations, stages, and task distribution were analyzed.
- Resource utilization and execution flow were validated.

**Outcome:**
- Confirmed minimal shuffles and efficient resource usage.
- Validated Spark’s optimized execution model.

---

### Power BI Dashboard
**DAX Measures for**.
- Supply Chain Measures
- Clickstream Measures
- Rolling & Revenue Measures

**Supply Chain Measures**
```
Total Revenue = SUM(SupplyChainAgg[TotalSales])
```

```
Avg Delay Days = AVERAGE(SupplyChainAgg[AvgDelayDays])
```

```
Total Orders = SUM(SupplyChainAgg[OrderCount])
```

```
Revenue by Region = 
CALCULATE(
    [Total Revenue],
    ALLEXCEPT(SupplyChainAgg, SupplyChainAgg[OrderRegion])
)
```

```
% of Total Revenue = 
DIVIDE([Total Revenue], CALCULATE([Total Revenue], ALL(SupplyChainAgg)), 0)
```

**Clickstream Measures**

```
Total Clicks = SUM(ClickstreamUserAgg[TotalClicks])
```

```
Avg Time on Page (min) = AVERAGE(ClickstreamUserAgg[AvgTimeOnPageSec]) / 60
```

```
Engaged Users = COUNTROWS(ClickstreamUserAgg)
```

**Rolling & Revenue Measures**
```
7d Rolling Avg = AVERAGE(RollingSales7d[RollingAvgSales7d])
```

```
Daily Revenue = SUM(CumulativeRevenue[DailyRevenue])
```

```
Cumulative Revenue = SUM(CumulativeRevenue[CumulativeRevenue])
```

```
Total Cumulative Revenue = 
VAR LastDate = MAX(CumulativeRevenue[OrderDate])
RETURN CALCULATE(SUM(CumulativeRevenue[CumulativeRevenue]), CumulativeRevenue[OrderDate] = LastDate)
```

**Built the 3-Page Story**
- Supply Chain Performance by Region & Category
![SupplyChainOverView](SupplyChainOverView.png)

- User Engagement & Clickstream Analytics
![ClickStreamuSEReNGAGEMENT](ClickStreamuSEReNGAGEMENT.png)

- Revenue Trends & Delays
![RevenueTrendDelays](RevenueTrendDelays.png)

---

------------------------------------------------------------------------

## 🧠 Key Learnings

1.  Environment configuration is critical in data engineering.
2.  PATH conflicts can cause silent package mismatches.
3.  Always verify `sys.executable` when debugging.
4.  Use `python -m pip install` instead of `pip install` on Windows.
5.  Match Python and Spark versions carefully.
6.  Explicitly define `PYSPARK_PYTHON` on Windows systems.

------------------------------------------------------------------------

## 📌 Professional Takeaways

-   Understood Spark-Java-Python integration via Py4J.
-   Resolved cross-version interpreter conflicts.
-   Built reproducible benchmarking workflow.
-   Demonstrated scalability comparison between Pandas and Spark.
-   Strengthened debugging and environment stabilization skills.

------------------------------------------------------------------------

## 🔮 Future Enhancements

-   Add transformation benchmarks (GroupBy, Join, Aggregations)
-   Build Star Schema model
-   Export results to Power BI dashboard
-   Implement logging and modular pipeline structure

------------------------------------------------------------------------

## 📄 License

This project is licensed under the MIT License.

------------------------------------------------------------------------

# 🚀 Author

Simran Sharma\
Data Analytics & Data Engineering Enthusiast

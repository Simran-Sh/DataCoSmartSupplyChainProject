# 📦 Supply Chain Analytics Project (PySpark)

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

## ✅ Project Status

Environment Stable\
Spark Working\
Benchmarking Completed\
Ready for Advanced EDA and KPI Modeling

------------------------------------------------------------------------

# 🚀 Author

Simran Sharma\
Data Analytics & Data Engineering Enthusiast

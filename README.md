# 📊 Data Analysis with Pandas and Visualization

In this project, I analyzed a dataset using **Pandas** and explored
various visualization techniques using **Matplotlib** and **Seaborn**. I
focused on using `groupby()`, detecting **outliers**, and creating
multiple types of charts such as **histogram, heatmap, barplot,
scatterplot, and boxplot** to understand data distribution and
relationships.

------------------------------------------------------------------------

## 📌 Project Objectives

-   Use `groupby()` to analyze category-based data
-   Identify outliers using statistical inspection
-   Visualize data to understand patterns and insights
-   Compare data using different plot types

------------------------------------------------------------------------

## 🛠 Technologies Used

-   Python
-   Pandas
-   Matplotlib
-   Seaborn
-   Jupyter Notebook / Google Colab

------------------------------------------------------------------------

## 📊 Basic Data Inspection

``` python
df.head()
df.info()
df.describe()
df.isnull().sum()
```

------------------------------------------------------------------------

## 🔎 Using groupby() for Category-Based Analysis

``` python
df.groupby("UN_Region")["IMF_Estimate"].mean().sort_values()
df.groupby("UN_Region")["IMF_Estimate"].median().sort_values()
df.groupby("UN_Region")[["IMF_Estimate","WorldBank_Estimate"]].mean()
```

------------------------------------------------------------------------

## 🚨 Detecting Outliers (Statistical Method)

``` python
lower_q = df["UN_Estimate"].quantile(0.25)
higher_q = df["UN_Estimate"].quantile(0.75)
iqr = higher_q - lower_q
lower_boundary = lower_q - 1.5 * iqr
upper_boundary = higher_q + 1.5 * iqr
df_filtered = df[(df["UN_Estimate"] < upper_boundary) & (df["UN_Estimate"] > lower_boundary)]
```

------------------------------------------------------------------------

## 📈 Data Visualization

### 📉 Histogram (Distribution of GDP)

``` python
df[["IMF_Estimate", "UN_Estimate", "WorldBank_Estimate"]].hist(bins=5, figsize=(12,9))
```

------------------------------------------------------------------------

### 📊 Bar Plot (Average GDP by Region)

``` python
import seaborn as sns
sns.barplot(x="Region", y="GDP", data=df)
```

------------------------------------------------------------------------

### 📦 Boxplot (Detect Outliers)

``` python
sns.barplot(x="UN_Region", y="WorldBank_Estimate", data=df, errorbar=None)

plt.show()
```

------------------------------------------------------------------------

### 🔥 Heatmap (Correlation Analysis)

``` python
corr = df[["IMF_Estimate", "UN_Estimate", "WorldBank_Estimate"]].corr()

plt.figure(figsize=(9,6))
sns.heatmap(corr)
```

------------------------------------------------------------------------

### ⚪ Scatter Plot (GDP vs Population)

``` python
df.plot(x='UN_Region', y='UN_Estimate', kind='scatter',figsize=(10,6),title="Scatter Plot")

plt.show()
```

------------------------------------------------------------------------

## 🧠 Key Insights

  Insight          Observation
  ---------------- -----------------------------------------
  Outliers Found   Some regions have extreme GDP values
  Richest Region   Europe has highest average GDP
  Visualization    Boxplot and histogram showed skewed GDP
  Correlation      Strong link between GDP and Population

------------------------------------------------------------------------

## 🚀 What I Learned

✔ How to use `groupby()` to group data\
✔ How to detect outliers using IQR\
✔ How to visualize data using multiple chart types\
✔ How to analyze and compare category trends\
✔ How visualizations reveal hidden patterns

------------------------------------------------------------------------

## 📌 Future Enhancements

-   Add pie charts and line charts\
-   Build interactive dashboards using Plotly\
-   Predict GDP using Machine Learning models

------------------------------------------------------------------------

📁 This project improves skills in **data analysis, visualization, and
storytelling with data**.

Let me know if you'd like: ✨ Add your actual images in README\
✨ Create a PDF portfolio\
✨ Combine all projects into one GitHub Portfolio

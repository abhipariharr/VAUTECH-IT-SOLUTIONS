# VAUTECH IT SOLUTIONS – TASK 5

**Intern:** Abhishek Parihar  
**Intern ID:** VT26DS005  
**Domain:** Data Science
**Company:** VAUTECH IT SOLUTIONS  
**Mentor:** Vishal Rajbhar
 
**Task:** Statistical Interpretation & Insight Validation

---

## 📌 Objective

The objective of this task is to apply statistical methods to interpret the insights obtained from the dataset and validate whether the observed patterns are meaningful. This helps in understanding the data beyond visualizations by using numerical summaries and comparisons.

---

## 🛠 Tools Used

- Python  
- Pandas  
- NumPy  

---

## 📂 Dataset

- Dataset: Suicide Data (Cleaned)  
- Source:  
  https://raw.githubusercontent.com/MainakRepositor/Datasets/master/Suicide%20data.csv  

---

## 🔍 Statistical Analysis

In this task, statistical techniques were applied to analyze the dataset and validate insights obtained during exploratory data analysis.

---

### 📊 1. Gender-wise Comparison

df.groupby('sex')['suicides_no'].mean()
- This was used to compare the average number of suicides between males and females.

### 📊 2. Age Group Analysis

df.groupby('age')['suicides_no'].mean()
- This helped in identifying which age groups have higher average suicide counts.

### 📊 3. Year-wise Trend

df.groupby('year')['suicides_no'].sum()
- This provided total suicide counts for each year to understand how values change over time.

### 📊 4. Summary Statistics

df['suicides_no'].describe()
- This includes:

- - Mean (average value)

- - Minimum and maximum values

- - Standard deviation (variation in data)

### 📊 5. Variability of Data

df['suicides_no'].std()
- This shows how much the suicide numbers vary across the dataset.

### 📊 6. Correlation Analysis

df.corr(numeric_only=True)
- This helps in understanding relationships between numerical features like population, GDP, and suicide counts.

## Screenshots

### Gender Comparison
![Gender](images/gender_stats.png)

### Age Group Comparison
![Age](images/age_stats.png)

### Year-wise Data
![Year](images/year_stats.png)

### Summary Statistics
![Describe](images/describe_stats.png)

### Correlation Matrix
![Correlation](images/correlation.png)

## 📊 Key Observations

- There is a noticeable difference in suicide counts between different categories.

- Some age groups show higher average values compared to others.

- Suicide numbers vary across different years.

- The dataset shows variation in values, indicating spread in the data.

- Some numerical features have relationships with each other.
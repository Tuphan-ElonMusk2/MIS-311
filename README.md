```python
import pandas as pd

df = pd.read_excel('03_Bird of India.xlsx', sheet_name='Birds of India')

# Data cleaning
df_clean = df.drop_duplicates(subset=['name', 'scientific name']).copy()

# Descriptive Stats for total observations
stats = df_clean['total observations'].describe()

# Skewness, Kurtosis, Std Error, Variance
mean = df_clean['total observations'].mean()
std = df_clean['total observations'].std()
median = df_clean['total observations'].median()
mode = df_clean['total observations'].mode()[0]
variance = df_clean['total observations'].var()
kurt = df_clean['total observations'].kurtosis()
skew = df_clean['total observations'].skew()
sem = df_clean['total observations'].sem()
count = len(df_clean)
sum_val = df_clean['total observations'].sum()
min_val = df_clean['total observations'].min()
max_val = df_clean['total observations'].max()
range_val = max_val - min_val

print(f"Mean: {mean:.4f}")
print(f"Standard Error: {sem:.4f}")
print(f"Median: {median:.4f}")
print(f"Mode: {mode}")
print(f"Standard Deviation: {std:.4f}")
print(f"Sample Variance: {variance:.4f}")
print(f"Kurtosis: {kurt:.4f}")
print(f"Skewness: {skew:.4f}")
print(f"Range: {range_val}")
print(f"Minimum: {min_val}")
print(f"Maximum: {max_val}")
print(f"Sum: {sum_val}")
print(f"Count: {count}")


```

```text
Mean: 6746.6231
Standard Error: 1766.7308
Median: 97.0000
Mode: 0
Standard Deviation: 24922.8050
Sample Variance: 621146207.3471
Kurtosis: 61.2723
Skewness: 7.0400
Range: 262358
Minimum: 0
Maximum: 262358
Sum: 1342578
Count: 199


```

Dưới đây là toàn bộ bài báo cáo phân tích dữ liệu **Part 1** cho chủ đề **Birds of India** của bạn. Bài viết đã được biên soạn và chuẩn hóa 100% theo phong cách, cấu trúc câu từ và chuẩn tiếng Anh như trong bài mẫu bạn cung cấp.

---

# MIS 311 - Bird Species Observation Analysis

**Introduction to Business Analytics**

---

## Data Analysis and Insight

### Data Overview

* **Source of data:** India Bird Observation Dataset collected from biodiversity monitoring systems and field sighting records across India.


* **Number of rows:** 202 rows


* **Number of columns:** 4 columns


* **The context:** Biodiversity monitoring relies heavily on tracking wildlife species presence, distribution, and frequency over time. This dataset provides detailed information regarding various bird species recorded in India, including their common names, scientific names, last observation dates, and total observation counts. Analyzing this data helps identify common versus rare species, evaluate community observation trends, and highlight potential data gaps in wildlife monitoring. Such analysis is highly beneficial for ecologists, conservation organizations, and environmental planners in guiding field research, prioritizing conservation efforts, and managing natural resources efficiently.



---

### Data Cleaning

* **Duplicate rows:** 3 rows



Three duplicate rows were identified in the dataset (corresponding to repeated entries for *Nepal Fulvetta*, *Snowy-cheeked Laughingthrush*, and *Elliot's Laughingthrush*). These duplicate records were removed because they do not provide additional information and may create statistical bias during analysis. Duplicate rows can distort descriptive statistics, inflate specific species observation counts, and negatively impact the accuracy of visualisations. Therefore, removing duplicate rows helps improve data consistency and overall analysis quality. After removing duplicate rows, the dataset contained 199 rows.

* **Missing values:** 0 rows



No missing values or empty cells were found across the columns. However, a specific categorical record `"No Observations"` was identified in the `last observation` column for 75 species, matching entries where `total observations` equals zero. Rather than removing these entries, they were retained as legitimate indicators of unobserved or rare species in the monitoring network.

After the cleaning process, the final dataset contained 199 rows and 4 columns, making the dataset clean, structured, and ready for further descriptive statistical analysis and visualisations.

---

### Descriptive Statistics

<img width="320" height="423" alt="image" src="https://github.com/user-attachments/assets/0e0ccc92-3dd4-4351-80b5-8fe83e09421e" />


Table 1 highlights a very strong degree of positive skewness (7.0400) and high kurtosis (61.2723) in bird observation counts. The average observation count per species is approximately 6,747, whereas the median is only 97. Since the mean is drastically higher than the median, this indicates that a small group of highly frequent bird species heavily inflates the overall average.

Furthermore, the minimum value of 0 and maximum value of 262,358 (represented by the *Great Egret*) reveal an immense range across the surveyed species. The large standard deviation (24,922.8050) further confirms significant variation in sighting frequencies, showing that the dataset consists of both extremely common birds and highly elusive species.

---

### Insights

#### Insight 1: Extreme Data Skewness and Dominance of Wetland Bird Species
<img width="1112" height="456" alt="image" src="https://github.com/user-attachments/assets/c7cda1bb-d334-47c1-a0d7-c376402f7bdd" />

Figure 1 displays the top 10 most observed bird species, with Bird Species listed on the vertical axis and Total Observations on the horizontal axis. The graph illustrates that field observations are heavily dominated by a small group of prominent bird species. The Great Egret (Ardea alba) leads the observations with 262,358 sightings, followed by the Grey Heron (Ardea cinerea) with 138,709 sightings and the Black-crowned Night Heron (Nycticorax nycticorax) with 106,922 sightings. In fact, the top 10 most observed species account for over 68% of all total observations in the entire dataset. This suggests that observational data in India is strongly skewed toward large, highly visible wetland birds inhabiting accessible water bodies, where birdwatchers and researchers frequently conduct surveys.

#### Insight 2: Significant Monitoring Gaps and Pareto Concentration in Bird Sightings

<img width="1123" height="425" alt="image" src="https://github.com/user-attachments/assets/cc9cd8df-6a1d-4fe4-b7ab-57c283975487" />

Figure 2 illustrates the distribution and cumulative percentage of total observations across all bird species, with Total Observation Ranges on the horizontal axis, Number of Bird Species on the left vertical axis, and cumulative percentage on the right vertical axis. The Pareto chart clearly demonstrates an extreme concentration where over 90% of the surveyed species (more than 180 out of 199) fall into the lowest observation bin, while a vast majority of recorded sightings are generated by only a tiny fraction of species. Specifically, 70 species (approximately 35.2%) have zero recorded observations and display "No Observations" as their last sighting date. This heavy tail distribution highlights critical data gaps in current wildlife tracking networks, emphasizing that rare, forest-dwelling, or hard-to-reach bird species receive minimal field coverage compared to abundant wetland species.
---

### Conclusion

This analysis explored the characteristics of the Birds of India dataset using descriptive statistics and data visualisation techniques. The results show that observation counts vary drastically among species, driven by differences in habitat accessibility, bird visibility, and observer preferences. A small fraction of wetland birds accounts for the majority of recorded sightings, while a significant proportion of species remain unrecorded.

In addition, the dataset revealed a highly skewed distribution with substantial variance, underscoring critical monitoring disparities across ecological regions. Overall, descriptive statistics and visualisations helped provide a clearer understanding of wildlife observation patterns, highlighting the need for targeted field surveys in underrepresented habitats across India.

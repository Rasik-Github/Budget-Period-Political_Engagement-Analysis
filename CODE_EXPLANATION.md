# Complete Code Explanation for Budget Analysis

## Overview
This document explains every major part of the code, what it does, and how it relates to the findings in the paper.

---

## PART 1: DATA LOADING AND PREPARATION

### 1.1 Import Libraries
```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
from scipy import stats
```

**What it does:**
- `pandas`: Handles data tables (like Excel but in Python)
- `numpy`: Does math calculations
- `matplotlib`: Creates graphs
- `scipy.stats`: Does statistical tests

**Connection to paper:** These are the tools needed to perform all analysis described in the Methodology section.

---

### 1.2 Load Dataset
```python
df = pd.read_csv('combined_political_tweets - combined_political_tweets.csv')
```

**What it does:** Reads the CSV file containing 3,859 tweets from all parties

**Connection to paper:** This is the raw dataset mentioned in "Data Overview" section (4.1)

---

### 1.3 Parse Dates
```python
def parse_date(date_str):
    if pd.isna(date_str):
        return pd.NaT
    try:
        parsed = dateutil_parser.parse(str(date_str))
        if parsed.tzinfo is not None:
            parsed = parsed.replace(tzinfo=None)
        return parsed
    except:
        return pd.NaT

df['tweet_date'] = df['created_at'].apply(parse_date)
```

**What it does:**
1. Takes date string like "4/2/2024, 21:41:49"
2. Converts it to Python datetime object
3. Removes timezone to avoid errors
4. Returns `NaT` (Not a Time) if parsing fails

**Why necessary:** We need to filter tweets by date (April 28 - June 28)

**Connection to paper:** "The dataset was filtered to isolate tweets published during the critical budget period (April 28 – June 28)"

---

## PART 2: FILTERING FOR BUDGET PERIOD

### 2.1 Date Filter
```python
df_budget = df[
    (df['tweet_date'].notna()) &
    (
        ((df['tweet_date'].dt.month == 4) & (df['tweet_date'].dt.day >= 28)) |
        (df['tweet_date'].dt.month == 5) |
        ((df['tweet_date'].dt.month == 6) & (df['tweet_date'].dt.day <= 28))
    )
].copy()
```

**What it does:**
- Keeps only tweets with valid dates
- From April 28 onwards: `(month == 4) AND (day >= 28)`
- All of May: `(month == 5)`
- Up to June 28: `(month == 6) AND (day <= 28)`

**Result:** 3,859 tweets → 322 tweets

**Connection to paper:** "After applying temporal constraints, a total of 322 tweets were retained for analysis"

---

### 2.2 Party Classification
```python
df_budget['party_type'] = df_budget['folder_name'].apply(
    lambda x: 'New' if x in ['RSP', 'Janamat'] else 'Traditional'
)
```

**What it does:**
- If party is RSP or Janamat → label as "New"
- All other parties → label as "Traditional"

**Result:**
- New: 125 tweets (38.8%)
- Traditional: 197 tweets (61.2%)

**Connection to paper:** "197 tweets (61.2%) were attributed to Traditional Parties, while 125 tweets (38.8%) originated from New Parties"

---

## PART 3: CALCULATING ENGAGEMENT (NEI)

### 3.1 NEI Formula
```python
df_budget['NEI'] = (
    (1 * df_budget['favorite_count']) + 
    (2 * df_budget['retweet_count']) + 
    (3 * df_budget['reply_count'])
) / df_budget['followers_count'].replace(0, np.nan) * 1000
```

**What it does:**
1. Counts likes × 1
2. Counts retweets × 2 (more effort than liking)
3. Counts replies × 3 (most effort)
4. Divides by follower count (normalizes for account size)
5. Multiplies by 1000 (makes numbers readable)

**Example:**
- Tweet: 100 likes, 20 retweets, 10 replies
- Account: 50,000 followers
- NEI = (100 + 2×20 + 3×10) / 50,000 × 1000 = 3.4

**Connection to paper:** "The Normalized Engagement Index (NEI), which accounts for differences in follower counts, revealed a stark disparity between the two groups"

---

### 3.2 Remove Outliers (IQR Method)
```python
q1 = df_budget['NEI'].quantile(0.25)
q3 = df_budget['NEI'].quantile(0.75)
iqr = q3 - q1
upper_limit = q3 + 1.5 * iqr
df_budget['NEI'] = df_budget['NEI'].clip(upper=upper_limit)
```

**What it does:**
1. Q1 (25th percentile): 25% of tweets have NEI below this
2. Q3 (75th percentile): 75% of tweets have NEI below this
3. IQR = Q3 - Q1 (range of middle 50%)
4. Upper limit = Q3 + 1.5×IQR
5. Cap any values above upper limit

**Why necessary:** Viral tweets with extremely high engagement would skew the average

**Connection to paper:** "the IQR method was applied with an upper limit cap of 32.60"

---

## PART 4: STATISTICAL TESTING

### 4.1 Mann-Whitney U Test

```python
new_nei = df_budget[df_budget['party_type'] == 'New']['NEI'].dropna()
trad_nei = df_budget[df_budget['party_type'] == 'Traditional']['NEI'].dropna()
u_stat, p_value = stats.mannwhitneyu(new_nei, trad_nei, alternative='greater')
```

**What is Mann-Whitney U Test?**
A statistical test that compares two groups to see if one tends to have higher values than the other.

**How it works:**
1. Takes all NEI values from New parties
2. Takes all NEI values from Traditional parties
3. Ranks all values from lowest to highest
4. Calculates U-statistic (how often New party tweets rank higher)
5. Calculates p-value (probability this happened by chance)

**Interpreting U-statistic:**
- Maximum possible U = 106 × 190 = 20,140 (if every New tweet beats every Traditional tweet)
- Our U = 16,727.50 (83% of maximum)
- This means New party tweets rank higher in most comparisons

**What is p-value?**
The probability that the difference we see is just random luck.

- p < 0.05 means: Less than 5% chance this is random → **difference is REAL**
- p > 0.05 means: More than 5% chance this is random → **difference might be luck**

**Our result:**
- U = 16,727.50
- p < 0.0001 (less than 0.01%)
- **Conclusion:** New parties definitely have higher engagement (not random)

**Connection to paper:** "The test yielded a U-statistic of 16,727.50 with a p-value < 0.0001. This result is highly significant... providing strong statistical evidence that New Parties achieve superior normalized engagement"

---

## PART 5: BUDGET TOPIC ANALYSIS (TFS)

### 5.1 TFS Calculation
```python
budget_keywords = ['budget', 'tax', 'revenue', ..., 'बजेट', 'आर्थिक', ...]

def calculate_tfs(text):
    words = text.split()
    budget_word_count = 0
    for keyword in budget_keywords:
        budget_word_count += text.lower().count(keyword.lower())
    return (budget_word_count / len(words)) * 100

df_budget['tfs'] = df_budget['full_text'].apply(calculate_tfs)
```

**What it does:**
1. Defines 50+ budget keywords (English and Nepali)
2. For each tweet:
   - Splits tweet into words
   - Counts how many budget keywords appear
   - Calculates: (budget words / total words) × 100

**Example:**
- Tweet: "The new budget allocates funds for development" (7 words)
- Budget keywords found: "budget", "allocates", "funds", "development" (4 words)
- TFS = (4 / 7) × 100 = 57.14%

**Results:**
- Mean TFS = 2.13% (only 2.13% of words are budget-related on average)
- 100 tweets (31.1%) contain at least one budget keyword

**Connection to paper:** "The mean TFS across all 322 tweets was 2.13%, with a median of 0.00%. A total of 100 tweets (31.1%) contained at least one budget-related keyword"

---

### 5.2 Chi-Square Test for TFS
```python
df_budget['has_budget_content'] = df_budget['tfs'] > 0
contingency_table = pd.crosstab(df_budget['party_type'], df_budget['has_budget_content'])
chi2, p_value_chi, dof, expected = stats.chi2_contingency(contingency_table)
```

**What it does:**
1. Creates categories: Budget-focused (TFS > 0) vs General (TFS = 0)
2. Makes a 2×2 table:
   ```
              No Budget  Has Budget
   New             82          43
   Traditional    140          57
   ```
3. Tests if party type affects budget discussion likelihood

**What is Chi-Square Test?**
Tests if two categorical variables are independent or related.

**How to interpret:**
- p < 0.05: Variables are related (party type affects budget focus)
- p > 0.05: Variables are independent (party type doesn't affect budget focus)

**Our result:**
- χ² = 0.83
- p = 0.363
- **Conclusion:** Both party types discuss budget at similar rates

**Connection to paper:** "The resulting χ² = 0.83 with p = 0.363 indicates no statistically significant relationship between party type and budget topic focus"

---

## PART 6: KEY FINDINGS SUMMARY

### Finding 1: Engagement Difference is Real
**Code:** Mann-Whitney U test with p < 0.0001
**Paper:** "New Parties demonstrated substantially higher engagement efficiency, with a mean NEI of 18.28 and a median of 18.01 (n = 106). In contrast, Traditional Parties exhibited a mean NEI of 3.48 and a median of 1.01 (n = 190)"
**What it means:** New parties get 17.8× more engagement per follower

### Finding 2: Budget Focus is Similar
**Code:** Chi-Square test with p = 0.363
**Paper:** "The resulting χ² = 0.83 with p = 0.363 indicates no statistically significant relationship between party type and budget topic focus"
**What it means:** Both party types discuss budget equally (31% of tweets)

### Finding 3: The Paradox
**Conclusion:** New parties win on engagement NOT because they discuss budget more, but because they communicate better
**Paper:** "This decoupling of engagement success from topical focus is theoretically significant. New Parties achieve an 17.8-fold advantage in median NEI (18.01 vs. 1.01) despite discussing budget topics at statistically similar rates as Traditional Parties"

---

## ACCURACY AND ERROR CHECKING

### Data Quality Checks Performed:

1. **Date Parsing Success Rate:**
   - Successfully parsed 3,453 out of 3,859 tweets (89.5%)
   - Failed parses returned `NaT` and were excluded from analysis

2. **Missing Data Handling:**
   - Accounts with 0 followers: 26 tweets removed (can't calculate NEI)
   - Missing engagement counts: Set to 0 (reasonable assumption)

3. **Outlier Management:**
   - IQR method caps extreme values
   - Ensures typical behavior is analyzed, not viral anomalies

4. **Sample Size Validation:**
   - New parties: 106 tweets (sufficient for statistical testing)
   - Traditional parties: 190 tweets (sufficient for statistical testing)
   - Total: 296 valid NEI values

### Statistical Validity:

1. **Mann-Whitney U Test Assumptions:**
   - ✓ Independent observations (different tweets)
   - ✓ Ordinal/continuous data (NEI scores)
   - ✓ No assumption of normal distribution (non-parametric test)
   
2. **Chi-Square Test Assumptions:**
   - ✓ Independent observations
   - ✓ Expected frequencies > 5 in all cells
   - ✓ Categorical data

### Potential Sources of Error:

1. **Measurement Error:**
   - Follower counts may change over time (snapshot at scraping time)
   - Engagement counts may be incomplete for some tweets

2. **Sampling Bias:**
   - Analysis limited to budget period only
   - May not represent general communication patterns

3. **Classification Uncertainty:**
   - Janamat Party classified as "New" but may differ from RSP
   - Binary classification oversimplifies political landscape

---

## CONCLUSION

This code performs a rigorous statistical analysis comparing engagement metrics between new and traditional parties during Nepal's budget period. The Mann-Whitney U test (p < 0.0001) provides strong evidence that the engagement difference is real and not due to chance. The Chi-Square test (p = 0.363) shows both party types discuss budget equally. Together, these findings support the paper's conclusion that new parties achieve higher engagement through communication strategy rather than topic selection.

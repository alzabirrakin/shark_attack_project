# 🦈 Shark Attacks – Data Cleaning with Pandas

Ironhack Data Analytics Bootcamp · Mini project (December 2026)

**Team:** Muhammad Al Zabir Rakin, Laura Díaz Marugán, Ali Gasanov

**📽️ Presentation:** https://docs.google.com/presentation/d/1grRevMLgEb79BqZj2TfCp94uhA5qhwYk/edit?usp=sharing&ouid=102184970067348785167&rtpof=true&sd=true

---

## 📌 Project overview

We worked with the **Global Shark Attack File** (7,125 recorded shark incidents, 23 columns).
The raw data is very messy: mixed date formats, times written as text, inconsistent country names, typos and many missing values.

Our goals were to:
1. **Clean** the columns we need with pandas (strings, regex, missing values, new columns).
2. **Test two hypotheses** with the cleaned data.
3. **Turn the results into a business idea.**

---

## 💡 Business idea

We are a **safety company** that sells **insurance + protective equipment** for people who spend time in the ocean.

| Product | Based on | What it offers |
|---|---|---|
| 🛡️ **Smart insurance pack** | H1 | Coverage and price adapted to the **country, season and time of day** of the customer's activity: medical costs, extra monthly income in case of disability, financial support for the family. |
| 🎣 **Safety gear for high-risk activities** | H3 | Bite-resistant gloves and long-handled hook removers for fishing, floating catch bags for spearfishing, deterrent bands / protective sleeves for divers. |

> *"Protect yourself and your loved ones wherever you are, whatever you do and whenever you want."*

---

## 🔬 Hypotheses

| | Hypothesis | Owner |
|---|---|---|
| **H1** | Shark attacks happen more often in **summer** (June–August in the Northern Hemisphere, December–February in the Southern Hemisphere) **and** between **11:00 and 17:00** than at other times of the day. | Ali |
| **H3** | **Provoked** shark incidents mostly occur during certain activities (fishing, spearfishing, diving) rather than passive surface sports (swimming, surfing), so a notable share of incidents is behaviour- and gear-driven. | Rakin |
| Support | Cleaning of **Sex** and **Fatal Y/N** for the activity × fatality × gender analysis. | Laura |

---

## 🧹 Data cleaning

### General
- Dropped the two fully empty columns `Unnamed: 21` and `Unnamed: 22` (**before** renaming the columns).
- Standardised all column names: `strip()` → `lower()` → spaces replaced with `_`.
- No fully duplicated rows were found. No rows were deleted from the main table.

### H1 – Date, Country, Time (Ali)

| Column | Problem | Solution | New column |
|---|---|---|---|
| `date` | Many formats: `05-Oct-2003`, `Oct-1960`, `2024-07-04`, `1970s`, `No date` | Regex to find the month name (`Jan`…`Dec`, ignore case) → `map()` to a number; real dates via `pd.to_datetime(errors="coerce")`. 233 rows have no month. | `month` (1–12) |
| `country` | Same country written differently (`AUSTRALIA` / `Australia`), extra spaces, 50 missing | `str.strip().str.upper()` + list of southern-hemisphere countries | `hemisphere` (North / South) |
| `date` + `country` | Summer depends on month **and** hemisphere | Function applied row by row (`apply(axis=1)`) | `season` (summer / not summer) |
| `time` | 49.5% missing; formats like `11h00`, `1100hrs`, `1600`; words like `Afternoon`, `?` | Regex `^(\d{1,2})(?:h\|\d{2})` to extract the hour; words and values > 23 → NaN | `hour` (0–23), `time_period` (11-17 / other) |

### H3 – Type, Activity (Rakin)
- `type`: `strip()` + `upper()`; unclear values (`QUESTIONABLE`, `INVALID`, `UNCONFIRMED`, `UNVERIFIED`, `UNDER INVESTIGATION`, `?`, empty) → `UNKNOWN`.
- `activity`: `strip()` + `upper()`, missing values → `UNKNOWN`.
- 1,500+ unique activity texts grouped into 6 buckets with a keyword function → new column `activity_group`
  (Fishing, Spearfishing, Surfing/Board, Diving, Swimming/Bathing, Paddling/Kayaking, + Other / Unknown).

### Sex & Fatality (Laura)
- Cleaned in **new columns** (`sex_clean_LDM`, `fatal_y/n_LDM`); the original columns were kept.
- `strip()` + `upper()`; the numeric value `2017` was converted to text first so it would not be lost.
- Values that are not M/F or Y/N (`?`, `N`, `M F`, `LLI`, `UNKNOWN`, `NQ` …) → `NA` (not dropped).
- 21 repeated case numbers were flagged for review.

---

## 📊 Results

### H1 – Season & time of day ✅ supported

| | Average attacks | Comparison |
|---|---|---|
| **Summer** | 942 per month | **≈ 2×** more |
| Rest of the year | 452 per month | |
| **11:00–17:00** | 277 per hour | **≈ 4×** more |
| Other hours | 67 per hour | |

We compare **averages** (summer = 3 months vs. 9 months; 11–17 = 6 hours vs. 18 hours), not totals, so the comparison is fair.
The busiest hour is **11:00** (317 attacks).

### H3 – Activity vs. provoked attacks ✅ supported
- **Fishing, spearfishing and diving/snorkeling** account for **89.7%** (429 of 478) of all provoked attacks.
- **Fishing alone** causes **63.0%** of provoked cases (301 attacks), and **53.2%** of all fishing incidents are provoked, compared to only 1.5% for surfing and 1.4% for swimming.

---

## ⚠️ Limitations
- Only **~40%** of the records have an exact hour, so the time analysis uses fewer rows.
- More attacks in summer or at midday may simply mean **more people are in the water** at those times. We have no data on exposure.
- Hemisphere is decided by country. Countries in both hemispheres (e.g. Indonesia, Ecuador) were counted as North for simplicity.
- Many old records are incomplete or not verified.

---

## 📁 Repository structure

```
data-cleaning-pandas/
├── README.md
├── shark_attacks.ipynb             # Full notebook: cleaning + analysis (H1, H3, sex/fatality)
├── data/
│   └── Shark_atacks_file.xls       # Raw data
├── output/
│   └── sharks_with_h1_columns.csv  # Table with the new H1 columns
├── images/
│   ├── attacks_per_month.png
│   └── attacks_per_hour.png
└── slides/
    └── presentation.pdf
```

## ▶️ How to run
1. Open `shark_attacks.ipynb` in Jupyter or Google Colab.
2. Upload `Shark_atacks_file.xls` and update the path in the first cell if needed.
3. Run the cells in order (**Runtime → Run all** in Colab).

**Libraries:** `pandas`, `matplotlib`, `xlrd` (to read `.xls`).

---

## 🛠️ Skills practiced
pandas · string methods · regular expressions · missing values · `apply()` with custom functions · `groupby` / `agg` · `value_counts` · matplotlib · teamwork with Git & GitHub

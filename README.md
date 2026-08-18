# 🏨 AtliQ Hotels — Exploratory Data Analysis

An end-to-end Python EDA project analyzing booking, occupancy, and revenue performance across AtliQ Hotels' portfolio — covering data cleaning, outlier handling, date/format standardization, multi-table merging, and business-insight generation using pandas.

---

## 📌 Overview

Unlike a purely descriptive summary, this project takes raw, messy hotel-industry data — inconsistent date formats, missing capacity values, invalid guest counts, revenue outliers — and turns it into a clean, merged, analysis-ready dataset. From there it answers the kind of questions a hotel revenue-management or ops team would actually ask: which room types and cities perform best, when occupancy peaks, and which properties and platforms drive the most revenue.

---

## 🎯 Business Problem

AtliQ Hotels operates 25 properties across 4 cities with 4 room categories, generating well over 130,000 individual booking records. Without consolidation, it's hard to answer: which cities and room classes have the strongest occupancy, whether weekday or weekend demand is stronger, which hotels and booking platforms generate the most revenue, and how guest ratings vary by location.

## 🎯 Goal of the Analysis

- Clean and validate raw booking data (invalid guest counts, revenue outliers, missing capacity)
- Standardize inconsistent date formats across multiple source files
- Merge booking, hotel, room, and calendar data into a unified analytical view
- Calculate occupancy percentage by room category, city, and day type
- Quantify revenue by city, month, property, and booking platform
- Analyze guest ratings by city

---

## 🧹 Data Cleaning Highlights

Real hospitality data is messy, and this project handles it explicitly rather than assuming it's clean:

| Issue | Fix |
|---|---|
| Negative/zero guest counts | Filtered out invalid rows (`no_guests <= 0`) |
| Revenue outliers | Removed bookings beyond mean ± 3 standard deviations |
| Missing `capacity` values | Imputed with the column median |
| Records where bookings exceeded capacity | Identified and filtered as data errors |
| Inconsistent date formats across files (`1/5/2022`, `13-05-22`, `01-May-22` all appearing in different columns/files) | Standardized with explicit `pd.to_datetime` formats per source, including mixed-format parsing where multiple patterns exist in the same column |

One specific catch worth calling out: two of the source files represented the same dates with different zero-padding (`1-May-22` vs `01-May-22`). A naive string-based join between them silently dropped ~29% of rows with no error — fixed by converting both sides to proper `datetime` before merging.

---

## 📊 Key Insights

**Occupancy**
- Weekend occupancy (**73.96%**) is substantially higher than weekday occupancy (**51.81%**)
- Delhi leads in average occupancy (**61.5%**), followed by Hyderabad (58.1%), Mumbai (57.9%), and Bangalore (56.3%)
- Occupancy is fairly consistent across room classes, with Presidential suites slightly ahead (~59.3%) of Standard, Elite, and Premium (~58%)

**Revenue**
- Mumbai generates the highest total revenue (₹668.6M), well ahead of Bangalore (₹420.4M), Hyderabad (₹325.2M), and Delhi (₹294.4M)
- Revenue held steady month over month (May–July 2022 each ~₹550–580M)
- Atliq Exotica and Atliq Palace are the top-earning properties; Atliq Seasons trails well behind the rest

**Guests & Platform**
- "Others" and MakeMyTrip-style aggregator platforms account for the largest share of bookings, followed by direct online booking
- Average guest ratings range narrowly between 3.4–3.8 across cities, with Delhi rated highest

---

## 🛠️ Tech Stack

- **Python / pandas** — data loading, cleaning, transformation, and aggregation
- **Jupyter Notebook** — analysis environment
- **Matplotlib (via pandas `.plot()`)** — bar and pie chart visualizations

## 📁 Datasets

| File | Description |
|---|---|
| `fact_bookings.csv` | ~134K individual booking-level records (guests, revenue, ratings, platform, dates) |
| `fact_aggregated_bookings.csv` | Daily aggregated bookings and capacity by property and room category |
| `dim_hotels.csv` | 25 properties with city and category (Luxury / Business) |
| `dim_rooms.csv` | Room category → room class mapping (RT1–RT4 → Standard, Elite, Premium, Presidential) |
| `dim_date.csv` | Calendar dimension with month, week number, and weekday/weekend flag |
| `new_data_august.csv` | A later data drop used to demonstrate appending new records to the existing analysis |

---

## 📂 Project Structure

```
├── Atliq_Hotels_EDA.ipynb
└── datasets/
    ├── fact_bookings.csv
    ├── fact_aggregated_bookings.csv
    ├── dim_hotels.csv
    ├── dim_rooms.csv
    ├── dim_date.csv
    └── new_data_august.csv
```

## ▶️ Running Locally

```bash
git clone https://github.com/Prerak7999/Atliq_Hotels_EDA.git
cd Atliq_Hotels_EDA
pip install pandas jupyter matplotlib
jupyter notebook Atliq_Hotels_EDA.ipynb
```

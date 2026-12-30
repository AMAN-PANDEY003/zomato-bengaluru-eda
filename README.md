# 🍽️ Bengaluru Restaurant Ratings: Zomato EDA

## 📌 Project Overview
An exploratory analysis of **51,700+ Zomato listings** in Bengaluru to examine how delivery options, table booking, location, dining format, and meal cost relate to customer ratings.

* **Dataset Source:** [Zomato Bangalore Restaurants on Kaggle](https://www.kaggle.com/datasets/rishikeshkonapure/zomato) *(place `zomato.csv` in your local root folder to run)*
* **Tools Used:** Python (`Pandas`, `NumPy`, `Matplotlib`, `Seaborn`), Jupyter Notebook

---

## 🧹 Data Cleaning & Preprocessing
* **Feature Selection:** Kept 10 relevant columns and renamed `approx_cost(for two people)`, `listed_in(type)`, and `rate` for clarity.
* **Deduplication:** Removed **16,706** duplicate rows, leaving **35,011** unique listings.
* **Missing & Invalid Entries:** Dropped rows missing `rating`, `cost_for_two`, or `location`, filtered out `'NEW'` and `'-'` ratings, and imputed missing `rest_type` and `cuisines` as `'Unknown'` (**29,751** clean records).
* **Formatting:** Converted ratings to `float`, stripped commas from `cost_for_two` to cast as `int`, and mapped `online_order` and `book_table` to binary (`1`/`0`).

---

## 📊 Key Findings & Visuals

### 1. Online Delivery vs. Table Booking Impact
* Roughly **65% (19,277)** of restaurants support online delivery, while fewer than **20% (5,314)** offer table reservations.
* Venues with **table booking** achieve a higher median rating (**4.2**) than those without (**3.7**).

### 2. Top Food Hubs in Bengaluru
* Among neighborhoods with **100+ listings**, **Lavelle Road (4.18)**, **St. Marks Road (4.10)**, and **Koramangala 5th Block (4.10)** rank highest in average rating.

![Top 10 Bengaluru Food Hubs](images/barplot3.png)

### 3. Dining Formats & Service Types
* **Quick Bites (9,492)** and **Casual Dining (7,153)** lead in restaurant count, while **Delivery** and **Dine-out** dominate service categories.
* Sit-down experiences like **Casual Dining, Bar** and **Cafes** earn median ratings around **4.0+**, outperforming **Quick Bites** (~3.5–3.6).

![Top 10 Restaurant Types](images/barplot.png)

![Restaurant Service Types](images/barplot2.png)

### 4. Meal Cost Distribution
* Approximate cost for two is right-skewed around a **₹500 median**, with most listings falling between **₹300 and ₹800**.

![Cost for Two Distribution](images/histplot.png)

---

## 📁 Repository Structure
```text
zomato-bengaluru-eda/
├── images/
│   ├── barplot.png
│   ├── barplot2.png
│   ├── barplot3.png
│   └── histplot.png
├── notebooks/
│   └── zomato-bengaluru-eda.ipynb
├── .gitignore
├── requirements.txt
└── README.md
```

---

## 🚀 How to Run Locally
1. Clone the repository:
   ```bash
   git clone https://github.com/AMAN-PANDEY003/zomato-bengaluru-eda
   ```
2. Download `zomato.csv` from Kaggle into the root project folder.
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Open `notebooks/zomato-bengaluru-eda.ipynb` and run all cells.

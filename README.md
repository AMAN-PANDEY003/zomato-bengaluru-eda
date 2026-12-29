🍽️ Zomato Bengaluru Restaurants: Data Cleaning & EDA




An end-to-end Data Cleaning & Exploratory Data Analysis (EDA) project examining 51,717 restaurant listings across Bengaluru, India, to uncover what drives customer ratings, pricing patterns, and neighborhood dining trends.

📊 At a Glance (Dataset Transformation)


Metric	Raw Dataset	Cleaned Dataset
Total Listings
	51,717 rows	29,751 unique rows
Features
	17 columns	10 focused features
Missing / Corrupted Values
	~7,700+ nulls & text strings ('NEW', '-')	0 nulls (100% clean)

📊 At a Glance (Dataset Transformation)Export to Sheets

🔍 Key Insights

• 📱 Online Delivery vs. Table Booking: Roughly 65% of Bengaluru restaurants offer online delivery, while fewer than 20% offer table booking. However, restaurants with table booking achieve noticeably higher median ratings (4.2 vs. 3.7).
• 📍 Volume vs. Quality by Neighborhood: BTM has the highest sheer volume of restaurants (driven by budget quick-service spots), whereas hubs like Lavelle Road (4.18), St. Marks Road (4.10), and Koramangala 5th Block (4.10) lead in customer ratings.
• 🏪 Dining Formats: Quick Bites and Casual Dining dominate market share, while experience-driven venues like Cafes and Casual Dining, Bars earn stronger ratings.
• 💰 Pricing & Top Chains: Meal costs for two are heavily right-skewed around a ₹500 median, and everyday cafe/bakery chains (Cafe Coffee Day, Onesta, Empire Restaurant) hold the largest outlet footprint across the city.

🛠️ Project Workflow

1. Feature Selection & Renaming (zomato-bengaluru-eda.ipynb)
	• Filtered out noisy or redundant columns (url, address, phone, dish_liked, reviews_list, menu_item, listed_in(city)).
	• Standardized column names (cost_for_two, service_type, rating) for cleaner code.
2. Data Cleaning & Type Conversion
	• Dropped 16,706 duplicate entries.
	• Removed rows missing critical target variables (rating, cost_for_two, location) and imputed minor missing text values (rest_type, cuisines) with 'Unknown'.
	• Parsed text-formatted numbers ('4.1/5', 'NEW', '-', '1,200') into float and int types, and mapped binary columns (online_order, book_table) to 1 and 0.
3. Exploratory Data Analysis (EDA)
	• Built univariate and bivariate visualizations (countplots, histograms with KDE, horizontal bar charts, and sorted box plots) to answer key business questions.

💻 Tech Stack

• Language: Python 3
• Libraries: pandas, numpy, matplotlib, seaborn
• Environment: Jupyter Notebook / VS Code

📂 Dataset

The raw dataset (zomato.csv, ~547 MB) exceeds GitHub's 100 MB file limit and is excluded via .gitignore. You can download it directly from Kaggle:
• 🔗 [Zomato Bangalore Restaurants Dataset (Kaggle)](https://kaggle.com)

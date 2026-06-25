# Horizon TechX Data Analytics Internship Project

## Overview

This project was completed as part of the Horizon TechX Data Analytics Internship Program.

The objective of this project is to demonstrate a complete Data Analytics workflow including:

* Web Scraping
* Data Cleaning
* Exploratory Data Analysis (EDA)
* Data Visualization
* Sentiment Analysis

The dataset was collected from the public website "Books to Scrape" using Python and BeautifulSoup. Data from all available pages was extracted, resulting in a dataset of approximately 1000 books.

---

## Project Structure

```text
HORIZONTECHX_PROJECT/
│
├── data/
│   ├── raw_scraped_books.csv
│   └── processed_books.csv
│
├── notebooks/
│   ├── 01_web_scraping.ipynb
│   ├── 02_exploratory_analysis.ipynb
│   ├── 03_data_visualization.ipynb
│   └── 04_sentiment_analysis.ipynb
│
├── reports/
│   └── figures/
│       ├── price_distribution.png
│       ├── rating_distribution.png
│       ├── rating_vs_price.png
│       ├── price_by_rating_boxplot.png
│       ├── top10_expensive_books.png
│       └── sentiment_distribution.png
│
├── requirements.txt
├── README.md
└── .gitignore
```

---

## Technologies Used

* Python
* BeautifulSoup
* Requests
* Pandas
* Matplotlib
* Seaborn
* TextBlob
* Jupyter Notebook
* Git & GitHub

---

## Task 1: Web Scraping

Collected book data from the Books to Scrape website using BeautifulSoup.

Extracted Information:

* Book Title
* Price
* Rating
* Availability Status

Output:

* raw_scraped_books.csv

Dataset Size:

* Approximately 1000 books scraped from 50 pages

---

## Task 2: Exploratory Data Analysis (EDA)

Performed:

* Data Cleaning
* Price Conversion
* Rating Mapping
* Missing Value Analysis
* Statistical Analysis

Insights Generated:

* Total Books Analyzed
* Average Book Price
* Highest Book Price
* Lowest Book Price
* Median Book Price
* Rating Distribution
* Top 10 Most Expensive Books

Output:

* processed_books.csv

---

## Task 3: Data Visualization

Created visualizations to identify trends and patterns in the dataset.

Charts Created:

1. Price Distribution
2. Rating Distribution
3. Average Price by Rating
4. Price Distribution by Rating (Box Plot)
5. Top 10 Most Expensive Books

Outputs:

* price_distribution.png
* rating_distribution.png
* rating_vs_price.png
* price_by_rating_boxplot.png
* top10_expensive_books.png

---

## Task 4: Sentiment Analysis

Applied TextBlob sentiment analysis on book titles.

Sentiment Categories:

* Positive
* Negative
* Neutral

Visualization:

* Sentiment Distribution

Output:

* sentiment_distribution.png

---

## Key Results

* Scraped approximately 1000 book records from a public website.
* Cleaned and transformed raw data into an analysis-ready dataset.
* Identified pricing and rating trends using statistical analysis.
* Created multiple visualizations to communicate insights effectively.
* Applied Natural Language Processing (NLP) techniques using TextBlob.

---

## How to Run

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Launch Jupyter Notebook

```bash
jupyter notebook
```

### Run Notebooks in Order

1. 01_web_scraping.ipynb
2. 02_exploratory_analysis.ipynb
3. 03_data_visualization.ipynb
4. 04_sentiment_analysis.ipynb

---

## Skills Demonstrated

* Web Scraping
* Data Cleaning
* Exploratory Data Analysis
* Data Visualization
* Natural Language Processing
* Git & GitHub
* Python Programming

---

## Author

Vedanshi Awasthi

Data Analytics Intern

Horizon TechX Internship Program

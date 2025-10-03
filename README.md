# Netflix Dataset Analysis

## Internship Details

- **Intern Name:** Roni Seikh  
- **University:** Brainware University  
- **Organization:** Edunet Foundation (VOIS for Tech Program, in collaboration with Vodafone Idea Foundation)  
- **Internship Duration:** 10th September 2025 – 8th October 2025  
- **Project Type:** Major Project of Internship  

---

## Project Overview

The **Netflix Dataset Analysis** project explores, preprocesses, and analyzes Netflix’s content library to uncover trends in:

- Content type distribution (Movies vs TV Shows)  
- Yearly content addition trends  
- Genre popularity and trends  
- Country-wise contribution of content  
- Audience ratings distribution  
- Duration and season analysis for Movies and TV Shows  

The project aims to provide insights into Netflix’s content acquisition strategies, audience targeting, and international reach.

---

## Objectives

- Understand the distribution of Movies and TV Shows on Netflix.  
- Identify the top genres and analyze their yearly growth.  
- Determine which countries contribute most content.  
- Analyze audience ratings and duration trends for Movies and TV Shows.  
- Derive actionable insights on Netflix’s content strategy and global focus.

---

## Dataset Description

- **Source:** Netflix Dataset (CSV format)  
- **Rows:** 7,789  
- **Columns:** 11 (`Show_Id, Category, Title, Director, Cast, Country, Release_Date, Rating, Duration, Type, Description`)  

**Features:**  
- `Category`: Movie or TV Show  
- `Type`: Genre(s) of the content  
- `Country`: Origin of the content  
- `Release_Date`: Date of release  
- `Rating`: Audience maturity rating  
- `Duration`: Movie duration in minutes or number of seasons for TV Shows  

---

## Methodology

### Data Preprocessing
- Handled missing values for categorical columns (`Director`, `Cast`, `Country`) by imputing `"Unknown"`.  
- Extracted release year from `Release_Date` for trend analysis.  
- Converted `Duration` to numeric for statistical analysis.  
- Cleaned `Category` column to remove whitespace and inconsistencies.  

### Exploratory Data Analysis (EDA)
- Examined Movies vs TV Shows distribution.  
- Visualized yearly content addition trends.  
- Identified and visualized the top 15 genres on Netflix.  
- Analyzed country-wise content contribution.  
- Evaluated audience rating distribution.  
- Studied duration distribution of Movies and number of seasons for TV Shows.  
- Analyzed yearly trends for top genres.  

---

## Key Findings

- Movies dominate the catalog (~75%), with TV Shows comprising ~25%.  
- Most movies are between 90–120 minutes, peaking around 100 minutes.  
- TV Shows mostly have only one season.  
- The United States, India, and the United Kingdom are the top content contributors.  
- International Movies, Dramas, and Comedies are the most prevalent genres.  
- `"TV-MA"` and `"TV-14"` are the most frequent audience ratings.  
- Content additions peaked in 2019, followed by a decline in 2020–2021.  

---

## Tools & Technologies Used

- **Data Analysis:** Python, Pandas  
- **Visualization:** Matplotlib, Seaborn  
- **Other:** Collections (`Counter`) for genre frequency analysis  

---

## Conclusion

The Netflix Dataset Analysis provides insights into Netflix’s global content strategy, genre focus, and audience targeting. The project demonstrates the ability to clean, preprocess, and analyze real-world datasets and derive actionable business insights.  

This project forms the major project of the internship under Edunet Foundation’s VOIS for Tech program and contributes significantly to understanding data-driven content strategies.

---

## Acknowledgments

- Edunet Foundation and VOIS for Tech Program for mentorship and guidance.  
- AICTE and Vodafone Idea Foundation for providing the learning platform and resources.  
- Special thanks to the assigned mentor for guidance throughout the internship project.

## 📬 Contact

Want to collaborate or connect?

- 🔗 [LinkedIn](https://www.linkedin.com/in/roniseikh)
- 🐙 [GitHub](https://github.com/Roni-Seikh)

---

> Data Clean & Analysis with ❤️ by Roni Seikh
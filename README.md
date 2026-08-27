# 🎬 Netflix Exploratory Data Analysis (EDA)

A complete **Exploratory Data Analysis (EDA)** project on the Netflix Movies and TV Shows dataset — uncovering content trends, viewing patterns, and platform growth over the years using Python's data science stack.

---

## 📖 Project Overview

Netflix hosts thousands of movies and TV shows across genres, countries, and release years. This project dives into the Netflix catalog dataset to explore **what kind of content Netflix offers, how it has evolved over time, and what patterns emerge** from content type, country of origin, ratings, genres, and more.

The goal is to turn raw tabular data into clear, visual, and actionable insights using standard Python EDA techniques — from data cleaning to correlation analysis.

---

## 🎯 Objectives

- 🔍 Understand the structure and quality of the Netflix dataset
- 🧹 Identify and handle missing/inconsistent data
- 📊 Analyze content distribution by type, country, rating, and genre
- 📅 Study release year trends and Netflix's content growth over time
- 🎭 Explore top-performing directors and actors
- 💡 Derive meaningful, data-backed insights about Netflix's catalog

---

## 📂 Dataset Description

The dataset used is the **Netflix Movies and TV Shows Dataset**, containing metadata for titles available on the platform.

| Column | Description |
|---|---|
| `show_id` | Unique identifier for each title |
| `type` | Movie or TV Show |
| `title` | Name of the title |
| `director` | Director(s) of the title |
| `cast` | Main cast members |
| `country` | Country of production |
| `date_added` | Date the title was added to Netflix |
| `release_year` | Year the title was originally released |
| `rating` | Content/age rating |
| `duration` | Duration (minutes for movies, seasons for TV shows) |
| `listed_in` | Genre(s)/category |
| `description` | Short summary of the title |

---

## ✨ Features

- ✅ End-to-end EDA workflow — from raw data to insights
- ✅ Clean, well-commented Python script (`eda_analysis.py`)
- ✅ Automatically generated visualizations saved to `outputs/`
- ✅ Summary report (`report.pdf`) with key findings
- ✅ Beginner-friendly structure — easy to follow and reproduce

---

## 🛠️ Technologies Used

| Tool | Purpose |
|---|---|
| **Python** | Core programming language |
| **Pandas** | Data manipulation and cleaning |
| **NumPy** | Numerical computations |
| **Matplotlib** | Data visualization |
| **Seaborn** | Statistical & aesthetic visualizations |

---

## 🔄 Project Workflow

1. 📥 Import Libraries
2. 📂 Load Dataset
3. 🔎 Dataset Overview
4. 📊 Statistical Summary
5. 🧩 Missing Value Analysis
6. 🧹 Data Cleaning
7. 🎬 Content Type Analysis
8. 🌍 Country-wise Analysis
9. 🔞 Ratings Analysis
10. 📅 Release Year Analysis
11. 🎭 Genre Analysis
12. ⏱️ Movie Duration Analysis
13. 🎬 Director Analysis
14. 🌟 Actor Analysis
15. 🔗 Correlation Analysis
16. 💡 Insights
17. ✅ Conclusion

---

## 📊 Visualizations Included

All visualizations are auto-generated and saved to the `outputs/` folder:

| Visualization | File |
|---|---|
| Missing Values Heatmap | `missing_values.png` |
| Content Type Distribution (Movies vs TV Shows) | `content_type.png` |
| Top 10 Countries by Content | `top_countries.png` |
| Ratings Distribution | `ratings.png` |
| Content Added Over the Years | `release_year.png` |
| Top Genres | `genres.png` |
| Movie Duration Distribution | `duration.png` |
| Top Directors on Netflix | `top_directors.png` |

---

## 💡 Key Insights

- 📌 Netflix's catalog is **dominated by Movies**, though TV Shows have grown steadily in recent years.
- 📌 The **United States, India, and the United Kingdom** are the top content-producing countries.
- 📌 A significant spike in content additions occurred between **2018–2020**.
- 📌 **TV-MA** and **TV-14** are the most common content ratings, indicating a mature-audience skew.
- 📌 **Drama, International Movies, and Comedy** are among the most frequent genres.
- 📌 A notable percentage of records have **missing `director` and `cast` values**, especially for older titles.

> 📝 *Full detailed insights are available in `report.pdf`.*

---

## 🗂️ Project Structure

```
EDA_Netflix_Project/
│
├── dataset/
│   └── netflix_titles.csv
│
├── outputs/
│   ├── missing_values.png
│   ├── content_type.png
│   ├── top_countries.png
│   ├── ratings.png
│   ├── release_year.png
│   ├── genres.png
│   ├── duration.png
│   └── top_directors.png
│
├── eda_analysis.py
├── requirements.txt
├── README.md
└── report.pdf
```

---

## ⚙️ Installation

Clone the repository and install the required dependencies:

```bash
# Clone the repository
git clone https://github.com/<your-username>/EDA_Netflix_Project.git

# Navigate into the project folder
cd EDA_Netflix_Project

# Install dependencies
pip install -r requirements.txt
```

**`requirements.txt`** should include:

```
pandas
numpy
matplotlib
seaborn
```

---

## ▶️ How to Run

1. Make sure the dataset `netflix_titles.csv` is placed inside the `dataset/` folder.
2. Run the analysis script:

```bash
python eda_analysis.py
```

3. All generated charts will be saved automatically to the `outputs/` folder.

---

## 📈 Expected Output

After running the script, you should get:

- ✅ Console output with dataset summary, null value counts, and statistics
- ✅ 8 visualization images saved in `outputs/`
- ✅ A cleaned dataset ready for further analysis or modeling
- ✅ Console-printed key insights

---

## 🎓 Learning Outcomes

Through this project, you will practice:

- Real-world **data cleaning** and handling missing values
- Performing **univariate and multivariate analysis**
- Creating **meaningful visualizations** with Matplotlib & Seaborn
- Translating raw data into **business-relevant insights**
- Structuring a **professional, reproducible data analysis project**

---

## 🚀 Future Improvements

- 🔮 Build an interactive dashboard using **Streamlit** or **Power BI**
- 🤖 Add a **recommendation system** based on genre/cast similarity
- 🌐 Deploy insights as a **web app**
- 📊 Include **time-series forecasting** of content additions
- 🧠 Perform **NLP-based analysis** on the `description` column

---

## 👤 Author

**Your Name**
📧 your.email@example.com
🔗 [GitHub](https://github.com/<your-username>) • [LinkedIn](https://linkedin.com/in/<your-profile>)

---

## 📄 License

This project is licensed under the **MIT License** — feel free to use, modify, and share with attribution.

---

<p align="center">⭐ If you found this project helpful, consider giving it a star on GitHub! ⭐</p>

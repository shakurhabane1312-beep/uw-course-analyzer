# UW-Madison Course Review Analyzer

A data science project analyzing 77 student course reviews across Computer Science and Data Science courses at UW-Madison to identify patterns in course difficulty, professor ratings, and student satisfaction.

## 🎯 Project Overview

This analysis helps UW-Madison students make informed decisions about course selection by revealing:
- Which courses are highest/lowest rated
- Whether difficulty correlates with quality
- Which professors receive the best reviews
- Patterns in student satisfaction

## 📊 Key Findings

- **CS 300 is the highest-rated course** (4.27/5), while CS 252 is the lowest (2.0/5)
- **Difficulty does NOT predict quality** - Hard courses can still be excellent if well-taught
- **Reviews are polarized** - Students either love (5★) or hate (1★) their courses, with few middle ratings
- **Professor choice matters significantly** - 3.5-point spread between best and worst instructors
- **Stats 240 is the most difficult course** (3.7/5 difficulty) but maintains a respectable 3.3/5 quality rating

## 🛠️ Technologies Used

- **Python** - Data analysis and visualization
- **pandas** - Data manipulation and aggregation
- **matplotlib & seaborn** - Data visualization
- **Jupyter Notebook** - Interactive analysis environment

## 📁 Project Structure
```
uw-course-analyzer/
├── data/                    # Course review data (CSV)
├── notebooks/               # Jupyter analysis notebook
├── visualizations/          # Generated charts (PNG)
├── scripts/                 # Python helper scripts
└── README.md
```

## 📈 Visualizations Created

1. Average Quality Rating by Course (bar chart)
2. Average Difficulty by Course (bar chart)
3. Quality vs Difficulty Correlation (scatter plot)
4. Rating Distribution (histogram)
5. Top 5 Professors by Rating (horizontal bar chart)
6. Bottom 5 Professors by Rating (horizontal bar chart)

## 🔍 Methodology

- **Data Source:** RateMyProfessors.com
- **Sample Size:** 77 reviews
- **Courses:** CS 200, 240, 252, 300, 400, 540, Stats 240
- **Professors:** 14 instructors
- **Time Period:** 2024-2026

## 💡 Skills Demonstrated

- Data collection and cleaning
- Exploratory data analysis (EDA)
- Statistical analysis and pattern recognition
- Data visualization and storytelling
- Python programming (pandas, matplotlib, seaborn)
- Jupyter Notebook workflow

## 👤 Author

**Shakur Habane**  
Computer Science & Data Science Student  
University of Wisconsin-Madison

## 📝 License

This project is for educational purposes.
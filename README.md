# YouTube Channel Performance Analysis & Revenue Prediction

End-to-end data analysis and machine learning project that analyzes real YouTube video performance data (364 videos) to understand key drivers of success and predict **Estimated Revenue**.

## 📊 Project Overview

This project explores how different metrics affect YouTube video performance and builds a **Random Forest Regressor** model to predict the Estimated Revenue (USD) of videos based on engagement and content features.

### Key Objectives:
- Identify the strongest drivers of YouTube revenue and views
- Analyze the relationship between video characteristics and performance
- Build and evaluate a predictive machine learning model
- Provide actionable business insights for content creators

## 🛠 Technologies Used

- **Python**
- **Pandas** & **NumPy** — Data manipulation and analysis
- **Matplotlib** & **Seaborn** — Data visualization
- **Scikit-learn** — Machine Learning (RandomForestRegressor, train-test split, metrics)
- **Jupyter Notebook**

## 📈 Key Insights

- **Ad Impressions** and **Watch Page Ads Revenue** are the strongest predictors of Estimated Revenue.
- **Video Thumbnail CTR (%)**, **Engagement Rate**, and **Video Duration** significantly impact performance.
- Videos with **5–15 minute duration** tend to perform better.
- **Likes**, **Subscribers**, and **New Comments** also contribute meaningfully to revenue.
- The model achieved an **R² score of ~0.575**, explaining approximately 57.5% of the variance in revenue.

## 📁 Project Structure
youtube-channel-performance-analysis/
├── Youtube_work.ipynb          # Main Jupyter Notebook
├── requirements.txt            # Required Python packages
├── .gitignore                  # Git ignore file
└── README.md
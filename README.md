# 🎧 SonicIntel AI — Spotify Music Popularity Prediction & Audio Analytics

**Decoding Musical Patterns. Discovering Audio Intelligence. Predicting Popularity.**

## 📌 Project Overview

SonicIntel AI is a machine learning-based music intelligence project designed to analyze Spotify audio characteristics, discover musical patterns, and predict song popularity through data-driven predictive analytics.

The project explores relationships between musical attributes such as danceability, energy, tempo, loudness, acousticness, and valence to understand the characteristics associated with popular music.

By combining statistical analysis, feature engineering, and supervised machine learning, SonicIntel AI transforms historical music data into meaningful predictive insights.

## 🚨 Problem Statement

With millions of tracks available on music streaming platforms, understanding the factors associated with song popularity has become increasingly challenging.

SonicIntel AI addresses this challenge by developing a machine learning approach that analyzes historical music characteristics and classifies songs into popularity categories.

## 🎯 Project Objectives

- Discover hidden patterns in Spotify music data.
- Analyze relationships between audio characteristics and popularity.
- Identify significant predictive features.
- Perform data cleaning and feature engineering.
- Develop multiclass classification models.
- Compare machine learning algorithm performance.
- Generate meaningful music analytics and visualizations.

## 📊 Dataset Information

The project utilizes the `songs_normalize.csv` dataset.

| Dataset Property | Value |
|---|---|
| Total songs | 2,000 |
| Total attributes | 18 |
| Unique records | 1,941 |
| Duplicate records | 59 |
| Missing values | 0 |
| Average popularity | 59.87 |
| Median popularity | 65.5 |
| Minimum popularity | 0 |
| Maximum observed popularity | 89 |
| Target variable | Popularity |

### Audio and Musical Features

| Feature | Description |
|---|---|
| Danceability | Suitability of a track for dancing |
| Energy | Intensity and activity of music |
| Loudness | Overall sound intensity |
| Tempo | Musical beats per minute |
| Acousticness | Acoustic characteristics |
| Instrumentalness | Likelihood of having no vocals |
| Speechiness | Presence of spoken words |
| Liveness | Likelihood of live performance |
| Valence | Musical positivity |
| Key | Musical pitch class |
| Mode | Major or minor musical scale |

Additional metadata includes artist, song title, duration, release year, genre, and explicit content.

## ⚙️ System Architecture

```mermaid
flowchart TD
    A[Spotify Music Dataset] --> B[Data Validation and Cleaning]
    B --> C[Exploratory Data Analysis]
    C --> D[Audio Feature Engineering]
    D --> E[Popularity Categorization]
    E --> F[Train-Test Split]
    F --> G[Logistic Regression]
    F --> H[Decision Tree]
    F --> I[Random Forest]
    G --> J[Performance Evaluation]
    H --> J
    I --> J
    J --> K[Best Model Selection]
    K --> L[Music Popularity Prediction]
```

## 🧠 Working Methodology

### 01 — Data Acquisition

Import the Spotify dataset and examine its structure, statistical properties, data types, and musical attributes.

### 02 — Data Preprocessing

- Identify and remove duplicate records.
- Validate numerical and categorical features.
- Encode categorical variables.
- Examine outliers and feature distributions.
- Apply numerical feature scaling where required.

### 03 — Exploratory Data Analysis

- Analyze music popularity distributions.
- Explore genre-wise and year-wise trends.
- Investigate audio feature correlations.
- Compare explicit and non-explicit tracks.
- Generate heatmaps, histograms, scatter plots, and box plots.

### 04 — Feature Engineering

Transform raw musical attributes into suitable machine learning inputs through categorical encoding, feature selection, and numerical transformations.

Remove the original popularity score from the input features after generating the classification target to prevent data leakage.

### 05 — Popularity Classification

The proposed system categorizes songs into three popularity levels.

| Popularity Score | Classification |
|---|---|
| 0–39 | Not Popular |
| 40–69 | Moderately Popular |
| 70–100 | Popular |

### 06 — Machine Learning Training

Train multiple supervised machine learning algorithms to discover relationships between musical characteristics and popularity categories.

### 07 — Performance Evaluation

Evaluate and compare models using classification metrics, confusion matrices, and class-wise performance analysis.

### 08 — Popularity Prediction

Use the selected trained model to process unseen song characteristics and estimate their popularity category.

## 🤖 Machine Learning Algorithms

| Algorithm | Function |
|---|---|
| Logistic Regression | Probability-based classification |
| Decision Tree | Hierarchical decision-based classification |
| Random Forest | Ensemble-based nonlinear classification |

## 🚀 Core Features

- Intelligent music popularity classification
- Audio feature correlation analysis
- Automated data preprocessing
- Genre and musical trend analysis
- Statistical data visualization
- Feature importance analysis
- Multiple machine learning model comparison
- Class imbalance investigation
- Predictive performance evaluation

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming |
| Pandas | Data manipulation |
| NumPy | Numerical computation |
| Scikit-learn | Machine learning |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Google Colab | Model development |
| Jupyter Notebook | Interactive experimentation |
| GitHub | Version control |

## 📈 Evaluation Metrics

- Accuracy Score
- Precision
- Recall
- F1-Score
- Macro F1-Score
- Confusion Matrix
- Cross-Validation

## 🌐 Real-World Applications

- Music streaming analytics
- Record label decision support
- Audio-based music recommendation research
- Music industry market analysis
- Artist and music producer insights
- Historical music trend discovery

## 🔮 Future Scope

- Advanced ensemble learning using XGBoost and LightGBM.
- Explainable AI using SHAP.
- Interactive music analytics dashboard.
- Spotify API integration, subject to access.
- Real-time popularity prediction interface.
- Personalized music recommendation system.
- Deep learning-based audio feature extraction.
- FastAPI and Streamlit deployment.

## ⚠️ Limitations

Music popularity is influenced by several external factors, including artist reputation, marketing, audience engagement, and cultural trends. Audio characteristics alone cannot guarantee a song's commercial success.

## 📌 Project Status

Machine learning research and predictive analytics development. Model performance results and deployment features will be documented after implementation and validation.

---

**SonicIntel AI — Where Music Meets Machine Intelligence.**

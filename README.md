# Google Play Store Apps Analysis

## Dataset Overview

The Google Play Store Apps dataset consists of **10,842 Android applications** described by **13 columns**, including the app name and **12 descriptive features**. These features include category, rating, reviews, number of installs, app size, type (Free/Paid), price, content rating, genres, last updated date, current version, and required Android version.

The dataset provides insights into app characteristics, user engagement, pricing strategies, and market trends, making it suitable for exploratory data analysis and machine learning problem formulation.

---

## Business Problems

1. **Identify app categories with high demand but low competition** by analyzing the average number of installs and the number of apps in each category.

2. **Determine the optimal price range for paid apps** by analyzing the relationship between app price and the number of installs.

3. **Identify the key factors influencing app popularity** by analyzing features such as category, rating, reviews, app size, type, and pricing.

---

## ML Problem Framing

**ML Problem Type:** Binary Classification

The dataset can be framed as a binary classification problem, where the objective is to predict whether an app belongs to the **High Popularity** or **Low Popularity** category based on its characteristics. The popularity class is derived from the number of installs, while features such as category, rating, reviews, app size, type, price, content rating, genres, and Android version are used as input variables.

---

## Target Variable & Key Features

**Target Variable**

- App Popularity (derived from the number of installs)

**Key Features**

- Category
- Rating
- Reviews
- Size
- Type (Free/Paid)
- Price
- Content Rating
- Genres
- Current Version
- Android Version

---

## Three Key Observations

1. The dataset contains missing values in features such as **Rating, Type, Content Rating, Current Version, and Android Version**, requiring preprocessing before analysis.
2. The dataset contains **483 duplicate records**, which should be removed to improve data quality.
3. Invalid values (e.g., a rating of **19.0**) indicate the presence of outliers and data inconsistencies that must be cleaned before performing analysis or training machine learning models.

---

## Dataset Source

L. Gupta, "Google Play Store Apps," Feb 2019. [Online]. Available: https://www.kaggle.com/lava18/google-play-store-apps

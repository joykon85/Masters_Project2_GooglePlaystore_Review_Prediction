# NUS-ISS MSc Data Science – Group Project 3- Business Analytics Practice - Google Playstore Review Prediction

# 📱 Leveraging Prediction Models & Sentiment Analysis for Investment Decisions in Mobile Apps

This repository accompanies a group analytics project completed as part of  
**EBA5002 – Business Analytics Practice (NUS-ISS)**.

The project explores how **predictive analytics and sentiment analysis** can be used to support **data-driven investment decisions** in the mobile application ecosystem, using Google Play Store data.

---

## 🧠 Project Overview

With over two million mobile apps competing for user attention, early identification of high-growth apps is critical for investors and advertisers.

This project aims to:
- Predict which mobile apps are likely to achieve **high installation volumes**
- Understand **user sentiment and key themes** from app reviews
- Translate analytical outputs into **actionable business decisions**

The solution integrates structured app metadata with unstructured user reviews and applies a combination of **machine learning, neural networks, and text analytics** to support investment screening.

---

## 🎯 Business & Technical Objectives

**Business Objectives**
- Identify mobile apps with strong growth potential for investment or advertising
- Reduce investment risk through data-driven decision support
- Improve confidence in app selection using both quantitative and qualitative signals

**Technical Objectives**
- Build predictive models to classify apps with ≥1M installs
- Prioritize **precision** to minimize false-positive investment decisions
- Develop sentiment classification and topic modelling on user reviews
- Support model-driven decision workflows for non-technical stakeholders

---

## 🧩 Methodology Summary

### 📊 Data Sources
- Google Play Store app metadata (ratings, installs, price, category, updates)
- Google Play Store user reviews (translated review text and sentiment)

### 🔧 Data Processing
- Data cleaning and standardization
- Feature engineering (e.g. app freshness, install thresholds)
- Encoding and normalization for machine learning models

### 🤖 Predictive Modelling
Models evaluated include:
- Decision Tree
- Random Forest
- XGBoost
- Multi-Layer Perceptron (Neural Network)
- Ensemble model combining MLP and XGBoost

Evaluation metrics:
- Accuracy
- Precision (primary metric)
- Recall
- ROC-AUC

### 💬 Sentiment Analysis & Topic Modelling
- Manual annotation of review samples to establish a gold standard
- Sentiment classification using Naive Bayes and SVM
- Topic modelling using LDA to extract positive and negative themes

---

## 📈 Key Results & Insights

- **XGBoost** and **MLP** emerged as the strongest individual predictive models
- A **hard-voting ensemble** of MLP + XGBoost achieved the highest precision
- High precision reduced false positives, aligning with conservative investment strategies
- Sentiment analysis added critical qualitative context that numeric metrics alone could not capture
- Topic modelling surfaced key drivers of user satisfaction and dissatisfaction

---

## 👤 My Contribution

Within the group project, my primary contributions focused on the **predictive analytics pipeline**, including:

- Data preprocessing and feature engineering for modelling
- Design, tuning, and evaluation of:
  - **Multi-Layer Perceptron (MLP) neural network**
  - **XGBoost classifier**
- Development of the **MLP + XGBoost hard-voting ensemble**
- Model evaluation with emphasis on business-driven metric selection (precision)

This repository contains the code related to these components.

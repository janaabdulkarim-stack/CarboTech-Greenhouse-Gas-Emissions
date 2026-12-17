# CarboTech | Greenhouse Gas Emissions Platform

An AI-powered web platform developed to analyze greenhouse gas emissions, explore historical trends, and provide predictive insights using machine learning.

## 🌍 Project Overview

CarboTech is a web-based platform designed to support environmental data analysis by providing insights into greenhouse gas emissions across European countries.

The platform combines data visualization, historical emissions analysis, and machine learning techniques to help users explore emission patterns, understand emission levels, and predict future emissions.

Developed as a university graduation project, CarboTech aims to contribute to environmental awareness and data-driven sustainability insights.

## 🎯 Project Objectives

- Analyze greenhouse gas emissions across different countries and years.
- Explore historical emission trends and patterns.
- Classify emission levels into Low, Medium, and High categories.
- Predict emission values using machine learning.
- Present environmental data through an interactive web interface.

## ✨ Key Features

- **Emissions Analysis:** Explore historical greenhouse gas emissions data.
- **Data Visualization:** Present emission trends and comparisons through visual representations.
- **Emission Classification:** Categorize emission levels into Low, Medium, and High.
- **Emission Prediction:** Generate predicted emission values using machine learning.
- **User Interface:** Provide an accessible interface for exploring environmental insights.

## 🤖 Machine Learning

CarboTech incorporates two machine learning approaches:

### 1. Random Forest Regression

Used to predict greenhouse gas emission values based on historical indicators, including:

- Year
- Share of emission in a given year
- Difference in emissions
- Percentage change in emissions

### 2. K-Means Clustering

Used to classify historical emission levels into three categories:

- Low
- Medium
- High

The classification is based on historical average emission values.

### Model Performance

The Random Forest Regression model achieved an R² score of 0.9041, indicating that it explains approximately 90.41% of the variance in the target emissions data.

This result demonstrates the model's ability to capture patterns in historical emissions data and provide predictive insights.

Model Evaluation Evidence



Code screenshot showing the model evaluation result.

## 🛠️ Technologies Used

| Category | Technologies |
|---|---|
| Backend | PHP, Laravel |
| Frontend | HTML, CSS, JavaScript |
| Database | MySQL |
| Machine Learning | Python, Scikit-learn |
| Data Processing | Pandas, NumPy |
| Model Storage | Joblib |
| Local Development | XAMPP |

## 📸 Project Screenshots

### Homepage
![CarboTech Homepage](assets/homepage.png.png)

### Dashboard
![CarboTech Dashboard](assets/dashboard.png.png)

### Emissions Analysis
![Emissions Analysis](assets/emissions-analysis.png.png)

### Carbon Print Survey
![Prediction Interface](assets/carbon-print-Survey.png.png)

### Articles
![Classification Interface](assets/Articles.png.png)

### model-performance
![model-performance](assets/model-performance.png.jpeg)


## 🏗️ System Architecture

The platform integrates three main components:

1. **Web Application:** Built with Laravel to handle user interactions and application functionality.
2. **Database:** MySQL stores emission data and user requests.
3. **Machine Learning Components:** Python-based models process prediction and classification requests through the database.

## 👩‍💻 My Contribution

As part of a three-member development team, my responsibilities included:

- Frontend development and user interface design.
- Integrating application components.
- Coordinating development tasks and project progress.
- Contributing to the overall design and implementation of the platform.

## 👥 Project Team

Developed collaboratively by:

- Jana Alqahtani
- Reema Alshaharani
- Rana Alqahtani

## 🎓 Academic Recognition

CarboTech was developed as a graduation project at **King Khalid University** and presented as a research paper at the university's Sustainability and Energy Conference.

## Academic Presentation

The CarboTech project was presented as a research paper at the Sustainability and Energy Conference at King Khalid University.

A research paper document is available.
## 🌱 Future Potential

The platform provides a foundation for further environmental analysis, including the potential integration of Saudi Arabian emissions data to support local sustainability initiatives and align with Saudi Vision 2030.

---

**CarboTech — Turning Environmental Data into Meaningful Insights.**

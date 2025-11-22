# 🎓 Student Performance Analytics & Machine Learning

## 📘 Project Overview

This project provides a comprehensive analysis of student academic outcomes using demographic attributes, socioeconomic indicators, and exam scores. Through a blend of **Exploratory Data Analysis (EDA)**, **Unsupervised Learning (K-Means)**, and **Supervised Learning (Random Forest)**, the analysis uncovers meaningful patterns that explain what drives student performance and how learners can be grouped based on similar characteristics.

The overall objective is to extract data-driven insights that can support educators, parents, and school administrators in planning effective learning interventions.

---

## 🧩 Problem Statement

Student achievement varies widely across different populations due to factors such as home environment, nutrition, parental education, and preparation habits. Without proper analysis, it is difficult to understand:

- Which groups of students struggle the most  
- Which attributes influence academic performance  
- How to design targeted support strategies  

This project addresses these challenges by analyzing student scores in math, reading, and writing, and discovering **performance clusters** that highlight common learning profiles.

---

## 🎯 Project Objectives

1. **Perform extensive EDA**
   - Analyze score distributions  
   - Explore relationships between demographic factors and academic results  
   - Identify score correlations  

2. **Apply Unsupervised Learning**
   - Use **K-Means Clustering**  
   - Visualize clusters with **PCA**  
   - Compare clusters using academic and demographic attributes  

3. **Leverage Supervised Learning**
   - Train a **Random Forest Classifier**  
   - Predict performance bands (Low, Medium, High)  
   - Identify key predictors via feature importance  

4. **Generate Insights & Recommendations**

---

## 🔍 Exploratory Data Analysis (EDA)

### Key Findings:

- **Strong subject correlations**  
- **Gender differences across subjects**  
- **Lunch type** influences performance  
- **Test preparation** significantly boosts scores  
- **Parental education** positively correlates with performance  

---

## 🧠 Clustering Analysis

### Methodology:
- One-Hot Encoding  
- Feature Scaling (StandardScaler)  
- K-Means (k=3 selected via Elbow & Silhouette score)  
- Principal Component Analysis for visualization  

### Cluster Profiles:

| Cluster | Description | Performance Tier |
|--------|-------------|------------------|
| **0** | Strong in reading/writing; often completed test prep | High (Language-Strong) |
| **1** | Challenges across all subjects | Low |
| **2** | Strong math performance with solid reading/writing | High (Math-Strong) |

---

## 🤖 Supervised Learning (Random Forest)

A Random Forest classifier was trained to predict performance bands.

### Insights:
- Strong predictive performance  
- Key drivers include:
  - Subject scores  
  - Parental education  
  - Lunch type  
  - Test prep course  

---

## 💡 Recommendations

1. Expand access to **test preparation programs**  
2. Provide **targeted support** for the low-performing cluster  
3. Strengthen **parent engagement**  
4. Improve **nutrition quality** for low-income students  
5. Use predictive models for **early identification** of at-risk learners  

---

## 🏁 Conclusion

This project demonstrates how socioeconomic factors, academic habits, and demographic variables interact to shape student performance. Using data-driven methods like clustering and predictive modeling helps identify learning gaps and develop more equitable strategies for student success.

---

## 🧰 Tech Stack

- Python  
- Pandas  
- NumPy  
- Matplotlib & Seaborn  
- Scikit-learn  
- Jupyter Notebook  

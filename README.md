# 💤 Impact of Lifestyle Habits on Sleep Quality – A Data-Driven Analysis

## 📘 Project Overview
This project explores how lifestyle and physiological factors such as **stress**, **physical activity**, **heart rate**, and **BMI** influence **sleep quality and disorders** (Insomnia, Sleep Apnea, None).  
The goal is to uncover actionable insights and build a **predictive model** that can classify sleep disorder types based on real-world behavioural data.

---

## 🎯 Objectives
- Analyse lifestyle and health metrics to understand their impact on sleep quality.
- Identify major correlations between **stress**, **activity**, **heart rate**, and **sleep duration**.
- Develop and evaluate machine learning models to **predict sleep disorders**.
- Present findings through data visualisations and clear insights for health optimisation.

---

## 📊 Dataset Information
**Source:** [Kaggle – Lifestyle and Sleep Patterns Dataset](https://www.kaggle.com/datasets/minahilfatima12328/lifestyle-and-sleep-patterns?)

**Total Records:** 374  
**Features:** 13 (Numeric + Categorical)

| Category | Example Columns |
|-----------|------------------|
| Demographics | Gender, Age, Occupation |
| Lifestyle | Sleep Duration, Physical Activity Level, Stress Level, Daily Steps |
| Health Metrics | Heart Rate, Blood Pressure, BMI Category |
| Target | Sleep Disorder (None, Insomnia, Sleep Apnea) |

---

## 🧩 Methodology
### 1️⃣ Data Preparation
- Loaded and validated dataset in **Google Colab**.
- Cleaned nulls, standardised categories, and validated ranges (e.g., Age 18-70, HR 60-100 bpm, BP 90/60–180/120).
- Split composite fields (e.g., Blood Pressure → Systolic / Diastolic).

### 2️⃣ Exploratory Data Analysis (EDA)
- **Univariate Analysis:** Examined distributions and summary statistics.
- **Bivariate & Multivariate Analysis:** Explored interactions (e.g., Sleep Duration ↔ Stress).
- **Correlation Matrix:** Quantified relationships among numerical features.

### 3️⃣ Predictive Modelling
Built classification models to predict sleep disorder type:
- **Multinomial Logistic Regression**
- **Random Forest Classifier**
- **GridSearchCV** used for hyperparameter tuning.
- Addressed **class imbalance** via weighted Logistic Regression.

---

## 📈 Model Performance Summary

| Model | Type | Accuracy | Macro F1 | Notes |
|:------|:------|:----------|:----------|:------|
| **Logistic Regression** | Baseline | **94.7%** | 0.92 | Best interpretable model |
| **Balanced Logistic Regression** | Weighted | **93.3%** | 0.91 | Fairer across classes |
| **Random Forest** | Ensemble | **94.7%** | 0.92 | Strong overall performance |
| **Tuned Random Forest** | GridSearch | **93.3%** | 0.89 | Simplified model, stable accuracy |

---

## 🌲 Feature Importance Highlights
Top predictive features identified by Random Forest:
1. **Stress Level** — Strongest negative impact on sleep health  
2. **Quality of Sleep** — Positive indicator of healthy rest  
3. **Physical Activity Level** — Improves sleep duration and quality  
4. **Heart Rate** — Elevated HR linked with sleep apnea  
5. **Sleep Duration** — Longer rest correlates with lower disorder risk  

---

## 🧮 Logistic Regression Insights
| Disorder | Top Negative Indicators | Top Positive Indicators |
|-----------|--------------------------|---------------------------|
| **Insomnia** | Nurse, Short Sleep Duration, Low Daily Steps | Teacher, High Systolic BP, Older Age |
| **None** | Teacher, High Diastolic BP, Older Age | Software Engineer, High Sleep Quality, Doctor |
| **Sleep Apnea** | Engineer, High Physical Activity | Nurse, High Heart Rate, Long Sleep Duration |

---

## 🔍 Key Insights
- **Stress** inversely affects both **sleep duration** and **quality**.  
- **Physical activity** improves rest and mitigates stress-induced sleep issues.  
- **Heart rate** and **BMI** are strong physiological indicators of sleep disorders.  
- **Healthcare and teaching professionals** show higher disorder prevalence due to workload and irregular schedules.

---

## 🧾 Conclusions
- Lifestyle and physiological data can effectively predict sleep disorder risk with **~95% accuracy**.  
- Models confirm that **stress, activity level, and heart rate** are the most actionable predictors.  
- Results can aid in designing **preventive health programs** and **personalized sleep tracking tools**.

---

## 🛠️ Tech Stack
- **Programming:** Python  
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn  
- **Environment:** Google Colab, GitHub  
- **Visualisation:** Matplotlib & Seaborn (EDA, feature importance, correlation heatmaps)  
- **Version Control:** Git / GitHub  

---

## 📊 Visual Highlights
- Correlation Matrix – lifestyle vs. sleep quality  
- Random Forest Feature Importance – top predictors  
- Logistic Regression Coefficients Heatmap – class-wise interpretation  
- Confusion Matrix & ROC Curves – model evaluation  

---

## 📘 Project Files
| File | Description |
|------|--------------|
| `Sleep_Study.ipynb` | Main Colab notebook containing preprocessing, EDA, modelling |
| `Phase 1 Synopsis.pdf` | Project synopsis submitted to University |
| `Phase 2 Development.pdf` | Detailed development phase documentation |
| `Project Work – Assignment.pdf` | Official project guidelines |
| `Impact of Lifestyle Habits on Sleep Quality.pdf` | Final Report |

---

## 📈 Results Summary
- Achieved **~95% accuracy** using Logistic Regression & Random Forest models.  
- Discovered actionable correlations between **stress**, **activity**, and **sleep disorders**.  
- Validated strong real-world relevance for **healthcare, HR analytics, and wellness domains**.

---

## 💡 Future Enhancements
- Integrate SHAP for explainable AI insights.  
- Extend the dataset with Indian-region participants.  
- Deploy as a **Streamlit Dashboard / Flask API** for interactive predictions.  
- Include temporal patterns using wearable (Fitbit / smartwatch) data.

---

## 👨‍💻 Author
**Amit Kumar**  
🎓 MCA (Data Analytics), Chandigarh University  
💼 Aspiring Data Analyst | Skilled in Data Visualization & Predictive Modeling  

**🔗 Links**
- 📁 [GitHub Repository](https://github.com/AmitKumar-001)  
- 🔗 [Google Colab Notebook](https://colab.research.google.com/drive/1T5c-VcSt7Qs5dRTPvFqkYXo-HGJ07Cae?usp=sharing?)
- 💼 [LinkedIn](https://www.linkedin.com/in/amit-kumar-7629b6139)

---

⭐ **If you find this project helpful, please give it a star on GitHub!**

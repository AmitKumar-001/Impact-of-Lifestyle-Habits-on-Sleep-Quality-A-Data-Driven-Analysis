# 💤 Impact of Lifestyle Habits on Sleep Quality – A Data-Driven Analysis  

## 📘 Project Overview
This project aims to analyze how lifestyle habits — including **stress level, physical activity, BMI, occupation, and heart rate** — influence the **quality of sleep**.  
The analysis is based on a real-world dataset sourced from Kaggle and is part of my **MCA (Data Analytics)** coursework at **Chandigarh University**.

---

## 🎯 Objectives
- To explore the relationship between lifestyle factors and sleep quality.  
- To identify which parameters (e.g., stress, BMI, activity level) most affect sleep disorders.  
- To clean, preprocess, and validate real-world health data for reliable analysis.  
- To build a foundation for future predictive modeling of sleep disorders.

---

## 🧩 Dataset Information
**Source:** [Lifestyle and Sleep Patterns Dataset – Kaggle](https://www.kaggle.com/datasets/minahilfatima12328/lifestyle-and-sleep-patterns)  
**Records:** 400+  
**Attributes:** 13 (Age, Gender, Occupation, Sleep Duration, Quality of Sleep, Stress Level, BMI Category, etc.)  
**Target Variable:** *Sleep Disorder* (`None`, `Insomnia`, `Sleep Apnea`)

---

## 🧠 Methodology

### ⚙️ Project Workflow
1. **Setup & Environment Preparation** – Configured Google Colab with Google Drive & GitHub integration.  
2. **Data Loading** – Imported CSV dataset and reviewed structure.  
3. **Data Cleaning & Preprocessing**  
   - Handled missing, duplicate, and inconsistent entries.  
   - Standardized categorical features (e.g., *Gender*, *BMI Category*).  
   - Split `Blood Pressure` into `Systolic` and `Diastolic` numeric columns.  
   - Validated practical ranges for all numeric variables (e.g., Age 18–70, BP 90–180 / 60–120).  
4. **Validation & Quality Check** – Verified category integrity and corrected invalid labels.  
5. *(Next Phase)* **Exploratory Data Analysis (EDA)** – Visualize relationships & correlations.  
6. *(Optional)* **Predictive Modeling** – Build a classifier for Sleep Disorder.  

---

## 🧰 Tools & Technologies
| Category | Tools |
|-----------|-------|
| Programming | Python |
| Environment | Google Colab |
| Libraries | Pandas, NumPy, Matplotlib, Seaborn |
| Version Control | GitHub |
| Documentation | Markdown, PDF (CU Phase 1 & 2 Reports) |

---

## 📊 Key Data Cleaning Highlights
- Normalized 13 columns and verified realistic data ranges.  
- Replaced category typos (e.g., `"Normal Weight"` → `"Normal"`).  
- Converted categorical columns to `category` dtype for efficiency.  
- Checked duplicate rows and identical columns.  
- Ensured BP, Stress, Activity, and Heart Rate values within human-feasible limits.

---

## 💡 Next Steps
- Perform full **EDA** (distributions, heatmaps, pairwise relations).  
- Derive **insights** on top influencing factors for poor sleep quality.  
- (Optional) Train a **Logistic Regression / Decision Tree** classifier to predict Sleep Disorder.  
- Create a **Power BI or Tableau dashboard** for visual storytelling.

---

## 🧾 Deliverables
- Jupyter Notebook: `Sleep_Study.ipynb`  
- PDF Reports: *Phase 1 Synopsis*, *Phase 2 Development Phase*  
- Cleaned Dataset (CSV)  
- Visual Insights (to be added post-EDA)

---

## 📈 Example Insights (Upcoming)
After completing EDA, the following insights will be explored:
- Correlation between **Stress Level** and **Quality of Sleep**  
- How **Physical Activity Level** affects **Sleep Duration**  
- Distribution of **Sleep Disorders** across **Occupation Types** and **BMI Categories**

---

## 🧑‍💻 Author
**Amit Kumar**  
MCA (Data Analytics) – Chandigarh University  
🔗 [LinkedIn Profile](www.linkedin.com/in/amit-kumar-7629b6139) 
• [GitHub Profile](https://github.com/AmitKumar-001)

---

## 🏁 Summary
This project demonstrates the application of **data cleaning, validation, and exploratory data analysis** on a real-world health dataset.  
It reflects practical skills in **Python-based analytics, data preprocessing, and reporting** — essential for data analyst roles.

---

# 📱 Social Media Usage vs Sleep, Stress & Productivity

This project explores how social media usage affects sleep patterns, stress levels, and overall productivity. Using a dataset of 11,000 users, the analysis combines exploratory data analysis (EDA) and machine learning to uncover meaningful behavioral insights.

---

## 📂 Dataset Overview

The dataset contains 10 columns:

- `user_id` – Unique identifier for each user  
- `age` – Age of the user  
- `daily_screen_time_hours` – Total daily screen time  
- `social_media_hours` – Time spent specifically on social media  
- `sleep_hours` – Average daily sleep duration  
- `exercise_minutes` – Daily physical activity in minutes  
- `study_work_hours` – Hours spent on work or study  
- `productivity_score` – Productivity level (target variable)  
- `stress_level` – Stress category (Low, Medium, High)  
- `platform` – Preferred social media platform  

---

## 🎯 Project Objectives

- Understand the impact of social media usage on productivity  
- Analyze how screen time affects sleep patterns  
- Investigate the relationship between stress and performance  
- Identify key lifestyle factors influencing productivity  
- Build a predictive model for productivity score  

---

## 🔍 Exploratory Data Analysis (EDA)

The analysis includes:

- Distribution analysis of productivity scores  
- Correlation heatmap of numerical features  
- Scatter plot analysis between:
  - Social media usage vs productivity  
  - Sleep duration vs productivity  
  - Screen time vs sleep  
- Boxplot analysis for:
  - Stress level vs productivity  
  - Platform vs productivity  
- Exercise and work/study impact analysis  

---

## 📊 Key Insights

- 📉 Increased social media usage is associated with lower productivity  
- 😴 Sleep duration has a strong positive impact on productivity  
- 📱 Higher screen time is linked to reduced sleep hours  
- 🧠 High stress levels significantly decrease productivity  
- 🏃 Regular exercise positively influences productivity  
- ⏳ Study/work hours improve productivity up to a certain threshold  
- 📊 Platform differences are minimal compared to total usage time  

---

## 🤖 Machine Learning Model

A **Random Forest Regressor** was used to predict productivity scores.

### Steps:
- Data preprocessing (encoding categorical variables)  
- Train-test split (80/20)  
- Model training  
- Evaluation using Mean Absolute Error (MAE)  

### Results:
The model highlights the most influential features:

- Sleep hours  
- Social media usage  
- Stress level  
- Study/work hours  
- Exercise  

---

## 🛠️ Technologies Used

- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn  

---

## 🚀 Future Improvements

- Apply advanced models (XGBoost, LightGBM)  
- Feature engineering (e.g., screen/social ratio)  
- Hyperparameter tuning  
- Build an interactive dashboard (Streamlit)  
- Deploy as a real-time prediction app  

---

## 📌 Conclusion

The analysis shows that excessive social media and screen time can negatively impact sleep and increase stress, ultimately reducing productivity. Maintaining a balanced lifestyle with adequate sleep, controlled screen time, and regular exercise is essential for optimal performance.

---

## 👩‍💻 Author
Gizem Sena Çengel

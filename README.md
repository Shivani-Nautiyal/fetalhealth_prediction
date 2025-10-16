# fetalhealth_prediction
🩺 Machine Learning project that predicts fetal health conditions (Normal, Suspect, Pathological) using CTG data.

# 🩺 FetalCare AI — Predicting Fetal Health with Machine Learning  

## 🎯 Objective  
To predict **Normal**, **Suspect**, or **Pathological** fetal states using **Cardiotocographic (CTG)** data with various machine learning models.  
This project helps in **early risk detection** during pregnancy and supports healthcare professionals in making informed decisions.  

---

## 📘 Overview  
This project explores CTG data to classify fetal health conditions.  
The model processes features like fetal heart rate, uterine contractions, and variability measurements to predict the fetal condition.

---

## 🧠 Machine Learning Models Used  
- Logistic Regression  
- Decision Tree Classifier  
- Random Forest Classifier  
- Gradient Boosting Classifier  

---

## ⚙️ Workflow  
1. **Data Preprocessing**
   - Handled missing values and standardized features using `StandardScaler`.
2. **Exploratory Data Analysis (EDA)**
   - Visualized correlations, distributions, and class balance.
3. **Model Training**
   - Trained multiple models and tuned hyperparameters.
4. **Evaluation**
   - Compared models using accuracy, precision, recall, and F1-score.
   - Visualized confusion matrix for model performance.

---

## 📊 Results  

| Model | Accuracy |
|--------|-----------|
| Logistic Regression | ~88% |
| Decision Tree | ~93% |
| Gradient Boosting | ~94% |
| **Random Forest** | **~94.5% (Best)** |

✅ The **Random Forest Classifier** provided the best balance between accuracy and interpretability.

---

## 🧩 Tech Stack  
- **Language:** Python  
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn  
- **Environment:** Google Colab / Jupyter Notebook  
- **Version Control:** Git & GitHub  

---

## 📂 Dataset  
- **Source:** [Kaggle - Fetal Health Classification Dataset](https://www.kaggle.com/datasets/andrewmvd/fetal-health-classification)  
- **Records:** 2126 samples  
- **Features:** 22 CTG-based attributes and 1 target variable (fetal_health)

---

## 🚀 Future Enhancements  
- Develop a **Streamlit / Flask** web app for real-time fetal health prediction.  
- Implement **Deep Learning (ANN, CNN, or LSTM)** for more accurate results.  
- Add **Explainable AI (SHAP, LIME)** for better model interpretability.  

---

## 👩‍💻 Author  
**Shivani Nautiyal**  
🎓 B.Tech CSE (3rd Year), School of Science and Technology  
🏫 Swami Rama Himalayan University  
💬 Passionate about Machine Learning, Data Science, and AI Applications  

---

## ⭐ How to Run  

```bash
# Clone the repository
git clone https://github.com/<your-username>/fetalcare-ai.git

# Navigate to the folder
cd fetalcare-ai

# Open the notebook
jupyter notebook fetalhealth.ipynb


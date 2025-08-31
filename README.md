# Stress Level Prediction using Machine Learning

This project uses machine learning to predict **student stress levels** (low, medium, high) based on various psychological, academic, and social factors.  
The dataset includes features such as anxiety, depression, self-esteem, sleep quality, peer pressure, bullying, and social support.

---

## 📊 Dataset
- **Rows:** 1100  
- **Columns:** 21  
- **Target Variable:** `stress_level` (0 = low, 1 = medium, 2 = high)  

---

## 🛠 Features Used
The model was trained using the most important features:
- Anxiety level  
- Depression  
- Sleep quality  
- Bullying  
- Self-esteem  
- Peer pressure  
- Social support  

---

## 🔍 Models
Two models were trained and compared:
- **Logistic Regression** → Accuracy: 87%  
- **Random Forest Classifier** → Accuracy: 89%  

Random Forest performed slightly better and highlighted **anxiety, depression, and sleep quality** as the top predictors of stress.

---

## 📦 Installation
Clone this repository and install the required dependencies:
```bash
git clone https://github.com/Pectoralis-hub/stress-level-prediction.git
cd stress-level-prediction
pip install -r requirements.txt

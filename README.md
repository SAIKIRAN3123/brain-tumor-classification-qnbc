# 🧠 Brain Tumor Classification using QNBC Ensemble

## 📌 Overview

This project focuses on classifying brain MRI images into different tumor categories using machine learning techniques. It combines multiple models and applies a custom voting approach (QNBC Ensemble) to improve prediction accuracy and reliability.

The system is designed as a complete end-to-end pipeline, including dataset handling, preprocessing, model training, evaluation, and deployment using a Flask web application.

---

## 🚀 Features

* Classification of MRI images into:

  * Glioma
  * Meningioma
  * Pituitary Tumor
  * No Tumor

* Implementation of multiple machine learning models:

  * Decision Tree
  * Random Forest
  * K-Nearest Neighbors (KNN)
  * Naive Bayes
  * XGBoost

* Custom **QNBC Ensemble Voting** for final prediction

* Real-time prediction through a web interface

* Training logs and analytics dashboard

* Memory-optimized model loading

---

## 🛠 Tech Stack

* **Language:** Python
* **Machine Learning:** Scikit-learn, XGBoost
* **Image Processing:** OpenCV, NumPy, Pillow
* **Backend:** Flask
* **Dataset:** Brain Tumor MRI Dataset (KaggleHub)

---

## ⚙️ How It Works

1. MRI image is uploaded through the web interface
2. Image is converted to grayscale and resized
3. Pixel values are normalized and flattened
4. Each model generates its prediction
5. QNBC Ensemble combines all predictions
6. Final result is displayed with confidence score

---

## ▶️ How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/SAIKIRAN3123/brain-tumor-classification-qnbc.git
cd brain-tumor-classification-qnbc
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Train the model (only once)

```bash
python train.py
```

### 4. Run the application

```bash
python app.py
```

### 5. Open in browser

http://localhost:5000

---

## 📊 Model Performance

* Random Forest: ~92.9% accuracy
* XGBoost: ~88.4% accuracy
* QNBC Ensemble: ~91.4% accuracy

The ensemble method improves reliability by combining predictions from multiple models.

---

## 📸 Demo

(Add screenshots of your application here)

---

## 💡 Future Scope

* Improve accuracy using deep learning (CNN models)
* Add explainable AI (heatmaps for predictions)
* Deploy the application on cloud platforms
* Extend the system for multi-disease detection

---

## 👨‍💻 Author

Developed as part of a machine learning project to explore medical image classification and ensemble techniques.

---

## ⚠️ Disclaimer

This project is intended for educational purposes only and should not be used for real medical diagnosis.

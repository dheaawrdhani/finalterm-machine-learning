# UAS Machine Learning

## Identitas

**Nama:** Dhea Kusuma Wardhani
**NIM: 101032330059
**Kelas: TK-47-01
**Program Studi:** S1 Teknik Komputer
**Universitas:** Telkom University

---

## Deskripsi Repository

Repository ini berisi dua proyek UAS Machine Learning yang mengimplementasikan metode Deep Learning untuk menyelesaikan permasalahan klasifikasi dan regresi. Setiap proyek mencakup tahapan data preprocessing, feature engineering, model training, hyperparameter tuning menggunakan Optuna, evaluasi model, serta tracking eksperimen menggunakan MLflow.

---

## Project 1 - Breast Cancer Classification

### Deskripsi

Proyek ini bertujuan untuk mengklasifikasikan tumor kanker payudara ke dalam kategori **malignant (ganas)** atau **benign (jinak)** menggunakan Artificial Neural Network (ANN).

### Dataset

Breast Cancer Wisconsin Dataset (Scikit-Learn)

### Tahapan

* Dataset Understanding
* Data Preprocessing
* Feature Engineering
* Deep Learning Model (ANN)
* Hyperparameter Tuning dengan Optuna
* Model Evaluation
* MLflow Tracking

---

## Project 2 - Song Release Year Regression

### Deskripsi

Proyek ini bertujuan untuk memprediksi tahun rilis lagu berdasarkan fitur-fitur audio yang tersedia pada dataset menggunakan pendekatan Deep Learning Regression.

### Dataset

midterm-regresi-dataset.csv

### Tahapan

* Exploratory Data Analysis (EDA)
* Data Preprocessing
* Feature Engineering
* Deep Learning Regression Model
* Hyperparameter Tuning dengan Optuna
* Model Evaluation
* MLflow Tracking

### Hasil Evaluasi

| Metric   | Value   |
| -------- | ------- |
| MSE      | 2694.62 |
| RMSE     | 51.91   |
| MAE      | 34.73   |
| R² Score | -20.97  |

---

## Tools dan Library

* Python
* Pandas
* NumPy
* Scikit-Learn
* TensorFlow / Keras
* Optuna
* MLflow
* Matplotlib

---

## Struktur Repository

```text
UAS-Machine-Learning/
│
├── breast_cancer_classification.ipynb
├── song_release_year_regression.ipynb
└── README.md
```

---

## Kesimpulan

Pada proyek ini telah diterapkan workflow machine learning dan deep learning secara end-to-end mulai dari eksplorasi data, preprocessing, feature engineering, pembangunan model, hyperparameter tuning menggunakan Optuna, evaluasi performa model, hingga tracking eksperimen menggunakan MLflow. Kedua proyek menunjukkan implementasi metode Deep Learning untuk menyelesaikan permasalahan klasifikasi dan regresi.

# Capstone Project Module 2  
## Hotel Booking Demand – Cancellation Prediction

---

## 1. Project Overview

Project ini bertujuan untuk membangun **model Machine Learning** yang dapat memprediksi **probabilitas pembatalan booking hotel (`is_canceled`)** berdasarkan data historis pemesanan.  
Model ini dirancang sebagai **decision support system** untuk membantu tim hotel (revenue manager, front office, dan manajemen) dalam:

- Mengurangi **revenue loss akibat last-minute cancellation**
- Meningkatkan efisiensi **alokasi kamar dan strategi overbooking**
- Mengelola risiko pembatalan booking secara lebih terukur

Project ini dikembangkan sesuai dengan **Capstone Project Module 2 Guideline**, mencakup seluruh tahapan end-to-end Machine Learning workflow.

---

## 2. Business Problem & Objectives

### Business Problem
Hotel menghadapi:
- Tingginya **booking cancellation rate**
- Kehilangan pendapatan akibat pembatalan mendadak
- Keputusan overbooking dan alokasi kamar yang belum optimal

### Objectives
- Memprediksi probabilitas pembatalan booking sebelum tanggal check-in
- Mengidentifikasi faktor-faktor yang memengaruhi risiko pembatalan
- Menyediakan dasar pengambilan keputusan berbasis data untuk mitigasi risiko cancel

---

## 3. Dataset Description

- **Dataset**: Hotel Booking Demand
- **Unit Observasi**:  
  1 baris data merepresentasikan **1 booking hotel**
- **Target Variable**:  
  `is_canceled`  
  - 1 → booking dibatalkan  
  - 0 → booking tidak dibatalkan

### Fitur yang digunakan (subset)
- **Kategorikal**:
  - `country`
  - `market_segment`
  - `deposit_type`
  - `customer_type`
  - `reserved_room_type`
- **Numerik**:
  - `previous_cancellations`
  - `booking_changes`
  - `days_in_waiting_list`
  - `required_car_parking_spaces`
  - `total_of_special_requests`

---

## 4. Project Workflow & Code Structure

Alur implementasi kode mengikuti struktur berikut:

### 4.1 Data Understanding & Exploratory Data Analysis (EDA)
- Analisis distribusi fitur numerik dan kategorikal
- Visualisasi hubungan fitur terhadap target
- Analisis missing values dan outliers
- Interpretasi setiap fitur dalam konteks bisnis

### 4.2 Data Preprocessing
Tahapan preprocessing dilakukan dengan alasan yang jelas dan terdokumentasi:

#### Missing Value Handling
- `country` → diimputasi dengan kategori **"Unknown"**

#### Feature Encoding
- **Binary Encoding**
  - `country` (high cardinality, non-ordinal)
- **One Hot Encoding**
  - `market_segment`
  - `deposit_type`
  - `customer_type`
  - `reserved_room_type`
- **Numerical Features**
  - Dipassthrough tanpa transformasi tambahan

Encoding dilakukan menggunakan **`ColumnTransformer`** agar konsisten dan bebas data leakage.

#### Handling Imbalanced Data
- Target `is_canceled` bersifat imbalanced
- Digunakan **RandomOverSampler**
- Oversampling ditempatkan **di dalam pipeline** agar hanya diterapkan pada data training di setiap fold cross-validation

---

## 5. Modeling

### Models Evaluated
- Logistic Regression
- K-Nearest Neighbors (KNN)
- Decision Tree
- Random Forest
- LightGBM

(XGBoost dikecualikan karena isu kompatibilitas environment)

### Final Model
- **LightGBM Classifier**
- Dipilih berdasarkan performa terbaik dan stabilitas pada evaluasi ROC-AUC

---

## 6. Evaluation Strategy

### Evaluation Metric
- **ROC-AUC**
  - Dipilih karena fokus utama adalah *ranking risk cancellation*
  - Lebih relevan dibandingkan accuracy untuk data tidak seimbang

### Validation Approach
- Stratified Cross-Validation
- GridSearchCV untuk hyperparameter tuning
- Oversampling dilakukan di dalam pipeline untuk mencegah data leakage

---

## 7. Model Interpretation

- Analisis **feature importance** dari LightGBM
- Identifikasi fitur paling berpengaruh terhadap risiko pembatalan
- Insight digunakan untuk mendukung interpretasi bisnis

---

## 8. Model Persistence

Model terbaik disimpan dalam format **pickle** sebagai **pipeline utuh**, mencakup:
- preprocessing
- oversampling
- model LightGBM

hotel_booking_cancellation_model.pkl

## 9. Conclusion & Recommendation (Ringkas)
Conclusion
Model LightGBM menunjukkan performa yang baik dalam membedakan booking yang berpotensi dibatalkan dan tidak dibatalkan berdasarkan ROC-AUC. Model ini layak digunakan sebagai alat bantu pengambilan keputusan untuk mengurangi risiko pembatalan dan kerugian revenue.

Recommendation
- Gunakan output probabilitas untuk membuat risk tier booking
- Lakukan monitoring performa model secara berkala
- Retraining model disarankan jika terjadi perubahan kebijakan atau perilaku pelanggan
- Integrasikan model sebagai decision support, bukan keputusan otomatis penuh

## 10. Project Files
├── Capstone Project 2 - Hotel Booking Demand.ipynb
├── data_hotel_booking_demand.csv
├── hotel_booking_cancellation_model.pkl
└── README.md

## 11. Notes

Project ini dikembangkan untuk kebutuhan akademik Capstone Module 2

Seluruh tahapan mengikuti prinsip:
- reproducibility
- data leakage prevention
- business interpretability

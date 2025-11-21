# Prediksi Petrofisika Menggunakan Data Well Log

Repositori ini berisi proyek *machine learning* untuk memprediksi properti petrofisika (seperti VSH, PHIF, dan SW) menggunakan data log sumur (*well log*). Proyek ini dikembangkan oleh "Tim Kuning".

## 📂 Dataset
File data utama yang digunakan dalam proyek ini:
* **`train.csv`**: Data pelatihan yang berisi pengukuran log sumur dan target petrofisika.
* **`test.csv`**: Data uji untuk melakukan prediksi.
* **`real_test_result.csv`**: Hasil aktual atau *ground truth* untuk validasi.

## 🛠️ Metodologi & Workflow
Proses pemodelan dilakukan dalam notebook `model/Tim Kuning.ipynb` dengan tahapan berikut:

### 1. Preprocessing Data
* **Imputasi Data**: Menangani nilai yang hilang (*missing values*) menggunakan teknik MICE (*Multivariate Imputation by Chained Equations*).
* **Deteksi Outlier**: Menggunakan *library* `pyod` dengan metode seperti LOF, KNN, IForest, dan COPOD untuk membersihkan data.
* **Scaling**: Normalisasi data menggunakan MinMaxScaler, QuantileTransformer, atau StandardScaler.
* **Sampling**: Implementasi *Kennard-Stone Sampling* untuk pemilihan data yang representatif.

### 2. Pemodelan (Machine Learning)
Model dibangun menggunakan teknik **Ensemble Super Learner** (`mlens`) yang menggabungkan kekuatan beberapa algoritma regresi:
* **Linear Models**: Linear Regression, ElasticNet.
* **Tree-Based**: Decision Tree, Random Forest, Extra Trees.
* **Boosting**: XGBoost, LightGBM.
* **Others**: KNN Regressor, Bagging.

### 3. Evaluasi
Kinerja model dievaluasi menggunakan metrik:
* **RMSE** (*Root Mean Squared Error*)
* **$R^2$ Score** (Koefisien Determinasi)
* Visualisasi plot log sumur (*depth plot*) untuk membandingkan nilai prediksi vs aktual.

## 🚀 Cara Penggunaan
1.  Pastikan semua *dependencies* terinstal (pandas, numpy, scikit-learn, xgboost, lightgbm, pyod, mlens, dll).
2.  Jalankan notebook `model/Tim Kuning.ipynb`.
3.  Notebook akan memuat data, melatih model *ensemble*, dan menghasilkan prediksi properti sumur.
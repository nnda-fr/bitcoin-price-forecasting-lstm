# 📈 Bitcoin Price Forecasting (LSTM)

> Sebuah proyek implementasi *Deep Learning* untuk memprediksi pergerakan harga Bitcoin menggunakan arsitektur **Long Short-Term Memory (LSTM)**.

## 🚀 Sekilas Tentang Proyek

Proyek ini dirancang untuk menjawab tantangan dalam peramalan deret waktu (*time series forecasting*) pada pasar kripto yang sangat fluktuatif. Dengan menggabungkan data historis harga dan berbagai indikator teknikal, model ini mempelajari pola untuk memberikan prediksi harga penutupan (*close price*) yang lebih akurat.

## 🛠️ Tech Stack

| Kategori | Teknologi |
| --- | --- |
| **Deep Learning** | `TensorFlow`, `Keras` |
| **Data Processing** | `Pandas`, `NumPy` |
| **Visualisasi** | `Matplotlib`, `Seaborn` |
| **Analisis Statistik** | `Statsmodels`, `Scikit-Learn` |

---

## 📊 Fitur Utama

* **Feature Engineering**: Integrasi indikator teknikal populer seperti **RSI, MACD, ATR, dan KAMAO**.
* **Rolling Statistics**: Menggunakan *rolling mean* dan *std* untuk menangkap tren jangka pendek.
* **Analisis Autokorelasi**: Implementasi **ACF** dan **PACF** untuk mengoptimalkan *lag* pada model.
* **Model Performa**: Evaluasi menggunakan metrik **MAE** dan **MSE** untuk memvalidasi akurasi prediksi.

---

## 📁 Struktur Repository

```text
├── 📂 data/                    # Dataset Bitcoin (.csv)
├── 📂 models/                  # File bobot model (.weights)
├── 📄 Submision_Akhir_DLTM.ipynb # Notebook utama (Preprocessing & Training)
└── 📄 README.md                # Dokumentasi proyek

```

---

## ⚙️ Cara Menjalankan

1. **Clone repository ini**:
`git clone https://github.com/username/bitcoin-price-forecasting-lstm.git`
2. **Instal dependensi**:
`pip install -r requirements.txt`
3. **Jalankan Notebook**: Buka file `.ipynb` di Jupyter Notebook atau Google Colab untuk melihat alur pelatihan model.

---

## 👤 Penulis

**Ananda Safrida**

* [GitHub Profile](https://www.google.com/search?q=https://github.com/nnda-fr)


*Jika proyek ini membantu riset Anda, jangan lupa untuk memberikan ⭐ pada repository ini!*

Bitcoin Price Time Series Forecasting (LSTM)
Proyek ini merupakan submission akhir untuk proyek Deep Learning Tigkat mahir. Proyek ini berfokus pada pembangunan model Deep Learning menggunakan LSTM (Long Short-Term Memory) untuk melakukan peramalan harga penutupan (close price) Bitcoin berdasarkan data historis dan berbagai indikator teknikal.

🚀 Deskripsi Proyek
Prediksi harga aset kripto adalah tantangan yang kompleks karena volatilitasnya yang tinggi. Notebook ini mengimplementasikan alur kerja end-to-end untuk membangun model time series yang mampu menangkap pola temporal pada data harga Bitcoin.

🛠️ Tech Stack & Library
Proyek ini dikembangkan menggunakan Python dengan dukungan pustaka berikut:

Deep Learning: TensorFlow, Keras

Data Processing: Pandas, NumPy

Visualization: Matplotlib, Seaborn

Analysis: Statsmodels (untuk analisis ACF/PACF), Scikit-Learn

📊 Fitur & Metodologi
Model ini dilatih menggunakan berbagai fitur teknikal untuk meningkatkan akurasi:

Price Data: Harga penutupan (close price).

Technical Indicators: RSI, MACD Histogram, ATR, dan KAMAO.

Feature Engineering: Penggunaan Rolling Statistics (Mean & Std) untuk menangkap tren jangka pendek.

Data Analysis: Melakukan pembersihan data, analisis korelasi, dan uji stasioneritas.

Model Architecture: Arsitektur LSTM yang dioptimalkan untuk memproses sekuens data historis guna memprediksi harga di langkah waktu berikutnya.

📁 Struktur Berkas
Submision_Akhir_DLTM_Ananda_Safrida.ipynb: Notebook utama berisi alur dari pra-pemrosesan hingga evaluasi model.

model_baseline_lstm.weights...: File bobot model yang telah dilatih.

data/: [Opsional: Jika ada folder data, sebutkan di sini].

📈 Evaluasi
Kinerja model diukur menggunakan metrik:

MAE (Mean Absolute Error): Mengukur rata-rata besarnya kesalahan prediksi.

MSE (Mean Squared Error): Menghukum kesalahan besar lebih berat daripada kesalahan kecil.

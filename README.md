# Prediksi IPK Akhir Mahasiswa — Praktikum Data Mining Modul 10

Aplikasi web interaktif berbasis **Streamlit** untuk memprediksi IPK akhir mahasiswa berdasarkan IP Semester 1–3 (`IPS1`, `IPS2`, `IPS3`) menggunakan model **Pipeline (`StandardScaler` + `LinearRegression`)**.

**Identitas Penyusun**
- Nama : Ahmad Miftah Hidayatullah
- NIM  : 60900124018
- Kelas: A — Sistem Informasi, UIN Alauddin Makassar
- Repo : https://github.com/Ahmadmiftah976/prediksi-ipk

## Struktur Folder
```text
prediksi-ipk/
├── ipk_app.py                  # Aplikasi Streamlit lengkap (Tahap C — file utama deployment)
├── model_ipk_pipeline.pkl      # Pipeline StandardScaler + LinearRegression (Tahap C)
├── requirements.txt            # Dependensi untuk Streamlit Community Cloud
├── README.md                   # Panduan proyek
└── arsip_tahap_awal/           # Arsip Tahap A & B (tidak wajib diunggah ke root GitHub)
    ├── ipk_app_dasar.py        # Aplikasi Streamlit dasar (Tahap B)
    ├── model_ipk.pkl           # Model LinearRegression dasar (Tahap A)
    └── dataset_alumni_2.csv    # Dataset sumber (10 baris, 4 kolom)
```

## Ringkasan Evaluasi Model
- Dataset: `dataset_alumni_2.csv` (10 baris; split 80% latih / 20% uji dengan `random_state=42`)
- **MAE** : `0.0224`
- **RMSE**: `0.0259`
- **R²**  : `0.9964`
- Contoh prediksi `(3.0, 3.0, 3.0)`: `2.89465899` → ditampilkan `2.89` (**Memuaskan**)
- Lingkungan serialisasi model: **Python 3.10.16**, **scikit-learn 1.4.0**, **pandas 2.0.0**, **numpy 1.26.3**, **joblib 1.3.2**

## Cara Menjalankan di Lokal (Windows / VS Code)
```powershell
pip install -r requirements.txt
streamlit run ipk_app.py
```
Aplikasi akan terbuka di `http://localhost:8501`. Tekan `Ctrl+C` di terminal untuk menghentikan server.

> **Catatan versi scikit-learn:** File `model_ipk_pipeline.pkl` bawaan paket ini dibuat dengan `scikit-learn==1.4.0` pada `Python 3.10.16`. Jika Anda melatih ulang notebook di Google Colab atau Python 3.13 lokal lalu mengganti file `.pkl`, sesuaikan versi `scikit-learn==...` di `requirements.txt` dengan output cell Tahap A.4.

Untuk menjalankan versi dasar (Tahap B):
```powershell
cd arsip_tahap_awal
streamlit run ipk_app_dasar.py
```

## Cara Mengunggah ke GitHub (Tahap D)
Unggah file utama (`ipk_app.py`, `model_ipk_pipeline.pkl`, `requirements.txt`, dan `README.md`) ke repository publik `https://github.com/Ahmadmiftah976/prediksi-ipk`:
```powershell
git init
git add ipk_app.py model_ipk_pipeline.pkl requirements.txt README.md
git commit -m "Tambah aplikasi prediksi IPK"
git branch -M main
git remote add origin https://github.com/Ahmadmiftah976/prediksi-ipk.git
git push -u origin main
```

## Cara Deploy ke Streamlit Community Cloud (Tahap E)
1. Buka `https://share.streamlit.io` dan masuk menggunakan akun GitHub **Ahmadmiftah976**.
2. Klik **Create app** → **Deploy a public app from GitHub**.
3. Isi:
   - Repository: `Ahmadmiftah976/prediksi-ipk`
   - Branch: `main`
   - Main file path: `ipk_app.py`
4. Klik **Advanced settings** → pilih **Python 3.10** (sesuai lingkungan serialisasi `model_ipk_pipeline.pkl` ini), lalu klik **Save**.
5. Klik **Deploy** dan tunggu proses instalasi dependensi selesai hingga URL publik `*.streamlit.app` aktif.

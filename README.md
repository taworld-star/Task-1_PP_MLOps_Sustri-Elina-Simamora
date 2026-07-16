# Task-1_PP_MLOps_Sustri-Elina-Simamora
#  MLOps Hands-On 1

### Deskripsi Proyek

Proyek ini merupakan implementasi dari **Hands-On 1** SISTECH 2026 – Machine Learning Operations. Tujuan utama adalah membangun fondasi sistem prediksi **Risk Score** (0–100) yang menggambarkan tingkat risiko suatu lokasi pada waktu tertentu berdasarkan data kejahatan historis Chicago.

Saya mengolah dataset **Chicago Crimes** (8.5M+ records) menjadi sebuah dataset fitur dan label yang siap untuk dimodelkan di Hands-On 2. Prosesnya mencakup:

- **EDA** mendalam untuk memahami pola temporal dan spasial kejahatan.
- **Feature Engineering** (cyclical encoding, grid spasial resolusi tinggi, fitur agregat).
- **Pseudo-Labeling** untuk membentuk target Risk Score dengan pendekatan berbasis penelitian.
- **Normalisasi robust** untuk menghasilkan skor 0–100 yang terdistribusi wajar.

### Struktur Repositori

├── SISTECH_HO1_Enhanced.ipynb # Notebook utama (kode lengkap)
├── features_labels.csv # Dataset akhir (fitur + label)
├── features_labels.parquet # Dataset dalam format Parquet (opsional)
├── README.md # Dokumentasi proyek
└── Laporan_HO1_MLOps.md # Laporan singkat (justifikasi & refleksi)


### Cara Menjalankan

1. **Buka notebook** di Google Colab atau Jupyter.
2. Jalankan semua cell secara berurutan.
3. Pastikan dependensi terinstal (lihat cell pertama).
4. Dataset akan diunduh otomatis dari Google Drive.
5. Hasil akhir `features_labels.csv` akan tersimpan di direktori yang sama.

### Hasil Akhir

- **Total records:** ~90.000 unit analisis (sel grid × hari × jam)
- **Fitur:** 11 kolom (temporal, spasial, agregat)
- **Label:** `risk_score` (0–100)

### Metodologi Singkat

| Komponen | Pendekatan | Justifikasi |
|----------|------------|-------------|
| **Subset** | 5 tahun terakhir (2022–2026) | Relevansi & efisiensi komputasi |
| **Grid** | 3 desimal (~111m) | Detail lokal tanpa overfitting |
| **Severity** | Hierarkis (base + modifier) | Berbasis Cambridge CHI |
| **Temporal Decay** | Eksponensial, half‑life 180 hari | Pola musiman Chicago |
| **Spatial Smoothing** | Gaussian kernel (bandwidth 500m) | Efek lingkungan sekitar |
| **Normalisasi** | Log + Clip (99%) + Min‑Max | Robust terhadap outlier |


- **Nama:** Sustri Elina Simamora
- **Role:** Peserta SISTECH 2026 – PP MLOps Track

### Referensi

- [Chicago Crimes Dataset](https://data.cityofchicago.org/Public-Safety/Crimes-2001-to-Present/ijzp-q8t2)
- Cambridge Crime Harm Index (CHI)
- Scikit-learn Documentation (BallTree, preprocessing)


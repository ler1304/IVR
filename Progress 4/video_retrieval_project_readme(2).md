# Sistem Image-to-Video Retrieval: Perbandingan GLCM vs Hilbert Transform

Proyek ini adalah sistem pencarian video berbasis konten (*Content-Based Video Retrieval*) dengan skenario **Image-to-Video**. Sistem ini dirancang untuk membandingkan dua metode ekstraksi fitur dalam mencari kemiripan antara **sebuah gambar diam (query)** dan **database video**:
1. **GLCM (Gray-Level Co-occurrence Matrix)**: Berfokus pada kemiripan **Tekstur Visual / Spasial**.
2. **Hilbert Transform**: Berfokus pada kemiripan **Dinamika Pergerakan / Temporal**.

## 📌 Penjelasan Konsep Metode

- **Metode GLCM (Spasial)**: Mengekstrak 6 fitur tekstur (Contrast, Dissimilarity, Homogeneity, Energy, Correlation, ASM). Untuk video di database, nilai dari seluruh frame dirata-ratakan menjadi satu vektor global. Untuk kueri gambar, fitur diekstrak langsung dari 1 lembar foto. Metode ini sangat akurat untuk mencocokkan tekstur visual kueri gambar dengan video.
- **Metode Hilbert Transform (Temporal)**: Mengambil rata-rata tingkat kecerahan (*intensity*) tiap frame video untuk membentuk sinyal deret waktu, lalu melakukan interpolasi standar ke **100 titik** untuk melihat selubung amplitudonya. Untuk kueri gambar (yang tidak memiliki waktu/durasi), sistem membuat sinyal *flat* (datar) tiruan agar tetap dapat dibandingkan secara matematis.

## 📁 Struktur Direktori

Pastikan folder proyek (workspace) Anda tersusun seperti ini:

```text
📁 Progress 4/
│
├── 📄 Progress4_GLCM_HILBERT_Video.ipynb   # File Jupyter Notebook utama
├── 📄 query_gambar.jpg                     # File gambar acuan pencarian (query)
│
└── 📁 Video/                               # Folder berisi database video (3 video)
    ├── video_1.mp4
    ├── video_2.mp4
    └── video_3.mp4
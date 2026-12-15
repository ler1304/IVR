# Video Shot Boundary Detection (SBD) - Multimodal GLCM & RGB Histogram

Proyek ini merupakan implementasi sistem pendeteksi otomatis pergantian adegan (*Shot Boundary Detection* / *Hard Cut*) pada video menggunakan kombinasi analisis fitur spasial tekstur **GLCM (Gray-Level Co-occurrence Matrix)** dan fitur warna **RGB Color Histogram**. Sistem dijalankan pada lingkungan **Google Colab** dan mengolah data video secara sekuensial.

---

## 📸 Deskripsi Konsep & Tujuan

Tujuan utama dari sistem SBD adalah mengidentifikasi titik pemotongan adegan (*hard cut*) secara tepat. Sistem bekerja dengan membandingkan fitur visual dari *frame* ke-$t$ dengan *frame* sebelumnya $(t-1)$. 
* Saat adegan berlangsung stabil, selisih visual antar-*frame* akan bernilai kecil (mendekati 0).
* Saat terjadi pergantian adegan (*scene transition*), selisih visual akan melonjak tajam menembus garis ambang batas (*Threshold*).

---

## 🚀 Pembaruan Fitur & Perbaikan Utama

1. **Ekstraksi 6 Fitur GLCM Komprehensif**
   Sistem mengekstrak ke-6 fitur tekstur spasial GLCM secara simultan:
   * `Contrast` & `Dissimilarity` (sensitif terhadap kekasaran tekstur).
   * `Homogeneity`, `Energy`, `ASM`, dan `Correlation` (sensitif terhadap keteraturan dan kehalusan tekstur).

2. **Normalisasi Global (Global Min-Max Scaling)**
   Untuk mengatasi dominasi fitur berangka besar (`Contrast` yang bernilai ribuan) terhadap fitur berangka kecil (`Energy` berorde desimal), diterapkan `MinMaxScaler` secara global setelah seluruh *frame* diekstrak.
   > **Bug Fix:** Teknik ini sekaligus mengeliminasi *False Positive* pada *frame* berkecepatan tinggi (*motion blur* / *panning*) yang sebelumnya memicu anomali matematika $1.414$ ($\sqrt{2}$) akibat normalisasi vektor per-*frame*.

3. **Multimodal Fusion (Kondisi AND)**
   Sistem menggabungkan keunggulan GLCM (tangguh terhadap fluktuasi warna/kilatan) dan RGB Histogram (tangguh terhadap pergerakan kamera) menggunakan logika `AND`. Sebuah *frame* hanya dinyatakan sebagai *Valid Shot Boundary* apabila **GLCM dan Histogram sama-sama menembus threshold pada titik waktu yang sama**.

4. **Keseimbangan Dimensi Sumbu (N vs N-1)**
   Visualisasi grafik Matplotlib menggunakan variabel khusus `diff_frame_numbers` untuk menyesuaikan dimensi $N-1$ data selisih dari $N$ *frame* video asli, sehingga tidak terjadi kesalahan dimensi (*ValueError*).

---

## 📂 Struktur Notebook (4 Cell Utama)

### **Cell 1: Inisialisasi & Pembacaan Data**
* Mengimpor *library* utama (`cv2`, `numpy`, `skimage`, `scipy`, `sklearn`, `matplotlib`).
* Menghubungkan Google Drive (`google.colab.drive`) dan menetapkan *path* video sampel.

### **Cell 2: Ekstraksi Fitur & Computasi Jarak**
* Menerapkan **Spatial Downsampling** dengan mengubah ukuran setiap *frame* menjadi $64 \times 64$ piksel untuk mempercepat komputasi.
* Menyimpan matriks 6 fitur GLCM mentah dan vektor RGB Histogram ke dalam array.
* Menjalankan `MinMaxScaler()` pada seluruh matriks GLCM.
* Menghitung selisih jarak *Euclidean Distance* antar-*frame* berurutan.

### **Cell 3: Thresholding & Multimodal Fusion**
* Menghitung nilai *Median* selisih sebagai baseline pergerakan normal.
* Menetapkan *Threshold* dinamis: $\text{Threshold} = \text{Median} \times \text{Multiplier}$.
* Mengevaluasi kondisi penggabungan multimodal (`is_glcm and is_hist`) untuk menghasilkan daftar *frame* perpindahan adegan yang presisi.

### **Cell 4: Visualisasi Grafik & Detection Points**
* Menampilkan dua grafik terpisah untuk GLCM dan RGB Histogram.
* Memplot garis *Threshold* horizontal (garis merah putus-putus) serta menandai titik *Shot Boundary* terdeteksi dengan lingkaran merah (`ro`).

---

## ⚙️ Panduan Hyperparameter Tuning (`Multiplier`)

Nilai *multiplier* bertindak sebagai pengatur sensitivitas alarm pendeteksi. Anda dapat menyesuaikannya di **Cell 3**:

$$\text{Multiplier} = \frac{\text{Target Ketinggian Threshold Sumbu Y}}{\text{Nilai Median}}$$

| Metode | Nilai Median Tipikal | Rekomendasi Multiplier | Target Threshold (Sumbu Y) |
| :--- | :--- | :--- | :--- |
| **GLCM (6 Fitur Scale 0-1)** | $\approx 0.0005 - 0.05$ | `5.0` – `10.0` | $\approx 0.3 - 0.5$ |
| **RGB Histogram** | $\approx 0.02 - 0.04$ | `8.0` – `15.0` | $\approx 0.3 - 0.4$ |

*   **Jika terlalu banyak titik merah di dasar grafik (*False Positive*):** Naikkan nilai `multiplier`.
*   **Jika lonjakan adegan asli tidak terdeteksi (*False Negative*):** Turunkan nilai `multiplier`.

---

## 🛠️ Persyaratan Lingkungan (Environment)

Proyek ini siap dijalankan di Google Colab dengan *package* Python standar:
* `opencv-python`
* `scikit-image`
* `scikit-learn`
* `scipy`
* `numpy`
* `matplotlib`

```python
# Contoh cara menghubungkan Google Drive di Colab
from google.colab import drive
drive.mount('/content/drive')
```
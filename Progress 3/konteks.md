Laporan Progress 3: Implementasi & Komparasi Metode Tamura Texture
1. Tujuan Pengujian
Pada tahap ini, kita menerapkan metode Tamura Texture pada dataset yang sama untuk dibandingkan (benchmarking) dengan metode GLCM. Jika GLCM bekerja berdasarkan probabilitas statistik hubungan antar piksel, metode Tamura mengekstrak fitur berdasarkan persepsi visual psikologis manusia terhadap tekstur.

2. Fitur yang Diekstraksi
Berdasarkan referensi standar (mengacu pada slide The University of Auckland), kita telah berhasil mengekstrak 6 fitur utama Tamura agar sepadan dengan 6 fitur Haralick pada GLCM:

Coarseness (Kekasaran): Mengukur ukuran butiran/struktur tekstur daun (menggunakan rata-rata simpangan baku lokal).

Contrast (Kontras): Mengukur distribusi gelap-terang piksel menggunakan variansi dan kurtosis.

Directionality (Keterarahan): Mengukur dominasi arah garis urat daun menggunakan deteksi tepi (Sobel operator).

Linelikeness: Menghitung proporsi puncak arah garis yang paling dominan.

Regularity (Keteraturan): Mengukur keseragaman pola tekstur di seluruh area gambar.

Roughness (Kekasaran Global): Kombinasi matematis dari Coarseness dan Contrast.

3. Penyelesaian Kendala Teknis (Debugging)
Dalam proses perhitungan Coarseness, sempat terjadi error (RuntimeWarning: invalid value encountered in sqrt). Hal ini disebabkan oleh efek pembulatan desimal (floating-point) pada operasi filter lokal (blur) yang menghasilkan angka negatif sangat kecil.

Solusi: Kita menambahkan fungsi np.maximum(var_local, 0) untuk memastikan semua nilai negatif dibulatkan menjadi 0 sebelum diakar-kuadratkan, sehingga program berjalan stabil tanpa error.

4. Analisis Hasil: Perbedaan Skala Jarak Euclidean
Saat diuji, hasil Euclidean Distance pada GLCM rata-rata berada di angka 0.0..., sedangkan pada Tamura membengkak hingga 8.1.... Perbedaan drastis ini bukan sebuah kesalahan, melainkan akibat perbedaan skala matematis dari kedua metode:

GLCM (Skala Pecahan): Matriks GLCM dinormalisasi menjadi probabilitas (rentang nilai 0 hingga 1). Karena semua fiturnya bernilai maksimal 1, selisih perhitungan jaraknya menjadi sangat kecil.

Tamura (Skala Piksel Mentah): Tamura menghitung intensitas piksel asli (0-255). Fitur seperti Contrast dan Roughness memiliki nilai puluhan. Ketika nilai puluhan ini dikurangkan dan dikuadratkan dalam rumus Euclidean, hasilnya menjadi sangat besar dan mendominasi nilai fitur lainnya.

Perbedaan besaran angka ini wajar dalam Image Retrieval. Parameter penentu keberhasilan algoritma kita saat ini bukanlah pada seberapa kecil angka jaraknya, melainkan pada akurasi ranking (peringkat) dalam mengembalikan gambar query yang tepat ke posisi pertama.
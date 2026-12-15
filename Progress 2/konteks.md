Laporan Progress 2: Sistem Image Retrieval Berbasis Tekstur (GLCM)
1. Tujuan & Fokus Pengujian

Pada tahap kedua ini, fokus utama kita adalah melakukan pengujian ketahanan sistem (robustness testing) menggunakan dataset domain spesifik yang lebih kompleks, yaitu tekstur permukaan tulang daun, serta menguji apakah sistem tetap akurat meskipun citra query telah dimanipulasi secara ekstrem.
2. Persiapan Dataset & Standarisasi

    Database: Menggunakan 10 citra tekstur daun (foto_01.jpg hingga foto_10.jpg) yang telah distandarisasi ukurannya menjadi 850x850 piksel (rasio 1:1 / persegi) untuk mencegah distorsi atau gambar gepeng saat diproses.

    Query Asli: Mengambil salah satu referensi daun (yang nantinya menjadi pasangan dari foto_6.jpg).

3. Tahapan Augmentasi Citra Query

Sesuai instruksi untuk menguji ketahanan algoritma, citra query, diberikan "siksaan" manipulasi berikut sebelum dicari kemiripannya:

    Manipulasi Warna: Menukar kanal warna RGB (mengubah nuansa merah secara paksa menjadi biru).

    Rotasi (Rotate): Memutar posisi citra sebesar 90 derajat.

    Crop & Scale: Memotong bagian tengah citra (zoom-in 20%) lalu mengembalikannya ke dimensi semula.

4. Alur & Optimalisasi Sistem di Python

    Konversi Grayscale & Kuantisasi: Citra query hasil augmentasi dan seluruh citra database diubah ke format keabuan (grayscale), lalu dikuantisasi dari 256 level ke 4 level (0, 1, 2, 3) untuk mereduksi noise dan efisiensi komputasi.

    Ekstraksi Fitur GLCM: Mengekstrak 6 Fitur Haralick secara kolektif:

        Contrast

        Dissimilarity

        Homogeneity

        ASM (Angular Second Moment)

        Energy

        Correlation

    Pencocokan Jarak: Menggunakan Euclidean Distance untuk membandingkan vektor 6 fitur dari query terhadap masing-masing data di database.

5. Hasil & Kesimpulan Pengujian

    Hasil Ranking: Sistem berhasil menempatkan foto_6.jpg di Peringkat 1 dengan nilai jarak Euclidean terkecil yaitu 0.0626 (jauh unggul dibanding data lain yang berada di atas 0.18).

    Visualisasi: Hasil akhir ditampilkan secara visual menggunakan matplotlib yang mensejajarkan citra query dengan deretan hasil ranking database.

    Kesimpulan Konseptual:

        Meskipun warna citra query diubah menjadi biru dan diputar, sistem tetap akurat mengenali pasangannya.

        Hal ini membuktikan bahwa algoritma GLCM menganalisis sidik jari statistik tekstur spasial dan kontras keabuan, bukan mengandalkan warna mentah atau posisi piksel absolut.
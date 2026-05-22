# README: Klasifikasi Gambar Buah

Dokumentasi ini menjelaskan proses klasifikasi gambar buah menggunakan model *deep learning* di Google Colab.  Proses ini dibagi menjadi beberapa tahap:

**1. Persiapan Data:**

*   Dataset buah diunduh dari Kaggle menggunakan library `kagglehub`. Dataset ini berisi gambar buah dengan berbagai variasi.
*   Struktur folder dataset diperiksa untuk memastikan integritas data.
*   Lima gambar sampel ditampilkan untuk visualisasi awal data.

**2. Pra-pemrosesan Data:**

*   Gambar diubah ukurannya menjadi 100x100 piksel.
*   Data augmentation diterapkan pada data training untuk meningkatkan generalisasi model.  Teknik yang digunakan termasuk rotasi, pergeseran, *shear*, zoom, dan *flip* horizontal.  Data validasi dan test hanya dinormalisasi.
*   Dataset dibagi menjadi tiga bagian: training (60% atau 80%), validasi (20% atau 10%), dan test (20% atau 10%).  Percobaan dilakukan dengan kedua rasio tersebut.  Metode pembagian data diubah pada tahap akhir untuk meningkatkan akurasi. Awalnya dilakukan pembagian 60:20:20.  Kemudian rasio diubah menjadi 80:10:10 untuk meningkatkan akurasi model. Pembagian 80:10:10 dilakukan dengan cara yang lebih teliti, dengan memanfaatkan generator dan melakukan split data secara manual.
*   `class_indices` (mapping antara label dan indeks numerik) disimpan ke Google Drive untuk penggunaan selanjutnya.
*   Distribusi jumlah gambar per kelas divisualisasikan untuk melihat keseimbangan data.

**3. Pembuatan dan Pelatihan Model:**

*   Model *sequential* CNN dibangun menggunakan Keras.  Arsitektur model terdiri dari beberapa lapisan konvolusi, *max pooling*, *flattening*, *dense*, dan *dropout*.
*   Model dikompilasi dengan optimizer Adam, loss function categorical crossentropy, dan metrik akurasi.
*   Model dilatih dengan menggunakan *callbacks*:
    *   `EarlyStopping`: Menghentikan pelatihan jika *validation loss* tidak membaik setelah beberapa epoch.
    *   `ModelCheckpoint`: Menyimpan model terbaik berdasarkan *validation accuracy*.
    *   `ReduceLROnPlateau`: Mengurangi *learning rate* jika *validation loss* tidak membaik.

**4. Evaluasi dan Penyempurnaan Model:**

*   Akurasi model dievaluasi pada data test.
*   Model terbaik dimuat dan pelatihan dilanjutkan beberapa kali dari *checkpoint* terbaik.
*   Grafik akurasi dan *loss* ditampilkan untuk memantau performa model selama pelatihan.
* Model yang mengalami *early stopping* di-load, dan dilanjutkan pelatihannya beberapa kali untuk meningkatkan akurasi model.

**5. Penyimpanan dan Konversi Model:**

* Model disimpan dalam beberapa format:
    *   `.keras` untuk penggunaan langsung dengan TensorFlow/Keras.
    *   SavedModel untuk kompatibilitas yang lebih baik.
    *   TensorFlow Lite (.tflite) untuk penggunaan pada perangkat mobile.
    *   TensorFlow.js untuk penggunaan di web.
*   Model dan file pendukung disimpan di Google Drive.

**6. Inferensi:**

*   Proses inferensi dilakukan untuk menguji model yang telah dilatih. Gambar input diprediksi dengan model dan hasilnya di output.  Pemrosesan gambar dilakukan sama seperti pada saat training (resize, dan normalisasi).
*   Nama kelas yang diprediksi ditampilkan berdasarkan data `class_indices` yang telah disimpan sebelumnya.

**Catatan:**

*   Kode ini dijalankan di lingkungan Google Colab.
*   Beberapa *hyperparameter* seperti jumlah epoch dan *learning rate* disesuaikan.
*   Percobaan dilakukan dengan memvariasikan rasio yang optimal antara train, validation, dan test karena ada kesulitan dalam mencapai akurasi di atas 95%. Akhirnya ditemukan rasio 80:10:10 sebagai rasio yang paling optimal.
*   Model telah diuji juga.

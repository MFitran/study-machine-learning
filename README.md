# Study Machine Learning 🤖

Repository ini merupakan hasil gabungan dari tugas-tugas kuliah dan praktik mandiri untuk mempelajari Machine Learning (Pembelajaran Mesin). Penggabungan ini bertujuan untuk memetakan alur belajar (*flow of study*) secara terstruktur, mulai dari konsep paling dasar hingga topik tingkat lanjut seperti *Deep Learning*.

Repositori ini terdokumentasi menggunakan **Bahasa Indonesia** sebagai bahasa pengantar utamanya untuk mempermudah pemahaman penjelasan konsep dan analisis data di dalam proyek.

---

## 🗺️ Alur Belajar & Struktur Folder

Repositori ini dibagi menjadi dua bagian utama yang mencerminkan tahapan pembelajaran:

### 📁 [01-dasar-ml-dan-uts/](file:///c:/Users/M.Fitran/Documents/study-machine-learning/01-dasar-ml-dan-uts) (Fondasi & Machine Learning Klasik)
Bagian ini berfokus pada fondasi matematika, konsep dasar *Machine Learning* klasik, pemrosesan data (*data preprocessing*), eksplorasi data (*EDA*), serta pemodelan prediktif awal. Materi disajikan secara mingguan (Minggu 1 s.d. 7) yang ditutup dengan proyek Ujian Tengah Semester (UTS):
*   **Week 1 (Regresi & Klasifikasi Dasar)**: Regresi harga/fitur kendaraan (data otomotif) dan klasifikasi biner/multikelas penyakit jantung.
*   **Week 2 (Eksplorasi Regresi & Klasifikasi)**: Regresi harga rumah di Boston dan klasifikasi kualitas air Sungai Citarum.
*   **Week 3 (KNN & Decision Trees)**: Penerapan algoritma *K-Nearest Neighbors* (KNN) dan *Decision Tree* pada analisis data inframerah dan pendapatan.
*   **Week 4 (EDA & Feature Engineering)**: Teknik analisis data eksploratif, penanganan nilai hilang, pembuatan fitur baru, dan visualisasi pada dataset Flu serta bias sosial (dataset COMPAS).
*   **Week 5 (Analisis & Peramalan Lanjut)**: Studi kasus dan visualisasi Netflix titles, analisis charts lagu Spotify, serta peramalan penjualan (Walmart sales forecasting).
*   **Week 6 (Clustering)**: Pembelajaran tanpa pengawasan menggunakan *K-Means Clustering* untuk segmentasi pelanggan ritel online dan kampanye pemasaran.
*   **Week 7 (Ensemble Learning)**: Penggabungan model menggunakan metode *Bagging* dan *Boosting* untuk meningkatkan performa regresi dan klasifikasi.
*   **UTS**: Kumpulan proyek ujian tengah semester yang mencakup klasifikasi, regresi, dan pengelompokan (*clustering*).

---

### 📁 [02-praktik-buku-dan-uas/](file:///c:/Users/M.Fitran/Documents/study-machine-learning/02-praktik-buku-dan-uas) (Praktik Lanjut, Deep Learning & UAS)
Bagian ini berfokus pada pemahaman komprehensif berbasis proyek menggunakan buku referensi populer ***Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow (2nd Edition)*** oleh Aurélien Géron. Terdiri atas latihan bab demi bab (Bab 1 s.d. 19) dan proyek Ujian Akhir Semester (UAS):
*   **Bab 1 - 9 (Dasar-dasar ML & Algoritma Lanjut)**: Penjelasan lanskap ML, proyek *end-to-end*, klasifikasi digit MNIST, mekanisme pelatihan model linier, Support Vector Machines (SVM), Decision Trees, Ensemble Learning, reduksi dimensi, dan teknik Unsupervised Learning.
*   **Bab 10 - 19 (Neural Networks & Deep Learning)**: Implementasi jaringan saraf tiruan menggunakan TensorFlow dan Keras. Mencakup pembuatan model kustom, deep computer vision (CNN), pemrosesan sekuensial (RNN), pemrosesan bahasa alami (NLP & Attention), Autoencoders, Generative Adversarial Networks (GAN), Reinforcement Learning, serta deployment model pada skala produksi.
*   **UAS**: Kumpulan proyek ujian akhir semester yang mencakup klasifikasi gambar (klasifikasi spesies ikan), klasifikasi umum, dan regresi.
*   **Buku Referensi**: Berkas PDF buku referensi tersedia secara langsung di dalam folder ini: `Hands-On_Machine_Learning_with_Scikit-Learn-Keras-and-TensorFlow-2nd-Edition-Aurelien-Geron.pdf`.

---

## 🛠️ Alat, Pustaka & Prasyarat

Untuk menjalankan kode-kode di dalam repositori ini (berkas `.ipynb`), Anda disarankan menyiapkan lingkungan kerja Python dengan pustaka-pustaka berikut:
- **Programming Language**: Python (versi 3.8 ke atas)
- **Interactive Environment**: Jupyter Notebook / JupyterLab
- **Scientific Computing**: NumPy, Pandas
- **Visualization**: Matplotlib, Seaborn
- **Machine Learning**: Scikit-Learn
- **Deep Learning**: TensorFlow (v2.x), Keras

### Cara Menjalankan Notebook Secara Lokal
1. Pastikan python dan pip terpasang.
2. Pasang dependensi yang diperlukan:
   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn tensorflow jupyter
   ```
3. Arahkan terminal ke repositori ini dan jalankan Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
4. Buka berkas `.ipynb` yang ingin dipelajari dan jalankan sel-sel kodenya.
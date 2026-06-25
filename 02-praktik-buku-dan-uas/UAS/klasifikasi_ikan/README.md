# Klasifikasi Spesies Ikan (CNN)

Notebook `klasifikasi_ikan.ipynb` menggunakan Convolutional Neural Network (CNN) dengan Keras/TensorFlow untuk mengklasifikasikan spesies ikan berdasarkan data gambar.

---

## Alur Proyek

1. **Google Drive Integration**: Menghubungkan sesi Google Colab ke Google Drive untuk membaca dataset.
2. **Ekstraksi Data**: Mengekstrak berkas ZIP dataset ke direktori Colab.
3. **Persiapan Data**: Normalisasi piksel gambar, augmentasi data (shear, zoom, horizontal flip), dan pembagian dataset (80% training / 20% validation).
4. **Arsitektur CNN**: Lapisan konvolusi (`Conv2D`), pooling (`MaxPooling2D`), Dropout untuk regularisasi, Flatten, dan lapisan Dense dengan aktivasi Softmax.
5. **Pelatihan & Evaluasi**: Pelatihan dengan optimizer Adam dan visualisasi akurasi/loss.

*Catatan: Unduh dataset terlebih dahulu dan aktifkan GPU T4 di Google Colab sebelum menjalankan model.*

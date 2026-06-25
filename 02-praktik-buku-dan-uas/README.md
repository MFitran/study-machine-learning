# Praktik Buku Lanjut & UAS

Bagian ini berfokus pada pemahaman komprehensif berbasis proyek menggunakan buku referensi *Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow (2nd Edition)* oleh Aurélien Géron, serta proyek Ujian Akhir Semester (UAS).

Buku referensi lengkap dapat diakses pada berkas: [Hands-On_Machine_Learning_with_Scikit-Learn-Keras-and-TensorFlow-2nd-Edition-Aurelien-Geron.pdf](Hands-On_Machine_Learning_with_Scikit-Learn-Keras-and-TensorFlow-2nd-Edition-Aurelien-Geron.pdf).

---

## Ringkasan Materi Praktik Buku (Bab 1 - 19)

| Bab | Topik Utama | Deskripsi Ringkas |
| :--- | :--- | :--- |
| **01** | Lanskap Machine Learning | Pengenalan jenis sistem ML, algoritma supervised/unsupervised, batch/online learning, serta tantangan utama dalam proyek ML. |
| **02** | Proyek ML End-to-End | Panduan siklus hidup proyek ML: membingkai masalah, memuat data, EDA, menyiapkan data untuk algoritma, memilih & melatih model, serta optimasi hyperparameter. |
| **03** | Klasifikasi | Latihan klasifikasi digit MNIST, analisis Confusion Matrix, evaluasi Precision/Recall, skor F1, dan kurva ROC/AUC. |
| **04** | Pelatihan Model | Dasar matematika dan optimasi Regresi Linear (Persamaan Normal, Gradient Descent), Regresi Polinomial, Regularisasi (Ridge, Lasso, Elastic Net), serta Regresi Logistik & Softmax. |
| **05** | Support Vector Machines (SVM) | Implementasi klasifikasi SVM linier/non-linier, penggunaan kernel trick (RBF, Polinomial), dan SVM untuk regresi. |
| **06** | Decision Trees | Pelatihan dan visualisasi pohon keputusan, algoritma CART, perhitungan Gini Impurity, serta kelemahan instabilitas pohon keputusan. |
| **07** | Ensemble Learning & Random Forests | Agregasi model lewat Voting Classifiers, metode Bagging/Pasting, Random Forests, algoritma Boosting (AdaBoost, Gradient Boosting, XGBoost), dan Stacking. |
| **08** | Reduksi Dimensi | Teknik memproses data berdimensi tinggi menggunakan Principal Component Analysis (PCA), Kernel PCA, dan Locally Linear Embedding (LLE). |
| **09** | Unsupervised Learning | Penerapan algoritma pengelompokan (K-Means, DBSCAN) serta pemodelan estimasi densitas dengan Gaussian Mixture Models (GMM). |
| **10** | Pengantar Neural Networks & Keras | Dasar arsitektur jaringan saraf tiruan (Perceptron, MLP), proses Backpropagation, serta pembuatan model menggunakan Keras API. |
| **11** | Pelatihan Deep Neural Networks | Solusi penanganan Vanishing/Exploding Gradients (Inisialisasi He/Glorot, Aktivasi ELU/SELU, Batch Normalization), Transfer Learning, Optimizer Cepat (Adam, RMSProp), dan Regularisasi (Dropout). |
| **12** | Kustomisasi Model & TensorFlow | Penggunaan tensor TensorFlow, kustomisasi fungsi Loss, metrik, layer, dan siklus pelatihan kustom dengan Autodiff. |
| **13** | Loading & Preprocessing Data | Efisiensi penanganan dataset besar menggunakan API tf.data, format TFRecord, dan pembuatan pipeline preproses data. |
| **14** | Deep Computer Vision | Implementasi Convolutional Neural Networks (CNN) untuk klasifikasi gambar, arsitektur populer (ResNet, AlexNet), dan Transfer Learning. |
| **15** | Processing Sequences (RNN & CNN) | Pemodelan data berurutan menggunakan Recurrent Neural Networks (RNN), arsitektur memori jangka panjang (LSTM, GRU), serta CNN 1D. |
| **16** | NLP & Attention | Pemrosesan bahasa alami menggunakan model Encoder-Decoder, mekanisme Attention, arsitektur Transformer, dan pengenalan model bahasa besar (BERT, GPT). |
| **17** | Autoencoders & GANs | Representasi fitur dengan Autoencoder dan pembuatan data sintetis menggunakan Generative Adversarial Networks (GAN). |
| **18** | Reinforcement Learning | Konsep dasar pembelajaran penguatan: Markov Decision Processes (MDP), Q-Learning, dan Deep Q-Learning (DQN). |
| **19** | Deployment Skala Besar | Teknik mendistribusikan model TensorFlow ke skala produksi menggunakan TF Serving, Google Cloud AI Platform, TF Lite, serta komputasi GPU/TPU paralel. |

---

## Proyek UAS (Ujian Akhir Semester)

Berikut adalah proyek akhir semester yang diimplementasikan pada bagian ini:
- **[klasifikasi/](UAS/klasifikasi)**: Notebook untuk tugas klasifikasi data terstruktur menggunakan algoritma machine learning klasik.
- **[klasifikasi_ikan/](UAS/klasifikasi_ikan)**: Implementasi Convolutional Neural Network (CNN) untuk mengklasifikasikan spesies ikan berdasarkan data gambar.
- **[regresi/](UAS/regresi)**: Notebook untuk melakukan pemodelan regresi pada dataset yang ditentukan.

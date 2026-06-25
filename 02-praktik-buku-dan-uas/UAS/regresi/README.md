# Regresi Deep Learning

Notebook `regresi.ipynb` berisi implementasi model regresi Multi-Layer Perceptron (MLP) menggunakan TensorFlow dan PyTorch.

---

## Perbandingan Kinerja Model

| Metrik | Model TensorFlow | Model PyTorch |
| :--- | :---: | :---: |
| **RMSE** | 13.0459 | 14.3199 |
| **R-squared** | -0.4154 | -0.7230 |
| **MSE** | 170.1955 | 205.0587 |

*Kesimpulan: Model TensorFlow memiliki tingkat kesalahan (RMSE & MSE) yang lebih rendah dibandingkan PyTorch, namun kedua model masih mengalami underfitting karena nilai R-squared negatif.*

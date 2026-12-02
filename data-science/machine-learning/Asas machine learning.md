# Asas Machine Learning

Machine learning menggunakan data untuk melatih model mengenal corak dan membuat ramalan atau pengelompokan. Mulakan dengan soalan dan baseline yang mudah sebelum memilih algoritma kompleks.

## 1. Tentukan jenis masalah

- Classification: output ialah kelas atau kategori.
- Regression: output ialah nilai berangka.
- Clustering: mencari kumpulan tanpa label sasaran.
- Anomaly detection: mengenal pemerhatian yang berbeza daripada corak biasa.

Pastikan label dan hasil yang diukur benar-benar sepadan dengan keputusan yang ingin dibuat.

## 2. Bahagikan data dengan betul

Pisahkan training set dan test set sebelum proses yang belajar parameter daripada data. Untuk pemilihan model, gunakan validation set atau cross-validation pada training data. Bagi data masa, gunakan pembahagian mengikut masa supaya data masa depan tidak bocor ke latihan.

## 3. Preprocessing dan leakage

Imputer, scaler, encoder dan feature selector perlu dipasang menggunakan training data sahaja. Gunakan Pipeline supaya preprocessing berlaku secara konsisten pada train dan test.

## 4. Contoh model classification

~~~python
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import classification_report

X, y = load_iris(return_X_y=True)

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42, stratify=y
)

model = make_pipeline(
    StandardScaler(),
    LogisticRegression(max_iter=1000)
)

model.fit(X_train, y_train)
predictions = model.predict(X_test)
print(classification_report(y_test, predictions))
~~~

Contoh menggunakan dataset latihan yang disediakan scikit-learn. Untuk dataset sendiri, periksa class balance, leakage dan kesesuaian metrik.

## 5. Pilih metrik mengikut masalah

Classification boleh menggunakan precision, recall, F1 dan ROC-AUC. Regression boleh menggunakan MAE, MSE atau RMSE. Accuracy sahaja boleh mengelirukan apabila kelas tidak seimbang.

## 6. Overfitting dan generalization

Overfitting berlaku apabila model terlalu sesuai dengan training data. Gunakan regularization, cross-validation, model lebih ringkas atau lebih banyak data yang berkualiti. Jangan memilih model berdasarkan test score berulang kali kerana test set akan hilang fungsi sebagai penilaian akhir.

## 7. Risiko model

Pertimbangkan bias data, privasi, explainability, distribution shift, monitoring dan kesan keputusan terhadap manusia. Model tidak patut digunakan untuk keputusan berisiko tinggi tanpa validasi dan pengawasan sewajarnya.

## Rujukan rasmi

- [scikit-learn Getting Started](https://scikit-learn.org/stable/getting_started.html)
- [scikit-learn User Guide](https://scikit-learn.org/stable/user_guide.html)
- [Google Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course)

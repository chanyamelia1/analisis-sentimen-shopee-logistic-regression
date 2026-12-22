# Analisis Sentimen Ulasan Pengguna Aplikasi Shopee Menggunakan Algoritma Logistic Regression

## 1. Pendahuluan

Shopee merupakan salah satu aplikasi belanja online yang banyak digunakan. Pengguna biasanya memberikan ulasan setelah menggunakan aplikasi tersebut. Ulasan yang diberikan dapat berisi pengalaman yang baik maupun keluhan. Karena jumlah ulasan cukup banyak, membaca dan mengelompokkannya satu per satu tentu membutuhkan waktu.

Pada proyek ini saya mencoba menerapkan salah satu metode dalam kecerdasan buatan untuk membantu mengelompokkan ulasan pengguna Shopee. Analisis dilakukan dengan menggunakan pengolahan teks (*text preprocessing*), pembobotan kata TF-IDF, dan algoritma Logistic Regression. Hasil akhirnya berupa klasifikasi ulasan ke dalam dua kategori, yaitu positif dan negatif.

Proyek ini dibuat untuk memenuhi tugas besar mata kuliah Artificial Intelligence sekaligus sebagai latihan menerapkan materi machine learning pada data berbentuk teks.

## 2. Tujuan

Tujuan dari pengerjaan proyek ini adalah:

1. Mengetahui gambaran isi dataset ulasan pengguna aplikasi Shopee.
2. Melakukan pembersihan teks agar data lebih siap digunakan.
3. Mengubah teks ulasan menjadi bentuk numerik menggunakan TF-IDF.
4. Membuat model klasifikasi sentimen menggunakan Logistic Regression.
5. Mengukur hasil model melalui accuracy, precision, recall, F1-score, dan confusion matrix.

## 3. Dataset yang Digunakan

Dataset yang digunakan bernama `shopee_reviews_final.csv` dan diperoleh dari repository [dicoding-sentiment-analysis-project](https://github.com/xebec51/dicoding-sentiment-analysis-project). Pada data awal terdapat 12.000 baris dengan tiga kolom utama, yaitu `review`, `rating`, dan `sentiment`.

Label sentimen pada dataset terdiri dari negatif, netral, dan positif. Untuk percobaan klasifikasi ini, saya menggunakan data dengan label **negatif** dan **positif**. Data dengan label netral tidak disertakan dalam proses pelatihan dan pengujian model.

Dataset yang digunakan tidak mencantumkan tanggal pada setiap ulasan. Oleh sebab itu, rentang waktu pengumpulan ulasan tidak dapat dijelaskan secara pasti berdasarkan file tersebut.

## 4. Tahapan Pengerjaan

Pengerjaan dilakukan menggunakan Python melalui Google Colab. Tahapan yang dilakukan adalah sebagai berikut.

### 4.1 Memeriksa Dataset

Dataset dibaca menggunakan Pandas. Setelah itu, saya memeriksa jumlah baris dan kolom, tipe data, nilai kosong, serta data yang memiliki isi duplikat. Pemeriksaan ini dilakukan untuk mengetahui kondisi data sebelum diproses lebih lanjut.

### 4.2 Preprocessing Teks

Sebelum digunakan oleh model, teks ulasan dibersihkan terlebih dahulu. Tahap yang dilakukan meliputi:

- **Case folding**, yaitu mengubah huruf menjadi huruf kecil.
- **Normalisasi Unicode**, agar karakter teks ditangani secara lebih konsisten.
- **Menghapus URL dan karakter yang tidak diperlukan**.
- **Menghapus spasi berlebih**.
- **Menghapus ulasan kosong** setelah proses pembersihan.

### 4.3 Memilih Label Sentimen

Setelah preprocessing, data dipilih hanya untuk dua kategori, yaitu positif dan negatif. Pemilihan ini menyesuaikan tujuan proyek yang berfokus pada klasifikasi dua kelas.

### 4.4 Membagi Data

Data dibagi menjadi data training dan data testing dengan perbandingan 80:20. Pembagian menggunakan `random_state=42` dan `stratify` agar proporsi kelas tetap terjaga pada kedua bagian data.

### 4.5 Mengubah Teks dengan TF-IDF

Teks ulasan tidak dapat langsung diproses oleh algoritma klasifikasi. Oleh karena itu, saya menggunakan TF-IDF untuk mengubah kata-kata pada ulasan menjadi nilai numerik. Pada percobaan ini digunakan `TfidfVectorizer` dengan batas maksimal 5.000 fitur.

### 4.6 Melatih Model Logistic Regression

Data hasil TF-IDF digunakan untuk melatih model Logistic Regression. Model kemudian digunakan untuk memprediksi sentimen pada data testing yang tidak dipakai saat pelatihan.

### 4.7 Evaluasi Model

Hasil prediksi dibandingkan dengan label sebenarnya. Evaluasi dilakukan menggunakan accuracy, precision, recall, F1-score, dan confusion matrix untuk melihat jumlah prediksi yang benar maupun yang masih keliru.

## 5. Hasil dan Pembahasan

Berdasarkan hasil eksekusi terakhir di Google Colab, pembagian data dan hasil evaluasi model adalah sebagai berikut.

| Keterangan | Jumlah/Nilai |
|---|---:|
| Data training | 6.119 |
| Data testing | 1.530 |
| Akurasi | **91,37%** |

### 5.1 Classification Report

| Kelas | Precision | Recall | F1-score | Support |
|---|---:|---:|---:|---:|
| Negatif | 0,89 | 0,94 | 0,92 | 782 |
| Positif | 0,94 | 0,88 | 0,91 | 748 |
| Macro average | 0,92 | 0,91 | 0,91 | 1.530 |
| Weighted average | 0,91 | 0,91 | 0,91 | 1.530 |

Dari hasil tersebut, model memperoleh akurasi sebesar 91,37%. Nilai precision untuk kelas positif adalah 0,94, sedangkan recall untuk kelas negatif adalah 0,94. Hasil ini memperlihatkan bahwa model cukup baik dalam mengenali kedua kategori pada data testing, walaupun masih terdapat beberapa ulasan yang salah diklasifikasikan.

### 5.2 Confusion Matrix

Confusion matrix berikut menunjukkan perbandingan antara sentimen sebenarnya dan hasil prediksi model. Baris menunjukkan label sebenarnya, sedangkan kolom menunjukkan label hasil prediksi.

| Aktual / Prediksi | Negatif | Positif |
|---|---:|---:|
| Negatif | 738 | 44 |
| Positif | 88 | 660 |

![Confusion Matrix hasil pengujian](results/confusion_matrix.png)

Berdasarkan tabel tersebut, sebanyak 738 ulasan negatif dan 660 ulasan positif berhasil diprediksi dengan benar. Sementara itu, 44 ulasan negatif diprediksi sebagai positif dan 88 ulasan positif diprediksi sebagai negatif. Jadi, terdapat 1.398 prediksi benar dari total 1.530 data testing.

## 6. Kesimpulan

Dari percobaan yang telah dilakukan, saya dapat menyimpulkan bahwa algoritma Logistic Regression yang menggunakan pembobotan TF-IDF dapat digunakan untuk mengklasifikasikan ulasan Shopee ke dalam sentimen positif dan negatif. Pada pengujian menggunakan 1.530 data testing, model memperoleh akurasi sebesar 91,37%.

Walaupun hasilnya sudah cukup baik pada dataset yang digunakan, masih terdapat prediksi yang belum sesuai dengan label sebenarnya. Karena itu, model ini masih dapat dikembangkan, misalnya dengan mencoba metode preprocessing lain, mengatur parameter model, atau membandingkannya dengan algoritma klasifikasi yang berbeda. Hasil evaluasi ini hanya menggambarkan kinerja model pada pembagian data dalam percobaan ini.

## 7. Perangkat dan Library

Perangkat dan library yang digunakan dalam proyek ini antara lain:

- Python
- Google Colab
- Pandas dan NumPy
- Matplotlib dan Seaborn
- Scikit-learn
- Joblib

## 8. Cara Menjalankan Program

1. Unduh repository ini ke komputer atau buka notebook melalui Google Colab.
2. Siapkan file dataset `shopee_reviews_final.csv`.
3. Unggah dataset ke sesi Google Colab ketika diminta oleh notebook.
4. Jalankan setiap sel notebook secara berurutan dari bagian awal.
5. Perhatikan hasil preprocessing, pelatihan, dan evaluasi yang ditampilkan.

## 9. Susunan Folder

```text
analisis-sentimen-shopee-logistic-regression/
├── README.md
├── requirements.txt
├── dataset/
│   └── shopee_reviews_final.csv
├── notebook/
│   └── Tugas_Besar_AI_Analisis_Sentimen_Shopee.ipynb
├── model/
│   ├── model_logistic_regression.pkl
│   └── tfidf_vectorizer.pkl
└── results/
    ├── confusion_matrix.png
    └── hasil_prediksi_sentimen_shopee.csv
```

## 10. Identitas Proyek

- Mata Kuliah: Artificial Intelligence
- Program Studi: Ilmu Komputer
- Institusi: Universitas HKBP Nommensen Pematangsiantar
- Jenis Tugas: Tugas Besar Individu
- Topik: Analisis Sentimen
- Algoritma: Logistic Regression

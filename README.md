# 📊 Analisis Sentimen Menggunakan Natural Language Processing (NLP)

![NLP](https://img.shields.io/badge/Domain-NLP-blue)
![Sentiment](https://img.shields.io/badge/Task-Sentiment%20Analysis-green)
![Model](https://img.shields.io/badge/Model-Logistic%20Regression-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)

---

## 👩‍🎓 Informasi Mahasiswa
- **Nama** : Maylani Kusuma Wardhani  
- **NIM** : 202210370311123  
- **Kelas** : NLP C  

📌 **Google Colab**  
🔗 https://colab.research.google.com/drive/16jJB0j-09TDeajztkxm10IxWzThlRzaa  

📌 **Dataset (Hugging Face)**  
🔗 https://huggingface.co/datasets/MrbBakh/Twitter_Sentiment  

---

## 📖 Pendahuluan

### 🔍 Latar Belakang
Analisis sentimen merupakan salah satu penerapan utama dalam **Natural Language Processing (NLP)** yang bertujuan untuk mengidentifikasi polaritas emosi dalam suatu teks, seperti **positif**, **negatif**, atau **netral**.

Pada proyek ini, dilakukan analisis sentimen terhadap data teks menggunakan beberapa teknik representasi teks, yaitu:
- **Bag of Words (BoW)**
- **TF-IDF**
- **Word2Vec**

Ketiga metode tersebut dibandingkan untuk melihat efektivitasnya dalam meningkatkan performa model klasifikasi.

---

### 🎯 Tujuan Penelitian
Tujuan dari implementasi ini adalah:
1. Melakukan preprocessing pada data teks
2. Mengonversi teks menjadi bentuk numerik
3. Melatih model klasifikasi sentimen
4. Mengevaluasi performa model
5. Membandingkan efektivitas BoW, TF-IDF, dan Word2Vec

---

## 🧪 Metodologi

### 📂 Dataset
Dataset yang digunakan berupa file CSV berisi:
- Teks (tweet)
- Label sentimen

Dataset diambil dari platform **Hugging Face** dan diproses sebelum digunakan untuk pelatihan model.

---

### 🧹 Preprocessing Data
Tahapan preprocessing yang diterapkan:

1. **Lowercasing**  
   Mengubah seluruh teks menjadi huruf kecil untuk konsistensi.

2. **Pembersihan Teks**  
   - Menghapus tanda baca
   - Menghapus stopwords  
   Tujuannya adalah menghilangkan kata yang tidak berkontribusi terhadap sentimen.

3. **Tokenisasi & Lemmatization**  
   - Tokenisasi: Memecah teks menjadi kata
   - Lemmatization: Mengubah kata ke bentuk dasarnya

Tahapan ini bertujuan untuk mengurangi noise dan meningkatkan kualitas fitur.

---

## 🔢 Representasi Teks

Setelah preprocessing, teks dikonversi ke bentuk numerik menggunakan tiga pendekatan:

### 1️⃣ Bag of Words (BoW)
- Representasi berdasarkan frekuensi kemunculan kata
- Sederhana dan cepat
- Tidak mempertimbangkan konteks kata

### 2️⃣ TF-IDF (Term Frequency – Inverse Document Frequency)
- Memberikan bobot kata berdasarkan kepentingannya
- Mengurangi pengaruh kata yang terlalu sering muncul
- Umumnya memberikan performa lebih stabil dibanding BoW

### 3️⃣ Word2Vec
- Menggunakan word embedding
- Mampu menangkap makna semantik dan hubungan antar kata
- Lebih kompleks dan membutuhkan data lebih banyak

---

## 🤖 Model Klasifikasi

Model yang digunakan dalam eksperimen ini adalah:
- **Logistic Regression**

Model ini dipilih karena:
- Sederhana dan efisien
- Cocok sebagai baseline klasifikasi teks
- Mudah dibandingkan antar representasi fitur

---

## 📈 Evaluasi Model

Setiap kombinasi metode representasi teks dan model dievaluasi menggunakan metrik berikut:
- **Accuracy**
- **Precision**
- **Recall**
- **F1-Score**

### 📊 Interpretasi Hasil
- **BoW**  
  Memberikan hasil cukup baik pada data sederhana, namun kurang memahami konteks.

- **TF-IDF**  
  Umumnya lebih unggul karena mempertimbangkan bobot kata dalam seluruh dokumen.

- **Word2Vec**  
  Mampu menangkap makna semantik dan hubungan kata, cocok untuk teks yang lebih kompleks.

---

## 🧠 Kesimpulan dan Saran

### ✅ Kesimpulan
- TF-IDF dan Word2Vec menunjukkan performa yang lebih baik dibandingkan BoW
- Word2Vec unggul dalam memahami makna kata, namun memerlukan sumber daya lebih besar
- TF-IDF menjadi pilihan yang seimbang antara performa dan efisiensi

---

### 💡 Saran Pengembangan
- Menggunakan dataset yang lebih besar untuk memaksimalkan Word2Vec
- Mencoba model lain seperti:
  - Support Vector Machine (SVM)
  - Random Forest
- Mengimplementasikan model deep learning seperti:
  - LSTM
  - Transformer (BERT)

---

## 📌 Catatan
Repositori ini dibuat sebagai bagian dari tugas mata kuliah  
**Natural Language Processing (NLP)** dan bertujuan untuk memahami serta membandingkan berbagai teknik representasi teks dalam analisis sentimen.

✨ *Silakan eksplorasi, kembangkan, dan gunakan sebagai referensi pembelajaran.*

# Customers-Sentiment
# 😊 Customer Satisfaction & Sentiment Analysis

Project ini bertujuan untuk menganalisis **kepuasan pelanggan** dan **sentimen pelanggan** berdasarkan data survei.  
Analisis dilakukan untuk memahami persepsi pelanggan terhadap layanan, fitur, kemudahan penggunaan, serta kecenderungan pelanggan dalam merekomendasikan produk.

---

## 📌 Ringkasan Project
Project ini menggabungkan **analisis kepuasan pelanggan (Customer Satisfaction Analysis)** dan **analisis sentimen berbasis teks** untuk memperoleh insight yang lebih komprehensif.  
Hasil analisis digunakan untuk mengidentifikasi faktor utama yang memengaruhi **overall rating**, serta memahami opini pelanggan dari feedback teks.

---

## 🗂️ Gambaran Dataset

- **Jumlah Data**: 1.462 respon survei  
- **Jumlah Fitur**: 9 kolom  
- **Tipe Data**:
  - Datetime: 1
  - Float (skor rating): 6
  - Object (ID & teks): 2
- **Catatan**: Beberapa kolom rating memiliki missing value dan dilakukan data cleaning sebelum analisis.

---

## 📊 Struktur Dataset

```text
├── id_survey
├── date_of_survey
├── overall_rating
├── customer_service
├── features
├── value_for_money
├── ease_of_use
├── likelihood_to_recommend
└── overall_text           
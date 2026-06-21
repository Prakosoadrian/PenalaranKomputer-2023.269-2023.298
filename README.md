Vinito Adrian Prakoso - 2023.269
M. Rayya Anugrahing Gusty - 2023.298


# ⚖️ Sistem Penalaran Berbasis Kasus (Case-Based Reasoning) - Putusan Pidana Asusila

![Python Version](https://img.shields.io/badge/python-3.8%2B-blue)
![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-orange)
![NLP](https://img.shields.io/badge/NLP-TF--IDF%20%7C%20BERT-green)
![Status](https://img.shields.io/badge/Status-Active-success)

Proyek ini adalah implementasi sistem **Case-Based Reasoning (CBR)** berbasis *Natural Language Processing* (NLP) dan *Machine Learning* untuk menganalisis dokumen putusan pengadilan Republik Indonesia. Secara spesifik, proyek ini dikonfigurasi untuk menangani kasus **Pidana Kejahatan Terhadap Kesusilaan / Asusila** (seperti perzinahan, eksibisionisme, pencabulan, dan pelanggaran UU ITE/Pornografi).

Sistem ini memproses dokumen PDF putusan mentah dari direktori Mahkamah Agung, mengekstraksi entitas hukum penting secara otomatis, dan mencari preseden (kasus serupa di masa lalu) untuk **merekomendasikan dan memprediksi Amar Putusan** pada kasus yang baru diajukan.

---

## 📑 Daftar Isi
1. [Fitur Utama](#-fitur-utama)
2. [Struktur Direktori Proyek](#-struktur-direktori-proyek)
3. [Prasyarat & Instalasi](#-prasyarat--instalasi)
4. [Alur Kerja Pipeline (End-to-End)](#-alur-kerja-pipeline-end-to-end)
5. [Cara Menjalankan Sistem](#-cara-menjalankan-sistem)
6. [Contoh Penggunaan & Prediksi](#-contoh-penggunaan--prediksi)
7. [Konfigurasi & Tuning](#-konfigurasi--tuning)
8. [Troubleshooting (Pemecahan Masalah)](#-troubleshooting)
9. [Catatan Privasi & Etika](#-catatan-privasi--etika)

---

## 🌟 Fitur Utama
* **Ekstraksi Teks PDF Otomatis:** Konversi PDF putusan menjadi teks mentah dengan `pdfminer.six` yang tangguh terhadap *watermark*, *header*, dan *footer* MA.
* **Ekstraksi Informasi Hukum Berbasis Heuristik & Regex:** Secara presisi menarik *Nama Terdakwa, Ringkasan Fakta (Dakwaan), Argumen Hukum (Pertimbangan Hakim), Pasal yang didakwakan*, hingga *Kategori Amar Putusan* khusus ranah pidana.
* **Sistem Temu Kembali (Retrieval) Cerdas:** Menggunakan **TF-IDF Vectorizer** (dan *BERT Embeddings* opsional) untuk menghitung *Cosine Similarity* guna menemukan kasus paling relevan.
* **Prediksi Amar Putusan:** Menebak hasil putusan (misal: *Terbukti Bersalah, Bebas, Lepas*) menggunakan algoritma K-Nearest Neighbors (KNN) berbasis *Majority Vote* dari preseden tertinggi.
* **Evaluasi Model Terintegrasi:** Mengukur keandalan *retrieval* dan *prediction* dengan metrik *Precision, Recall, Accuracy, F1-Score*, dan menghasilkan visualisasi grafik batang secara otomatis.

---

## 📁 Struktur Direktori Proyek
Pastikan folder kerja Anda (terutama jika menggunakan VS Code) diatur seperti *tree* di bawah ini agar skrip dapat berjalan tanpa kendala `Path Not Found`.

```text
📦 Proyek_CBR_Asusila
 ┣ 📂 PDFs_Putusan         # [WAJIB DIBUAT] Letakkan file .pdf putusan mentah Anda di sini
 ┣ 📂 data                 # Folder utama untuk output pemrosesan
 ┃ ┣ 📂 raw                # Teks mentah (.txt) ekstraksi dari PDF
 ┃ ┣ 📂 processed          # Data terstruktur hasil ekstraksi Tahap 2 (cases_processed.csv)
 ┃ ┗ 📂 eval               # Hasil evaluasi model (CSV matriks & .png grafik performa)
 ┣ 📂 Scraper_CSVs         # Data metadata / CSV inisial (Tahap 1)
 ┣ 📂 logs                 # File log sistem (misal: cleaning.log)
 ┣ 📜 00_Pipeline_Utama_CBR.ipynb # FILE EKSEKUSI UTAMA (Jupyter Notebook)
 ┣ 📜 requirements.txt     # Daftar pustaka Python (Dependencies)
 ┗ 📜 README.md            # Dokumentasi proyek (File ini)
# Proposal Penelitian

## Judul
Analisis Perbandingan Kinerja Algoritma Random Forest, XGBoost, dan LightGBM dalam Klasifikasi Multikelas Serangan Siber Menggunakan Pendekatan Cross-Dataset Evaluation

## 1. Latar Belakang
Serangan siber pada jaringan menghasilkan pola trafik yang beragam. Network Intrusion Detection System (NIDS) berbasis machine learning dapat mempelajari pola trafik untuk membedakan trafik normal dan berbagai kategori serangan. Namun, kinerja model yang tinggi pada satu dataset belum tentu menunjukkan kemampuan generalisasi pada lingkungan atau dataset berbeda.

Permasalahan penting dalam penelitian IDS adalah perbedaan distribusi trafik, fitur, teknik ekstraksi, dan taksonomi label antar dataset. Karena itu, evaluasi lintas dataset diperlukan untuk menguji sejauh mana model mempertahankan kinerja ketika diuji pada sumber data yang berbeda. Penelitian ini membandingkan Random Forest, XGBoost, dan LightGBM dengan prosedur eksperimen yang terkontrol.

## 2. Rumusan Masalah
1. Bagaimana kinerja Random Forest, XGBoost, dan LightGBM pada klasifikasi multikelas serangan siber di masing-masing dataset?
2. Bagaimana perubahan kinerja ketiga algoritma ketika diuji pada dataset berbeda dari dataset pelatihan?
3. Algoritma mana yang memberikan kompromi terbaik antara Macro-F1, per-class recall, dan biaya komputasi pada skenario yang diuji?
4. Kelas serangan apa yang paling sulit digeneralisasi lintas dataset?

## 3. Tujuan
1. Membangun pipeline klasifikasi multikelas untuk Random Forest, XGBoost, dan LightGBM.
2. Mengevaluasi model secara in-domain dan cross-dataset.
3. Membandingkan hasil menggunakan metrik yang sesuai untuk data tidak seimbang.
4. Menganalisis penurunan kinerja dan pola kesalahan antar dataset.

## 4. Batasan Penelitian
- Fokus pada data flow/record dari dataset publik; bukan inspeksi paket real-time.
- Algoritma utama: Random Forest, XGBoost, LightGBM.
- Dataset rencana: CICIDS2017, CSE-CIC-IDS2018, UNSW-NB15.
- Klasifikasi multikelas dilakukan pada taksonomi label yang telah dipetakan secara eksplisit.
- Cross-dataset hanya dilakukan pada subset fitur/kelas yang dapat diselaraskan secara metodologis.
- Penelitian tidak mengklaim deteksi zero-day hanya berdasarkan pengujian lintas dataset.

## 5. Kontribusi yang Diharapkan
Kontribusi penelitian adalah evaluasi komparatif yang tidak berhenti pada pembagian train-test acak dari satu dataset, tetapi juga menguji generalisasi lintas sumber data. Hasilnya diharapkan memberi gambaran tentang kestabilan model, kelas yang sulit dikenali, dan batasan penerapan model IDS pada domain trafik berbeda.

## 6. Rencana Hasil
Hasil yang akan dilaporkan meliputi distribusi kelas, tabel metrik per model dan dataset, confusion matrix, per-class recall, waktu pelatihan/inferensi, serta perbandingan in-domain versus cross-dataset. Seluruh angka diisi setelah eksperimen dijalankan.

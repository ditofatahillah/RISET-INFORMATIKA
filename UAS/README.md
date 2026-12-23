# Riset Informatika — UAS

## Analisis Perbandingan Algoritma Decision Tree dan Random Forest dalam Klasifikasi Aktivitas Trafik Firewall Menggunakan Dataset Internet Firewall Data

Repositori ini memuat dokumentasi lengkap, dataset, kode eksperimen, hasil evaluasi empiris, serta materi presentasi UAS untuk mata kuliah **Riset Informatika**. Penelitian ini membandingkan kinerja algoritma **Decision Tree** dan **Random Forest** dalam mengklasifikasikan empat tindakan firewall (`allow`, `deny`, `drop`, dan `reset-both`) menggunakan dataset publik **Internet Firewall Data** dari UCI Machine Learning Repository, pada dua skenario data: **Skenario A (data asli)** dan **Skenario B (data unik setelah deduplikasi)**.

> **Status:** Seluruh tahapan penelitian UAS telah selesai dieksekusi di Google Colab (EDA, preprocessing, pemodelan, evaluasi, dokumentasi, dan presentasi). Seluruh angka metrik yang dilaporkan berasal dari hasil eksekusi aktual pada folder [`06-Hasil-Eksperimen/`](./06-Hasil-Eksperimen/).

---

## Informasi Peneliti

| Komponen | Keterangan |
|---|---|
| **Nama** | Muhammad Panandito Fatahillah |
| **NPM** | 23081010200 |
| **Program Studi** | Informatika |
| **Mata Kuliah** | Riset Informatika |
| **Kelas** | Riset Informatika C081 |
| **Tahun** | 2026 |

---

## Evolusi Judul dan Alasan Pemilihan Judul Terbaru

Selama rangkaian perkuliahan Riset Informatika (dari tahap UTS, penyusunan draft awal UAS, hingga finalisasi proposal dan eksperimen UAS), terdapat tiga iterasi judul penelitian. Judul terbaru yang digunakan saat ini (**sesuai dokumen proposal di [`01-Proposal/`](./01-Proposal/)**) dipilih setelah mempertimbangkan kelayakan teknis, ketersediaan serta ukuran dataset, dan kemampuan eksekusi eksperimen secara tuntas di Google Colab.

### Perbandingan Ketiga Judul Penelitian

| Aspek Perbandingan | 1. Judul UTS (Awal) | 2. Judul Draft UAS (Sebelumnya) | 3. Judul Final UAS (Terbaru — Digunakan) |
|---|---|---|---|
| **Judul** | *Analisis Pengaruh Interval Agregasi Data terhadap Akurasi Prediksi Volume Trafik Jaringan pada Horizon Prediksi yang Sama* | *Analisis Perbandingan Kinerja Algoritma Random Forest, XGBoost, dan LightGBM dalam Klasifikasi Multikelas Serangan Siber Menggunakan Pendekatan Cross-Dataset Evaluation* | *Analisis Perbandingan Algoritma Decision Tree dan Random Forest dalam Klasifikasi Aktivitas Trafik Firewall Menggunakan Dataset Internet Firewall Data* |
| **Tugas / Masalah** | Regresi deret waktu (*time-series forecasting* volume `n_bytes`) | Klasifikasi multikelas serangan siber (*in-domain* & *cross-dataset*) | Klasifikasi multikelas tindakan firewall (`allow`, `deny`, `drop`, `reset-both`) |
| **Dataset** | CESNET-TimeSeries24 (40 minggu, multientitas, interval 10 menit & 1 jam) | CICIDS2017, CSE-CIC-IDS2018, UNSW-NB15 (3 dataset besar eksternal) | Internet Firewall Data — UCI (`dataset.csv` / `log2.csv`) |
| **Ukuran & Karakteristik Data** | Besar dan tersebar dalam banyak file seri per institusi/subnet/IP; perlu penyelarasan timestamp lintas resolusi | Sangat besar (hingga **puluhan GB** total antar dataset), tidak dapat disimpan di repositori Git, dan membutuhkan harmonisasi skema fitur & label lintas dataset | Ringan (**~2,7 MB**, **65.532 baris**, **12 kolom**, 0 *missing values*), dapat disimpan langsung di repositori |
| **Kebutuhan Komputasi (Google Colab)** | Tinggi untuk pemrosesan banyak seri lintas resolusi dan pembentukan fitur lag | Sangat tinggi; rawan keterbatasan RAM, penyimpanan, dan batas waktu runtime Google Colab gratis | Ringan dan cepat; seluruh pipeline (EDA, preprocessing, 4 eksperimen model) selesai dalam hitungan detik di Google Colab |
| **Algoritma** | Random Forest Regression (+ baseline naif) | Random Forest, XGBoost, LightGBM | Decision Tree dan Random Forest |
| **Status Pelaksanaan** | Proposal / rencana penelitian (UTS) | Draft kerangka / template (belum dieksekusi) | **Selesai dieksekusi penuh** dengan hasil empiris aktual & terdokumentasi |

### Mengapa Menggunakan Judul Terbaru?

Alasan utama peralihan ke judul **Internet Firewall Data (Decision Tree vs Random Forest)** adalah **feasibilitas dataset dan kesiapan eksekusi penuh di Google Colab**:

1. **Dataset Jauh Lebih Ringan, Publik, dan Siap Pakai:**
   - Pada **draft UAS sebelumnya**, penggunaan tiga dataset besar (`CICIDS2017`, `CSE-CIC-IDS2018`, dan `UNSW-NB15`) membutuhkan ruang unduh dan pemrosesan hingga **puluhan GB**, sehingga dataset tidak dapat disertakan langsung di repositori dan berat untuk diproses secara berulang di Google Colab.
   - Demikian pula pada **judul UTS**, `CESNET-TimeSeries24` mencakup ratusan seri deret waktu selama ~40 minggu dengan beberapa resolusi agregasi yang memerlukan tahap kurasi dan penyelarasan data yang kompleks.
   - Sebaliknya, **Internet Firewall Data** dari UCI Machine Learning Repository hanya berukuran **~2,7 MB** dengan **65.532 baris** dan **12 atribut** tanpa *missing values*, sehingga salinan aslinya dapat disertakan langsung pada folder [`02-Dataset/`](./02-Dataset/) dan langsung dijalankan di Google Colab maupun komputer pribadi tanpa hambatan RAM atau penyimpanan.
2. **Eksperimen Dapat Dituntaskan dan Direplikasi 100%:**
   - Karena dataset ringan dan terstruktur rapi, seluruh alur eksperimen — mulai dari EDA, pembersihan duplikasi, *stratified split*, pelatihan model, hingga evaluasi per kelas — dapat dijalankan sepenuhnya dari awal sampai akhir tanpa mengandalkan *placeholder* angka.
   - Siapa pun yang membuka repositori ini dapat langsung mereplikasi hasil eksperimen menggunakan file `dataset.csv` dan ketiga notebook di `05-Kode/`.
3. **Tetap Relevan di Bidang Keamanan Jaringan & Memiliki Isu Metodologis yang Nyata:**
   - Penelitian tetap berada pada rumpun kajian **Jaringan Komputer, Keamanan Jaringan, dan Machine Learning**.
   - Meskipun ringan, dataset ini memiliki tantangan empiris yang konkret untuk diuji secara ilmiah, yaitu **duplikasi identik sebesar 12,76% (8.362 baris)** yang terkonsentrasi pada kelas `deny` (46,34%) serta **ketidakseimbangan kelas ekstrem** pada kelas `reset-both` (hanya 54 baris atau 0,082%).

---

## Struktur Repositori `UAS/`

Setiap subfolder memiliki `README.md` tersendiri yang merinci seluruh isi file di dalamnya. Untuk subfolder yang hanya berisi dokumen `.docx`, versi `.md` teks lengkap juga telah disediakan agar mudah dibaca langsung di repositori.

```text
UAS/
├── LICENSE
├── README.md                                                                       # Dokumentasi utama UAS & perbandingan judul
├── 01-Proposal/
│   ├── README.md                                                                   # Penjelasan isi folder proposal
│   ├── Proposal_Penelitian_Internet_Firewall_Data_Muhammad_Panandito_Fatahillah.docx
│   └── Proposal_Penelitian_Internet_Firewall_Data_Muhammad_Panandito_Fatahillah.md # Versi Markdown lengkap
├── 02-Dataset/
│   ├── README.md                                                                   # Profil dataset, atribut, dan distribusi kelas
│   └── dataset.csv                                                                 # Salinan Internet Firewall Data (65.532 baris)
├── 03-Researh-Gap/
│   ├── README.md                                                                   # Ringkasan celah penelitian
│   ├── Research_Gap_Internet_Firewall_Data.docx
│   └── Research_Gap_Internet_Firewall_Data.md                                      # Versi Markdown lengkap
├── 04-Metodologi/
│   ├── README.md                                                                   # Ringkasan rancangan metodologi & validitas
│   ├── Metodologi_Penelitian_Internet_Firewall_Data.docx
│   └── Metodologi_Penelitian_Internet_Firewall_Data.md                             # Versi Markdown lengkap
├── 05-Kode/
│   ├── README.md                                                                   # Panduan urutan eksekusi notebook
│   ├── 01_EDA_Internet_Firewall_Data_Revisi.ipynb                                  # Exploratory Data Analysis
│   ├── 02_Preprocessing_Internet_Firewall_Data.ipynb                               # Pembentukan Skenario A & B, encoding, split 80:20
│   └── 03_Modeling_DecisionTree_RandomForest.ipynb                                 # Pelatihan & evaluasi 4 eksperimen
├── 06-Hasil-Eksperimen/
│   ├── README.md                                                                   # Rincian luaran & tabel hasil aktual
│   ├── ringkasan_eda_kolom.csv                                                     # Profil 12 kolom hasil EDA
│   ├── hasil_preprocessing_firewall.zip                                            # Split train/test Skenario A & B + label mapping
│   └── hasil_evaluasi_model_firewall.zip                                           # Tabel metrik agregat & per kelas
└── 07-Presentasi/
    ├── README.md                                                                   # Garis besar 15 slide & keterangan video
    ├── PPT_23081010200_Muhammad Panandito Fatahillah.pptx                          # Salindia presentasi UAS (15 slide)
    └── Video Presentasi_230081010200_Muhammad Panandito Fatahillah-v2.mp4          # Video presentasi UAS
```

---

## Ringkasan Metodologi dan Hasil Eksperimen

### Rancangan Eksperimen

- **Dataset:** Internet Firewall Data (UCI Machine Learning Repository, DOI: `10.24432/C5131M`), 11 fitur numerik trafik + 1 target `Action` (`allow=0`, `deny=1`, `drop=2`, `reset-both=3`).
- **Dua Skenario Data:**
  - **Skenario A (Data Asli):** 65.532 baris → 52.425 *training* (80%) & 13.107 *testing* (20%). Ditemukan **1.898 baris identik** yang muncul pada *training* sekaligus *testing* (potensi *data leakage*).
  - **Skenario B (Data Unik):** 57.170 baris setelah `drop_duplicates()` → 45.736 *training* (80%) & 11.434 *testing* (20%). Tidak terdapat duplikasi lintas subset sehingga menjadi acuan utama interpretasi.
- **Konfigurasi Model (`scikit-learn`):**
  - **Decision Tree:** `DecisionTreeClassifier(criterion='gini', class_weight='balanced', random_state=42)`
  - **Random Forest:** `RandomForestClassifier(n_estimators=100, criterion='gini', class_weight='balanced', random_state=42, n_jobs=-1)`

### Ringkasan Hasil Evaluasi Aktual

| Skenario | Algoritma | Accuracy | Macro F1 | Balanced Accuracy | Recall `reset-both` (n=11) | Waktu Training |
|---|---|---:|---:|---:|---:|---:|
| A — Data asli | Decision Tree | 99,79% | 86,73% | 0,8621 | 45,45% (5/11) | 0,1734 dtk |
| A — Data asli | Random Forest | 99,78% | 85,50% | 0,8165 | 27,27% (3/11) | 3,4479 dtk |
| **B — Data unik** | **Decision Tree** | **99,85%** | **92,45%** | **0,8847** | **54,55% (6/11)** | **0,0930 dtk** |
| B — Data unik | Random Forest | 99,80% | 82,44% | 0,7936 | 18,18% (2/11) | 2,4871 dtk |

**Temuan Utama:**
1. *Accuracy* seluruh model sangat tinggi (>99,7%), tetapi **Macro F1** dan **Balanced Accuracy** memperlihatkan perbedaan kemampuan klasifikasi yang jelas pada kelas minoritas `reset-both`.
2. Pada **Skenario B (data unik)**, **Decision Tree** mencapai performa tertinggi (*Accuracy* **99,85%**, *Macro F1* **92,45%**, *Balanced Accuracy* **0,8847**) dengan waktu pelatihan jauh lebih singkat dibandingkan Random Forest.
3. Penghapusan 8.362 baris duplikat mengubah komposisi kelas secara signifikan (khususnya `deny` berkurang 46,34%) dan memengaruhi kedua algoritma secara berbeda.
4. Karena kelas `reset-both` hanya memiliki 11 sampel uji, hasil per kelas tetap memiliki ketidakpastian tinggi dan kesimpulan dibatasi pada dataset serta konfigurasi eksperimen ini.

---

## Cara Menjalankan Notebook di Google Colab

1. Buka notebook di [`05-Kode/`](./05-Kode/) secara berurutan pada Google Colab:
   - `01_EDA_Internet_Firewall_Data_Revisi.ipynb` — unggah [`02-Dataset/dataset.csv`](./02-Dataset/dataset.csv) untuk menghasilkan `ringkasan_eda_kolom.csv`.
   - `02_Preprocessing_Internet_Firewall_Data.ipynb` — unggah [`02-Dataset/dataset.csv`](./02-Dataset/dataset.csv) untuk menghasilkan `hasil_preprocessing_firewall.zip`.
   - `03_Modeling_DecisionTree_RandomForest.ipynb` — unggah `hasil_preprocessing_firewall.zip` (atau file CSV di dalamnya) untuk menjalankan 4 eksperimen dan menghasilkan `hasil_evaluasi_model_firewall.zip`.
2. Seluruh luaran eksekusi terdahulu tersimpan rapi di [`06-Hasil-Eksperimen/`](./06-Hasil-Eksperimen/).

---

## Status Luaran UAS

| Luaran | Folder | Status |
|---|---|---|
| Proposal Penelitian (`.docx` & `.md`) | [`01-Proposal/`](./01-Proposal/) | Selesai |
| Dataset Internet Firewall Data (`dataset.csv`) | [`02-Dataset/`](./02-Dataset/) | Tersedia |
| Analisis Research Gap (`.docx` & `.md`) | [`03-Researh-Gap/`](./03-Researh-Gap/) | Selesai |
| Metodologi Penelitian (`.docx` & `.md`) | [`04-Metodologi/`](./04-Metodologi/) | Selesai |
| Notebook Eksperimen (EDA, Preprocessing, Modeling) | [`05-Kode/`](./05-Kode/) | Selesai |
| Hasil Evaluasi & Preprocessing Aktual | [`06-Hasil-Eksperimen/`](./06-Hasil-Eksperimen/) | Selesai |
| PPT (15 Slide) & Video Presentasi | [`07-Presentasi/`](./07-Presentasi/) | Selesai |

---

## Lisensi

Repositori ini menggunakan lisensi sesuai file [`LICENSE`](./LICENSE).

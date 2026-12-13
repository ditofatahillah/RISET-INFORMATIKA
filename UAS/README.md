# Riset Informatika — UAS
## Analisis Perbandingan Kinerja Algoritma Random Forest, XGBoost, dan LightGBM dalam Klasifikasi Multikelas Serangan Siber Menggunakan Pendekatan Cross-Dataset Evaluation

Repositori ini berisi dokumentasi dan kerangka eksperimen UAS untuk penelitian klasifikasi multikelas serangan jaringan menggunakan Random Forest, XGBoost, dan LightGBM.

> **Status:** kerangka UAS dan materi presentasi telah disiapkan. Angka hasil eksperimen, grafik, serta kesimpulan empiris harus diisi setelah notebook dijalankan pada dataset yang benar. Tidak ada nilai metrik yang direkayasa.

## Struktur repositori

```text
Riset-Informatika/
├── README.md
├── requirements.txt
├── .gitignore
└── UAS/
    ├── 01-Proposal/
    │   ├── README.md
    │   └── Proposal_Penelitian.md
    ├── 02-Dataset/
    │   ├── README.md
    │   └── data_dictionary_template.md
    ├── 03-Research-Gap/
    │   ├── README.md
    │   └── research_gap.md
    ├── 04-Metodologi/
    │   ├── README.md
    │   └── metodologi.md
    ├── 05-Kode/
    │   ├── README.md
    │   └── colab_experiment_template.ipynb
    ├── 06-Hasil-Eksperimen/
    │   ├── README.md
    │   └── figures/
    └── 07-Presentasi/
        ├── README.md
        └── Presentasi_UAS_Cross_Dataset_IDS.pptx
```

## Fokus penelitian
Membandingkan kinerja tiga algoritma tree-based dalam klasifikasi multikelas serangan jaringan, dengan:
1. evaluasi *in-domain* pada masing-masing dataset;
2. evaluasi lintas dataset (*cross-dataset*) hanya pada subset fitur dan label yang dapat dipetakan secara defensible;
3. metrik utama Macro-F1 dan per-class recall, disertai weighted-F1, precision, accuracy, confusion matrix, serta waktu pelatihan/inferensi.

## Dataset yang direncanakan
- CICIDS2017
- CSE-CIC-IDS2018
- UNSW-NB15

Dataset tidak disertakan di repositori karena ukuran, lisensi, dan ketentuan distribusinya. Unduh dari sumber resmi/penyedia dataset, lalu catat versi, URL, tanggal unduh, nama file, dan checksum.

## Menjalankan notebook di Google Colab
1. Buka `UAS/05-Kode/colab_experiment_template.ipynb` di Google Colab.
2. Unggah dataset atau hubungkan Google Drive.
3. Isi konfigurasi path pada bagian **Konfigurasi Dataset**.
4. Jalankan sel secara berurutan.
5. Simpan tabel metrik, confusion matrix, distribusi kelas, dan log waktu ke folder `UAS/06-Hasil-Eksperimen/`.
6. Masukkan hasil yang benar-benar diperoleh ke slide 10–14 pada PPT.

## Prinsip validitas eksperimen
- Jangan menggabungkan dataset mentah secara langsung hanya karena nama kolom terlihat mirip.
- Harmonisasi label dan fitur harus didokumentasikan.
- Fit preprocessing hanya pada data latih; hindari data leakage.
- Resampling/SMOTE, jika digunakan, hanya dilakukan pada data latih.
- Pada cross-dataset test, dataset target tidak boleh dipakai untuk fitting atau tuning.
- Laporkan kelas yang tidak dapat dipetakan atau tidak muncul; jangan diam-diam menghapusnya.
- Pisahkan hasil in-domain dan cross-dataset.

## Status luaran UAS
| Luaran | Status |
|---|---|
| Struktur repositori | Disiapkan |
| Proposal dan metodologi | Draft siap disunting |
| Kerangka notebook Colab | Disiapkan |
| PPT presentasi | Disiapkan dengan placeholder hasil |
| Angka hasil eksperimen | Menunggu eksekusi Colab |
| Kesimpulan empiris | Menunggu hasil eksperimen |

## Identitas yang perlu dilengkapi
Nama, NIM, program studi, universitas, dosen pengampu, dan tanggal presentasi dapat diisi pada sampul proposal dan slide pertama.

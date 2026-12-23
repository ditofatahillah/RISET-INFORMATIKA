# 05 — Kode Eksperimen (Notebook)

Folder ini berisi tiga notebook Jupyter / Google Colab yang menyusun seluruh alur eksperimen dari eksplorasi data hingga pemodelan dan evaluasi.

## Daftar Isi Folder

| Urutan | File | Google Colab | Jumlah Sel | Deskripsi |
|---:|---|---|---:|---|
| 1 | [01_EDA_Internet_Firewall_Data_Revisi.ipynb](./01_EDA_Internet_Firewall_Data_Revisi.ipynb) | [Buka di Colab](https://colab.research.google.com/drive/1A1kdC7fsUFZypoUyIRBSdqqy1ejY6dB4?usp=sharing) | 27 sel (14 markdown, 13 kode) | **Exploratory Data Analysis (EDA):** memuat dataset, memeriksa struktur & tipe data, *missing values*, jumlah duplikat total dan per kelas, distribusi kelas `Action` sebelum & sesudah deduplikasi, statistik fitur numerik, korelasi, *skewness*, serta mengekspor `ringkasan_eda_kolom.csv`. |
| 2 | [02_Preprocessing_Internet_Firewall_Data.ipynb](./02_Preprocessing_Internet_Firewall_Data.ipynb) | [Buka di Colab](https://colab.research.google.com/drive/1v8PXlQXQ3DhdI_Ed8wHedbYjCPZjkT7V?usp=sharing) | 23 sel (12 markdown, 11 kode) | **Data Preprocessing:** validasi kolom target, pembentukan Skenario A (data asli, 65.532 baris) dan Skenario B (data unik, 57.170 baris), pemisahan 11 fitur dan target `Action`, `LabelEncoder`, *stratified train-test split* (80:20, `random_state=42`), validasi konsistensi fitur, serta ekspor arsip `hasil_preprocessing_firewall.zip`. |
| 3 | [03_Modeling_DecisionTree_RandomForest.ipynb](./03_Modeling_DecisionTree_RandomForest.ipynb) | [Buka di Colab](https://colab.research.google.com/drive/1VblbmT8yjCuoJGp_X4fEAo3hvltOV4y4?usp=sharing) | 21 sel (11 markdown, 10 kode) | **Pemodelan dan Evaluasi:** memuat hasil preprocessing, melatih `DecisionTreeClassifier` dan `RandomForestClassifier` pada Skenario A dan B (4 eksperimen), menampilkan tabel perbandingan metrik, *classification report*, *confusion matrix*, ringkasan per kelas, serta mengekspor `hasil_evaluasi_model_firewall.zip`. |
| — | [README.md](./README.md) | — | — | Dokumentasi urutan eksekusi dan isi folder `05-Kode`. |

## Alur Eksekusi di Google Colab

```text
02-Dataset/dataset.csv
        │
        ├──▶ 01_EDA_Internet_Firewall_Data_Revisi.ipynb
        │         └──▶ ringkasan_eda_kolom.csv
        │
        └──▶ 02_Preprocessing_Internet_Firewall_Data.ipynb
                  └──▶ hasil_preprocessing_firewall.zip
                            │
                            └──▶ 03_Modeling_DecisionTree_RandomForest.ipynb
                                      └──▶ hasil_evaluasi_model_firewall.zip
```

## Pustaka Utama yang Digunakan

- `pandas` dan `numpy` — manipulasi data tabular dan komputasi numerik.
- `scikit-learn` — `LabelEncoder`, `train_test_split`, `DecisionTreeClassifier`, `RandomForestClassifier`, dan metrik evaluasi klasifikasi.
- `matplotlib` dan `seaborn` — visualisasi distribusi kelas, korelasi fitur, dan *confusion matrix*.

---

[← Kembali ke README utama UAS](../README.md)

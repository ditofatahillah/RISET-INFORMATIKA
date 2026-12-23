# 06 — Hasil Eksperimen

Folder ini menyimpan seluruh file luaran (*output*) yang dihasilkan dari eksekusi tiga notebook pada folder [05-Kode](../05-Kode/), mencakup ringkasan EDA, dataset hasil *preprocessing*, dan tabel metrik evaluasi model.

## Daftar Isi Folder

| File | Format | Ukuran | Dihasilkan Oleh | Deskripsi |
|---|---|---:|---|---|
| [ringkasan_eda_kolom.csv](./ringkasan_eda_kolom.csv) | CSV (`.csv`) | 359 B | `01_EDA_Internet_Firewall_Data_Revisi.ipynb` | Ringkasan 12 kolom dataset berisi tipe data, jumlah *missing values* (semuanya 0), dan jumlah nilai unik tiap kolom. |
| [hasil_preprocessing_firewall.zip](./hasil_preprocessing_firewall.zip) | ZIP (`.zip`) | 1,4 MB | `02_Preprocessing_Internet_Firewall_Data.ipynb` | Arsip berisi 5 file CSV hasil pembagian data *stratified* 80:20 dan pemetaan label. |
| [hasil_evaluasi_model_firewall.zip](./hasil_evaluasi_model_firewall.zip) | ZIP (`.zip`) | 1,3 KB | `03_Modeling_DecisionTree_RandomForest.ipynb` | Arsip berisi 2 file CSV hasil evaluasi agregat dan per kelas untuk 4 eksperimen. |
| [README.md](./README.md) | Markdown (`.md`) | — | — | Dokumentasi rincian isi file dan ringkasan angka hasil eksperimen aktual. |

## Rincian Isi Arsip ZIP

### 1. `hasil_preprocessing_firewall.zip`
- `skenario_A_train.csv` — Data latih Skenario A (52.425 baris).
- `skenario_A_test.csv` — Data uji Skenario A (13.107 baris).
- `skenario_B_train.csv` — Data latih Skenario B setelah deduplikasi (45.736 baris).
- `skenario_B_test.csv` — Data uji Skenario B setelah deduplikasi (11.434 baris).
- `label_mapping.csv` — Pemetaan label `Action`: `allow=0`, `deny=1`, `drop=2`, `reset-both=3`.

### 2. `hasil_evaluasi_model_firewall.zip`
- `hasil_perbandingan_model.csv` — Tabel metrik agregat dan waktu komputasi untuk 4 eksperimen.
- `hasil_metrik_per_kelas.csv` — Tabel *precision*, *recall*, *F1-score*, dan *support* untuk masing-masing dari 4 kelas pada tiap eksperimen.

## Ringkasan Hasil Evaluasi Aktual

### Perbandingan Metrik Agregat

| Skenario | Algoritma | Accuracy | Precision Macro | Recall Macro | F1 Macro | F1 Weighted | Balanced Accuracy | Training (dtk) | Prediksi (dtk) |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| A — Data asli | Decision Tree | 99,79% | 87,30% | 86,21% | 86,73% | 99,78% | 0,8621 | 0,1734 | 0,0048 |
| A — Data asli | Random Forest | 99,78% | 99,75% | 81,65% | 85,50% | 99,76% | 0,8165 | 3,4479 | 0,0785 |
| **B — Data unik** | **Decision Tree** | **99,85%** | **99,78%** | **88,47%** | **92,45%** | **99,84%** | **0,8847** | **0,0930** | **0,0035** |
| B — Data unik | Random Forest | 99,80% | 99,68% | 79,36% | 82,44% | 99,77% | 0,7936 | 2,4871 | 0,0672 |

### Sorotan Performa Kelas Minoritas (`reset-both`, Support = 11 Sampel Uji)

| Skenario | Algoritma | Precision | Recall | F1-score | Prediksi Benar |
|---|---|---:|---:|---:|---:|
| A — Data asli | Decision Tree | 50,00% | 45,45% | 47,62% | 5 / 11 |
| A — Data asli | Random Forest | 100,00% | 27,27% | 42,86% | 3 / 11 |
| **B — Data unik** | **Decision Tree** | **100,00%** | **54,55%** | **70,59%** | **6 / 11** |
| B — Data unik | Random Forest | 100,00% | 18,18% | 30,77% | 2 / 11 |

> **Catatan Interpretasi:** Pada Skenario B (tanpa *data leakage* baris duplikat lintas subset), **Decision Tree** memperoleh hasil tertinggi pada seluruh metrik utama sekaligus waktu komputasi jauh lebih cepat. Meski demikian, jumlah sampel uji `reset-both` hanya 11 baris sehingga performa kelas minoritas tetap memiliki ketidakpastian tinggi.

---

[← Kembali ke README utama UAS](../README.md)

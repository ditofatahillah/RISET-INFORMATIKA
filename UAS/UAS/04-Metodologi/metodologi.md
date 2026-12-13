# Metodologi Penelitian

## Desain
Penelitian kuantitatif eksperimental dengan komparasi tiga algoritma. Eksperimen dibagi menjadi:
- **In-domain:** train/test pada dataset yang sama menggunakan split terstratifikasi.
- **Cross-dataset:** train pada satu dataset dan test pada dataset lain, hanya setelah harmonisasi fitur dan label yang dapat dipertanggungjawabkan.

## Pipeline
1. Akuisisi dataset dan pencatatan provenance.
2. Audit data: schema, label, missing, duplikasi, infinity, distribusi kelas.
3. Harmonisasi label dan fitur.
4. Split data tanpa leakage.
5. Pelatihan Random Forest, XGBoost, LightGBM.
6. Evaluasi in-domain dan cross-dataset.
7. Analisis error, stabilitas, dan biaya komputasi.

## Variabel
- Variabel bebas: algoritma (RF, XGBoost, LightGBM), dataset sumber, skenario evaluasi.
- Variabel terikat: Accuracy, Macro-Precision, Macro-Recall, Macro-F1, weighted-F1, per-class recall, confusion matrix, waktu training, waktu inferensi.
- Variabel kontrol: fitur yang dipakai, skema label, split/seed, preprocessing, perangkat komputasi, strategi tuning, dan kebijakan imbalance.

## Metrik utama
Macro-F1 dipilih sebagai metrik utama karena memberi bobot sama pada setiap kelas. Per-class recall penting untuk melihat serangan yang luput. Accuracy dan weighted-F1 tetap dilaporkan sebagai metrik pelengkap.

## Validitas
- Preprocessing di-fit hanya pada train.
- Feature selection dan hyperparameter tuning dilakukan hanya pada train/validation.
- Test set tidak digunakan untuk pemilihan model.
- Cross-dataset target hanya untuk pengujian akhir, bukan tuning.
- Laporkan mapping label, fitur irisan, kelas yang dihapus/tidak tersedia, dan ukuran data final.

## Matriks eksperimen minimum
| ID | Train | Test | Tujuan |
|---|---|---|---|
| E1 | CICIDS2017 | CICIDS2017 holdout | Baseline in-domain |
| E2 | CSE-CIC-IDS2018 | CSE-CIC-IDS2018 holdout | Baseline in-domain |
| E3 | UNSW-NB15 | UNSW-NB15 holdout | Baseline in-domain |
| E4 | CICIDS2017 | CSE-CIC-IDS2018 | Cross-dataset, jika fitur/label sepadan |
| E5 | CSE-CIC-IDS2018 | CICIDS2017 | Cross-dataset, jika fitur/label sepadan |
| E6 | CICIDS2017 atau CSE-CIC-IDS2018 | UNSW-NB15 | Hanya jika subset fitur dan label valid; jika tidak, laporkan sebagai tidak comparable |

## Reproducibility
Gunakan random seed tetap, catat versi pustaka, perangkat, waktu eksekusi, parameter model, jumlah data setiap tahap, serta simpan confusion matrix dan classification report.

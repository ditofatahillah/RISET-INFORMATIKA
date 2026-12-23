# METODOLOGI PENELITIAN

## Analisis Perbandingan Algoritma Decision Tree dan Random Forest dalam Klasifikasi Aktivitas Trafik Firewall Menggunakan Dataset Internet Firewall Data

Disusun oleh:  
**Muhammad Panandito Fatahillah**  
NPM: 23081010200  
Program Studi Informatika  
Kelas Riset Informatika C081

---

## 1. Jenis dan Pendekatan Penelitian

Penelitian ini merupakan penelitian kuantitatif eksperimental dengan pendekatan komparatif. Penelitian dilakukan melalui pengolahan dataset, pembentukan dua skenario data, pelatihan model Decision Tree dan Random Forest, serta evaluasi kinerja menggunakan metrik klasifikasi multikelas. Eksperimen dilakukan secara *offline* menggunakan Python pada Google Colab.

Unit analisis penelitian adalah satu baris catatan aktivitas firewall. Variabel target adalah `Action` yang terdiri atas `allow`, `deny`, `drop`, dan `reset-both`. Penelitian mempelajari kemampuan model memprediksi label tindakan yang tercatat pada dataset berdasarkan atribut numerik koneksi.

---

## 2. Dataset dan Sumber Data

Dataset yang digunakan adalah Internet Firewall Data yang tersedia pada UCI Machine Learning Repository. Dokumentasi UCI menyebutkan dataset terdiri atas 65.532 instans dan 12 atribut, dengan empat kelas pada atribut `Action` serta tidak memiliki *missing values*. File yang digunakan pada eksperimen ini adalah `log2.csv`.

| Kelompok | Atribut | Peran |
|---|---|---|
| Fitur port | `Source Port`; `Destination Port`; `NAT Source Port`; `NAT Destination Port` | Variabel input (X) |
| Fitur volume | `Bytes`; `Bytes Sent`; `Bytes Received` | Variabel input (X) |
| Fitur paket dan durasi | `Packets`; `Elapsed Time (sec)`; `pkts_sent`; `pkts_received` | Variabel input (X) |
| Target | `Action` | Variabel target (y): `allow`, `deny`, `drop`, `reset-both` |

Jumlah fitur masukan adalah 11 atribut numerik, sedangkan `Action` merupakan satu-satunya target klasifikasi. Kolom `Action` tidak dimasukkan ke dalam fitur masukan untuk mencegah kebocoran target secara langsung.

---

## 3. Tahapan Penelitian

1. **Pengumpulan data.** Mengunduh dan memuat file `log2.csv` dari UCI Machine Learning Repository.
2. **Exploratory Data Analysis (EDA).** Memeriksa dimensi data, tipe atribut, *missing values*, distribusi kelas, duplikasi, korelasi fitur numerik, dan *skewness*.
3. **Pembentukan skenario.** Membuat dataset A yang mempertahankan seluruh baris dan dataset B yang menghapus baris identik menggunakan `drop_duplicates()`.
4. **Preprocessing.** Memisahkan fitur dan target, melakukan *encoding* label target, serta membagi data menjadi *training* dan *testing* dengan *stratified split*.
5. **Pemodelan.** Melatih Decision Tree dan Random Forest secara terpisah pada setiap skenario.
6. **Evaluasi.** Mengukur kinerja model melalui metrik klasifikasi, *confusion matrix*, *classification report*, serta waktu *training* dan prediksi.
7. **Analisis komparatif.** Membandingkan hasil algoritma pada skenario A dan B serta menginterpretasikan pengaruh duplikasi dan ketidakseimbangan kelas.

---

## 4. Exploratory Data Analysis

EDA dilakukan sebelum pemodelan untuk memahami karakteristik dataset dan menentukan penanganan data. Hasil aktual pada eksperimen menunjukkan 65.532 baris dan 12 kolom, tanpa *missing values*. Ditemukan 8.362 baris duplikat identik atau sekitar 12,76% dari data awal.

| Action | Jumlah awal | Duplikasi terhitung | Persentase duplikasi terhadap kelas |
|---|---:|---:|---:|
| `allow` | 37.640 | 201 | 0,53% |
| `deny` | 14.987 | 6.945 | 46,34% |
| `drop` | 12.851 | 1.216 | 9,46% |
| `reset-both` | 54 | 0 | 0,00% |
| **Total** | **65.532** | **8.362** | **12,76%** |

Distribusi kelas awal tidak seimbang: `allow` 57,438%, `deny` 22,870%, `drop` 19,610%, dan `reset-both` 0,082%. Setelah deduplikasi, jumlah data menjadi 57.170 dengan distribusi `allow` 37.439, `drop` 11.635, `deny` 8.042, dan `reset-both` 54. Penghapusan duplikasi mengubah distribusi kelas secara nyata, terutama pada `deny`.

Analisis *skewness* menunjukkan distribusi beberapa fitur volume dan paket sangat menceng ke kanan. Karena Decision Tree dan Random Forest merupakan algoritma berbasis pohon, standardisasi skala fitur tidak diterapkan pada eksperimen utama. Seluruh fitur numerik dipertahankan dalam skala aslinya.

---

## 5. Skenario Eksperimen

| Skenario | Perlakuan data | Jumlah data | Training (80%) | Testing (20%) |
|---|---|---:|---:|---:|
| A — Data asli | Seluruh baris dipertahankan | 65.532 | 52.425 | 13.107 |
| B — Data unik | Baris identik dihapus | 57.170 | 45.736 | 11.434 |

Pembagian dilakukan menggunakan `train_test_split` dengan `test_size=0.20`, `random_state=42`, dan `stratify` terhadap label target. Stratifikasi digunakan untuk menjaga proporsi kelas pada subset *training* dan *testing* sedekat mungkin dengan distribusi skenario masing-masing.

Label `Action` diubah menjadi kode numerik menggunakan `LabelEncoder`. Pemetaan label yang dihasilkan adalah `allow=0`, `deny=1`, `drop=2`, dan `reset-both=3`. Pemetaan yang sama digunakan pada kedua skenario.

---

## 6. Algoritma dan Konfigurasi Model

### 6.1 Decision Tree

Decision Tree membangun model klasifikasi berbentuk struktur pohon melalui pemilihan atribut dan aturan pemisahan pada setiap simpul. Implementasi menggunakan `DecisionTreeClassifier` dari `scikit-learn` dengan `criterion='gini'`, `class_weight='balanced'`, dan `random_state=42`.

### 6.2 Random Forest

Random Forest merupakan metode *ensemble* yang menggabungkan prediksi sejumlah pohon keputusan. Implementasi menggunakan `RandomForestClassifier` dengan `n_estimators=100`, `criterion='gini'`, `class_weight='balanced'`, `random_state=42`, dan `n_jobs=-1`.

Parameter `class_weight='balanced'` digunakan untuk memberi bobot kelas secara berbanding terbalik dengan frekuensi kelas pada data *training*. Pembobotan ini tidak menambah jumlah sampel dan tidak mengubah data *testing*.

---

## 7. Rancangan Empat Eksperimen

| Kode | Skenario data | Algoritma |
|---|---|---|
| E1 | A — Data asli | Decision Tree |
| E2 | A — Data asli | Random Forest |
| E3 | B — Data unik | Decision Tree |
| E4 | B — Data unik | Random Forest |

Setiap algoritma dilatih pada subset *training* dan dievaluasi pada subset *testing* dari skenario yang bersesuaian. Hasil dari keempat eksperimen dibandingkan untuk melihat perbedaan performa model dan perubahan hasil akibat deduplikasi.

---

## 8. Metrik Evaluasi

| Metrik | Tujuan penggunaan |
|---|---|
| Accuracy | Mengukur proporsi seluruh prediksi yang benar. |
| Precision Macro | Menghitung precision setiap kelas lalu merata-ratakannya tanpa pembobotan jumlah sampel. |
| Recall Macro | Mengukur kemampuan menemukan anggota setiap kelas dengan bobot sama antar kelas. |
| F1-score Macro | Rata-rata harmonik precision dan recall per kelas; menjadi metrik penting pada data tidak seimbang. |
| F1-score Weighted | Rata-rata F1 dengan bobot sesuai jumlah sampel tiap kelas. |
| Balanced Accuracy | Rata-rata recall per kelas untuk mengurangi dominasi kelas mayoritas. |
| Confusion Matrix | Memperlihatkan jumlah prediksi benar dan salah untuk setiap pasangan kelas aktual-prediksi. |
| Waktu komputasi | Mencatat durasi pelatihan dan prediksi pada lingkungan eksekusi yang digunakan. |

Selain metrik agregat, *classification report* per kelas digunakan untuk mengamati performa kelas `allow`, `deny`, `drop`, dan `reset-both` secara terpisah. Interpretasi kelas `reset-both` harus berhati-hati karena jumlah sampel kelas ini sangat sedikit.

---

## 9. Ringkasan Hasil Eksperimen Aktual

| Skenario | Algoritma | Accuracy | Macro F1 | Balanced Accuracy |
|---|---|---:|---:|---:|
| A — Data asli | Decision Tree | 99,79% | 86,73% | 0,8621 |
| A — Data asli | Random Forest | 99,78% | 85,50% | 0,8165 |
| B — Data unik | Decision Tree | 99,85% | 92,45% | 0,8847 |
| B — Data unik | Random Forest | 99,80% | 82,44% | 0,7936 |

Pada hasil eksperimen yang telah dijalankan, Decision Tree pada skenario B menghasilkan Accuracy 99,85% dan Macro F1 92,45%, tertinggi di antara empat eksperimen. Hasil ini merupakan temuan pada dataset dan konfigurasi penelitian ini, bukan bukti bahwa Decision Tree selalu lebih unggul pada semua dataset.

Pada skenario B, kelas `reset-both` hanya memiliki 11 sampel *testing*. Decision Tree mengklasifikasikan 6 sampel dengan benar (*recall* 54,55%), sedangkan Random Forest mengklasifikasikan 2 sampel dengan benar (*recall* 18,18%). Karena ukuran sampel sangat kecil, nilai tersebut memiliki ketidakpastian tinggi.

---

## 10. Validitas, Risiko, dan Keterbatasan Metodologi

Pemeriksaan terhadap file hasil preprocessing menunjukkan terdapat 1.898 baris identik yang muncul pada subset *training* dan *testing* di skenario A. Kondisi ini berpotensi menyebabkan *data leakage* lintas subset dan membuat evaluasi skenario A terlalu optimistis. Skenario B tidak menunjukkan baris identik lintas subset setelah deduplikasi, sehingga lebih tepat dijadikan dasar utama interpretasi performa pada data unik.

Namun, skenario B tetap merupakan *hold-out* acak dari dataset yang sama dan belum menguji generalisasi lintas waktu, lintas perangkat, atau lintas organisasi. Selain itu, perbandingan A dan B mengubah jumlah data sekaligus distribusi kelas; karena itu perubahan skor tidak boleh diatribusikan hanya kepada pengurangan jumlah baris.

Keterbatasan lain adalah jumlah kelas `reset-both` yang sangat kecil, penggunaan satu `random_state`, serta tidak adanya validasi eksternal. Penelitian lanjutan dapat mempertimbangkan *repeated stratified hold-out* atau *cross-validation* yang sesuai, pengujian pada dataset firewall lain, dan analisis sensitivitas terhadap penanganan kelas minoritas.

---

## 11. Perangkat dan Lingkungan Penelitian

- **Platform eksperimen:** Google Colab.
- **Bahasa pemrograman:** Python.
- **Pengolahan data:** `pandas` dan `NumPy`.
- **Pemodelan dan evaluasi:** `scikit-learn`.
- **Visualisasi:** `Matplotlib` dan `Seaborn`.

Versi pustaka dan spesifikasi runtime sebaiknya dicatat dari lingkungan Google Colab yang digunakan saat eksperimen agar laporan dapat direplikasi secara lebih tepat.

---

## 12. Referensi

- UCI Machine Learning Repository. (2019). *Internet Firewall Data* [Dataset]. https://doi.org/10.24432/C5131M
- Naryanto, R. F., & Delimayanti, M. K. (2022). Machine Learning Technique for Classification of Internet Firewall Data Using RapidMiner. *2022 6th International Conference on Electrical, Telecommunication and Computer Engineering (ELTICOM)*. https://doi.org/10.1109/ELTICOM57747.2022.10037798
- Rahman, M. H., Islam, T., Rana, M. M., Tasnim, R., Mona, T. R., & Sakib, M. M. (2023). Machine Learning Approach on Multiclass Classification of Internet Firewall Log Files. *2023 International Conference on Computational Intelligence and Sustainable Engineering Solutions (CISES)*. https://doi.org/10.1109/CISES58720.2023.10183601
- Teppap, P., Ponglangka, W., & Luekhong, P. (2024). Decision Tree for Boosting Firewall Accuracy: Optimizing Action Classification for Enhanced Cybersecurity. *2024 9th International Conference on Business and Industrial Research (ICBIR)*. https://doi.org/10.1109/ICBIR61386.2024.10875934
- Misriati, T., & Aryanti, R. (2026). Explainable Machine Learning for Multi-Class Classification of Internet Firewall Traffic. *Bulletin of Informatics and Data Science*, 5(1). https://ejurnal.pdsi.or.id/index.php/bids/article/view/163

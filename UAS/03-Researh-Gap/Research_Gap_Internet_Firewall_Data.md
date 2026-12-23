# RESEARCH GAP

## Analisis Perbandingan Algoritma Decision Tree dan Random Forest dalam Klasifikasi Aktivitas Trafik Firewall Menggunakan Dataset Internet Firewall Data

Disusun oleh:  
**Muhammad Panandito Fatahillah**  
NPM: 23081010200  
Program Studi Informatika  
Kelas Riset Informatika C081

---

## 1. Konteks Penelitian

Firewall menghasilkan catatan aktivitas yang merekam karakteristik koneksi dan keputusan kebijakan, seperti `allow`, `deny`, `drop`, dan `reset-both`. Catatan tersebut dapat dianalisis menggunakan pembelajaran mesin untuk mempelajari pola yang berkaitan dengan keputusan firewall. Dataset Internet Firewall Data dari UCI Machine Learning Repository memuat 65.532 instans, 12 atribut yang terdiri atas 11 fitur dan satu atribut kelas `Action`, serta tidak memiliki *missing values* menurut dokumentasi dataset (UCI Machine Learning Repository, 2019).

Penelitian ini berfokus pada perbandingan Decision Tree dan Random Forest dalam klasifikasi empat kelas `Action`. Fokus tersebut merupakan klasifikasi keputusan firewall yang tercatat pada dataset, bukan klaim bahwa model secara langsung mendeteksi jenis serangan siber atau menggantikan mekanisme firewall yang berjalan secara *real-time*.

---

## 2. Ringkasan Penelitian Terdahulu

| Penelitian | Dataset dan pendekatan | Temuan yang relevan | Keterbatasan terhadap fokus penelitian ini |
|---|---|---|---|
| Naryanto & Delimayanti (2022) | Internet Firewall Data; Decision Tree dan K-NN menggunakan RapidMiner. | Decision Tree dilaporkan menghasilkan akurasi tertinggi dalam studi tersebut. | Fokus perbandingan tidak secara khusus menguji dampak duplikasi identik terhadap Decision Tree dan Random Forest. |
| Rahman et al. (2023) | Klasifikasi multikelas log firewall; membandingkan beberapa algoritma termasuk Random Forest. | Random Forest dilaporkan memperoleh akurasi sekitar 99%; evaluasi juga membahas F1 dan recall. | Penelitian ini tidak berfokus pada eksperimen berpasangan data asli versus data deduplikasi sebagai analisis utama. |
| Teppap, Ponglangka, & Luekhong (2024) | Internet Firewall Data; beberapa model termasuk Decision Tree dan Random Forest; 10-fold cross-validation. | Decision Tree dan Random Forest sama-sama mencapai akurasi tinggi, sekitar 99,85% dan 99,86%. | Studi ini menekankan performa klasifikasi dan pengelompokan action; pertanyaan dampak distribusi duplikasi pada dua skenario data belum menjadi fokus utama. |
| Misriati & Aryanti (2026) | Internet Firewall Data; tujuh algoritma, stratified hold-out, metrik klasifikasi dan pendekatan explainable ML. | Melaporkan perbandingan banyak model dan penggunaan feature importance serta SHAP. | Studi ini memperluas perbandingan model dan interpretabilitas; penelitian sekarang mempersempit fokus pada sensitivitas hasil DT dan RF terhadap deduplikasi baris identik. |

---

## 3. Identifikasi Research Gap

Berdasarkan literatur yang ditinjau, klasifikasi aktivitas firewall menggunakan dataset Internet Firewall Data telah diteliti dengan berbagai algoritma, termasuk Decision Tree dan Random Forest. Oleh karena itu, penelitian ini tidak mengklaim sebagai penelitian pertama yang menerapkan kedua algoritma tersebut pada dataset yang sama. Celah yang lebih spesifik dan realistis terletak pada evaluasi dampak penghapusan baris duplikat identik terhadap kinerja kedua algoritma, dengan memperhatikan perubahan distribusi kelas dan penggunaan metrik yang tidak hanya bergantung pada *accuracy*.

| Aspek | Kondisi pada penelitian terdahulu | Fokus/celah yang diangkat penelitian ini |
|---|---|---|
| Perbandingan algoritma | Decision Tree dan Random Forest telah dibandingkan dalam penelitian sebelumnya. | Mereplikasi perbandingan dua algoritma pada pipeline yang sama dan konfigurasi eksperimen yang dinyatakan secara eksplisit. |
| Duplikasi data | Deduplikasi bukan fokus utama pada beberapa studi yang ditinjau. | Menguji dua kondisi: seluruh data asli dan data setelah penghapusan baris identik. |
| Ketidakseimbangan kelas | Accuracy tinggi sering menjadi hasil yang menonjol; sebagian studi memakai teknik penyeimbangan data. | Menampilkan Macro Precision, Macro Recall, Macro F1, Balanced Accuracy, serta metrik per kelas untuk memperlihatkan performa kelas minoritas. |
| Dampak komposisi kelas | Perubahan distribusi akibat pembersihan data tidak selalu dibahas sebagai variabel eksperimen tersendiri. | Menganalisis perubahan jumlah dan proporsi kelas setelah deduplikasi serta kaitannya dengan hasil model. |
| Risiko evaluasi | Strategi split dan potensi kemunculan catatan identik lintas subset perlu diperhatikan. | Mendokumentasikan potensi kebocoran data pada skenario data asli dan menempatkan skenario data unik sebagai dasar interpretasi yang lebih hati-hati. |

---

## 4. Pernyataan Research Gap

Walaupun penelitian terdahulu telah menunjukkan bahwa Decision Tree dan Random Forest dapat mencapai akurasi tinggi pada klasifikasi aktivitas firewall, masih diperlukan analisis yang secara khusus menguji apakah keberadaan baris duplikat identik memengaruhi kinerja kedua algoritma secara berbeda. Hal ini penting karena duplikasi pada dataset yang digunakan tidak tersebar merata pada setiap kelas, terutama pada kelas `deny`. Penghapusan duplikasi dengan demikian tidak hanya mengurangi jumlah observasi, tetapi juga mengubah komposisi kelas yang dipelajari model.

Penelitian ini mengisi celah tersebut melalui eksperimen komparatif dua skenario, yaitu dataset asli dan dataset setelah deduplikasi, dengan Decision Tree dan Random Forest sebagai algoritma pembanding. Evaluasi dilakukan menggunakan *accuracy*, *precision*, *recall*, *F1-score*, *balanced accuracy*, *confusion matrix*, serta waktu komputasi. Penggunaan Macro F1 dan metrik per kelas ditujukan agar hasil tidak hanya merefleksikan dominasi kelas mayoritas.

---

## 5. Kontribusi dan Kebaruan yang Diharapkan

- Menyajikan perbandingan Decision Tree dan Random Forest pada dua kondisi data yang dibentuk dari dataset Internet Firewall Data yang sama.
- Mengukur perubahan performa model ketika baris duplikat identik dihapus, sekaligus menunjukkan perubahan distribusi kelas yang menyertainya.
- Menggunakan metrik evaluasi multikelas yang mencakup Macro F1, Balanced Accuracy, dan hasil per kelas untuk mengurangi ketergantungan pada *accuracy*.
- Menyediakan dokumentasi eksperimen yang dapat direplikasi melalui pembagian data, parameter model, dan hasil evaluasi yang dilaporkan.

Kontribusi tersebut merupakan kebaruan pada ruang lingkup eksperimen dan analisis, bukan pengembangan algoritma baru. Hasil penelitian dibatasi pada dataset dan konfigurasi yang digunakan.

---

## 6. Referensi

- UCI Machine Learning Repository. (2019). *Internet Firewall Data* [Dataset]. https://doi.org/10.24432/C5131M
- Naryanto, R. F., & Delimayanti, M. K. (2022). Machine Learning Technique for Classification of Internet Firewall Data Using RapidMiner. *2022 6th International Conference on Electrical, Telecommunication and Computer Engineering (ELTICOM)*. https://doi.org/10.1109/ELTICOM57747.2022.10037798
- Rahman, M. H., Islam, T., Rana, M. M., Tasnim, R., Mona, T. R., & Sakib, M. M. (2023). Machine Learning Approach on Multiclass Classification of Internet Firewall Log Files. *2023 International Conference on Computational Intelligence and Sustainable Engineering Solutions (CISES)*. https://doi.org/10.1109/CISES58720.2023.10183601
- Teppap, P., Ponglangka, W., & Luekhong, P. (2024). Decision Tree for Boosting Firewall Accuracy: Optimizing Action Classification for Enhanced Cybersecurity. *2024 9th International Conference on Business and Industrial Research (ICBIR)*. https://doi.org/10.1109/ICBIR61386.2024.10875934
- Misriati, T., & Aryanti, R. (2026). Explainable Machine Learning for Multi-Class Classification of Internet Firewall Traffic. *Bulletin of Informatics and Data Science*, 5(1). https://ejurnal.pdsi.or.id/index.php/bids/article/view/163

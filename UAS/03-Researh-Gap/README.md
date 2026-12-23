# 03 — Research Gap

Folder ini berisi dokumen analisis *research gap* (celah penelitian) yang memetakan penelitian terdahulu terkait klasifikasi dataset **Internet Firewall Data** dan merumuskan posisi kontribusi penelitian ini.

## Daftar Isi Folder

| File | Format | Deskripsi |
|---|---|---|
| [Research_Gap_Internet_Firewall_Data.docx](./Research_Gap_Internet_Firewall_Data.docx) | Word (`.docx`) | Dokumen resmi analisis *research gap* (5 halaman) berisi konteks penelitian, ringkasan penelitian terdahulu, tabel identifikasi celah, pernyataan *research gap*, kontribusi yang diharapkan, dan referensi. |
| [Research_Gap_Internet_Firewall_Data.md](./Research_Gap_Internet_Firewall_Data.md) | Markdown (`.md`) | Versi teks lengkap Markdown dari file `.docx` untuk memudahkan pembacaan langsung di repositori. |
| [README.md](./README.md) | Markdown (`.md`) | Dokumentasi ringkas isi folder `03-Researh-Gap`. |

## Ringkasan Celah Penelitian

1. **Penelitian Terdahulu yang Dikaji:**
   - Naryanto & Delimayanti (2022) — Decision Tree vs K-NN di RapidMiner.
   - Rahman et al. (2023) — Klasifikasi multikelas log firewall (termasuk Random Forest).
   - Teppap, Ponglangka, & Luekhong (2024) — Decision Tree & Random Forest dengan 10-fold CV.
   - Misriati & Aryanti (2026) — Perbandingan tujuh algoritma dan *explainable ML* (SHAP).
2. **Celah Utama yang Diangkat:**
   - Belum adanya fokus khusus pada **pengujian komparatif berpasangan antara data asli dan data setelah deduplikasi baris identik** pada Decision Tree vs Random Forest.
   - Duplikasi pada dataset tidak merata antar kelas (46,34% pada kelas `deny`), sehingga deduplikasi mengubah komposisi kelas sekaligus mencegah potensi *data leakage* lintas subset *training* dan *testing*.
   - Penekanan evaluasi pada **Macro F1**, **Balanced Accuracy**, dan **metrik per kelas** (khususnya kelas minoritas `reset-both`), bukan sekadar *accuracy* agregat.

---

[← Kembali ke README utama UAS](../README.md)

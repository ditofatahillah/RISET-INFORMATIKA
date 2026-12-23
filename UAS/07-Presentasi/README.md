# 07 — Presentasi UAS

Folder ini berisi materi presentasi (salindia dan rekaman video) hasil penelitian UAS Riset Informatika.

## Daftar Isi Folder

| File | Format | Ukuran | Deskripsi |
|---|---|---:|---|
| [PPT_23081010200_Muhammad Panandito Fatahillah.pptx](./PPT_23081010200_Muhammad%20Panandito%20Fatahillah.pptx) | PowerPoint (`.pptx`) | 383 KB | Salindia presentasi penelitian (15 slide) berisi latar belakang, dataset, temuan EDA, metodologi, hasil empat eksperimen, analisis kelas minoritas, pembahasan, keterbatasan, kesimpulan, dan referensi. |
| [Video Presentasi_230081010200_Muhammad Panandito Fatahillah-v2.mp4](./Video%20Presentasi_230081010200_Muhammad%20Panandito%20Fatahillah-v2.mp4) | Video MP4 (`.mp4`) | 39 MB | Rekaman video pemaparan presentasi hasil penelitian UAS (versi 2). |
| [README.md](./README.md) | Markdown (`.md`) | — | Dokumentasi isi folder `07-Presentasi` dan garis besar struktur salindia. |

## Garis Besar Isi Presentasi (15 Slide)

1. **Slide 1 — Sampul:** Judul penelitian, nama, NPM (`23081010200`), prodi, dan kelas (`Riset Informatika C081`).
2. **Slide 2 — Pendahuluan:** Latar belakang, permasalahan, fokus penelitian, dan tujuan.
3. **Slide 3 — Rumusan Masalah & Batasan:** Tiga rumusan masalah inti dan batasan ruang lingkup penelitian.
4. **Slide 4 — Dataset & Variabel:** Profil `log2.csv` (65.532 baris, 12 kolom, 0 *missing values*) dan daftar fitur serta target `Action`.
5. **Slide 5 — EDA Distribusi Kelas:** Ketidakseimbangan kelas `allow` (57,44%) hingga `reset-both` (0,082%).
6. **Slide 6 — EDA Kualitas Data:** Duplikasi 8.362 baris (12,76%), korelasi volume & paket, serta *skewness* tinggi.
7. **Slide 7 — Dampak Deduplikasi:** Perubahan dari 65.532 ke 57.170 baris dan dominasi duplikasi pada kelas `deny` (46,34%).
8. **Slide 8 — Metodologi & Rancangan Eksperimen:** Alur 5 tahap dan pembentukan Skenario A vs Skenario B.
9. **Slide 9 — Hasil Preprocessing:** Pembagian *stratified* 80:20 untuk Skenario A (52.425 / 13.107) dan Skenario B (45.736 / 11.434).
10. **Slide 10 — Model yang Dibandingkan:** Konfigurasi Decision Tree dan Random Forest (`criterion='gini'`, `class_weight='balanced'`, `random_state=42`).
11. **Slide 11 — Hasil Empat Eksperimen:** Tabel perbandingan *Accuracy*, *Macro F1*, *Balanced Accuracy*, dan grafik *Macro F1*.
12. **Slide 12 — Analisis Confusion Matrix & Kelas Minoritas:** Kinerja kelas `reset-both` (DT recall 54,55% vs RF recall 18,18%).
13. **Slide 13 — Pembahasan & Keterbatasan:** Interpretasi dampak deduplikasi, risiko *data leakage* Skenario A, dan keterbatasan dataset tunggal.
14. **Slide 14 — Kesimpulan Sementara & Saran:** Ringkasan temuan utama dan arah penelitian lanjutan.
15. **Slide 15 — Daftar Pustaka:** Referensi utama dataset dan literatur pendukung.

---

[← Kembali ke README utama UAS](../README.md)

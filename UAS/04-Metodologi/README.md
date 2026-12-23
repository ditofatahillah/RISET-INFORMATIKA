# 04 — Metodologi Penelitian

Folder ini berisi dokumen metodologi penelitian secara rinci, mulai dari rancangan eksperimen dua skenario hingga pembahasan hasil aktual serta keterbatasan metodologis.

## Daftar Isi Folder

| File | Format | Deskripsi |
|---|---|---|
| [Metodologi_Penelitian_Internet_Firewall_Data.docx](./Metodologi_Penelitian_Internet_Firewall_Data.docx) | Word (`.docx`) | Dokumen resmi metodologi penelitian (7 halaman) mencakup pendekatan penelitian, dataset, tahapan kerja, temuan EDA, skenario A & B, konfigurasi model, metrik evaluasi, ringkasan hasil aktual, serta validitas dan keterbatasan. |
| [Metodologi_Penelitian_Internet_Firewall_Data.md](./Metodologi_Penelitian_Internet_Firewall_Data.md) | Markdown (`.md`) | Versi teks lengkap Markdown dari file `.docx` agar dapat dibaca langsung di repositori. |
| [README.md](./README.md) | Markdown (`.md`) | Dokumentasi ringkas isi folder `04-Metodologi`. |

## Ringkasan Rancangan Metodologi

- **Pendekatan:** Kuantitatif eksperimental komparatif secara *offline* menggunakan Python di Google Colab (`pandas`, `NumPy`, `scikit-learn`, `Matplotlib`, `Seaborn`).
- **Dua Skenario Data:**
  - **Skenario A (Data Asli):** 65.532 baris → 52.425 *training* (80%) & 13.107 *testing* (20%).
  - **Skenario B (Data Unik):** 57.170 baris setelah `drop_duplicates()` → 45.736 *training* (80%) & 11.434 *testing* (20%).
- **Stratified Split & Encoding:** `train_test_split(..., test_size=0.20, random_state=42, stratify=y)` dan `LabelEncoder` (`allow=0`, `deny=1`, `drop=2`, `reset-both=3`).
- **Empat Eksperimen (E1–E4):**
  - `E1`: Skenario A + `DecisionTreeClassifier(criterion='gini', class_weight='balanced', random_state=42)`
  - `E2`: Skenario A + `RandomForestClassifier(n_estimators=100, criterion='gini', class_weight='balanced', random_state=42, n_jobs=-1)`
  - `E3`: Skenario B + `DecisionTreeClassifier`
  - `E4`: Skenario B + `RandomForestClassifier`
- **Validitas:** Teridentifikasi 1.898 baris identik yang muncul sekaligus di *training* dan *testing* pada Skenario A (risiko *data leakage*), sehingga Skenario B menjadi acuan interpretasi utama.

---

[← Kembali ke README utama UAS](../README.md)

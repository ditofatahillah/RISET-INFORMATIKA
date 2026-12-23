# 02 — Dataset Penelitian

Folder ini menyimpan dataset mentah yang digunakan dalam eksperimen klasifikasi aktivitas trafik firewall.

## Daftar Isi Folder

| File | Format | Ukuran | Deskripsi |
|---|---|---:|---|
| [dataset.csv](./dataset.csv) | CSV (`.csv`) | ~2,7 MB | Salinan lokal dari dataset **Internet Firewall Data** (`log2.csv`) milik UCI Machine Learning Repository, berisi **65.532 baris data** (65.533 baris termasuk header) dan **12 kolom**. |
| [README.md](./README.md) | Markdown (`.md`) | — | Dokumentasi profil dataset, sumber resmi, struktur kolom, dan distribusi kelas. |

## Sumber Resmi Dataset

- **Nama Dataset:** Internet Firewall Data
- **Sumber:** UCI Machine Learning Repository (2019)
- **URL:** https://archive.ics.uci.edu/dataset/542/internet%2B
- **DOI:** `10.24432/C5131M`
- **Asal Data:** Catatan (*log*) trafik internet dari perangkat firewall sebuah universitas.

## Struktur Kolom (12 Atribut)

| No | Nama Kolom | Tipe Data | Missing Values | Nilai Unik | Peran | Keterangan |
|---:|---|---|---:|---:|---|---|
| 1 | `Source Port` | `int64` | 0 | 22.724 | Fitur (X) | Port sumber koneksi |
| 2 | `Destination Port` | `int64` | 0 | 3.273 | Fitur (X) | Port tujuan koneksi |
| 3 | `NAT Source Port` | `int64` | 0 | 29.152 | Fitur (X) | Port sumber setelah translasi NAT |
| 4 | `NAT Destination Port` | `int64` | 0 | 2.533 | Fitur (X) | Port tujuan setelah translasi NAT |
| 5 | `Action` | `object` | 0 | 4 | **Target (y)** | Tindakan firewall (`allow`, `deny`, `drop`, `reset-both`) |
| 6 | `Bytes` | `int64` | 0 | 10.724 | Fitur (X) | Total volume data dalam byte |
| 7 | `Bytes Sent` | `int64` | 0 | 6.683 | Fitur (X) | Volume byte yang dikirim |
| 8 | `Bytes Received` | `int64` | 0 | 8.814 | Fitur (X) | Volume byte yang diterima |
| 9 | `Packets` | `int64` | 0 | 1.116 | Fitur (X) | Jumlah total paket pada koneksi |
| 10 | `Elapsed Time (sec)` | `int64` | 0 | 915 | Fitur (X) | Durasi koneksi dalam detik |
| 11 | `pkts_sent` | `int64` | 0 | 749 | Fitur (X) | Jumlah paket yang dikirim |
| 12 | `pkts_received` | `int64` | 0 | 922 | Fitur (X) | Jumlah paket yang diterima |

## Ringkasan Karakteristik Data

- **Missing values:** 0 pada seluruh kolom.
- **Baris duplikat identik:** 8.362 baris (12,76% dari total data), sehingga tersisa **57.170 baris unik** setelah deduplikasi.
- **Distribusi kelas target (`Action`):**

| Kelas `Action` | Data Asli (65.532) | Duplikat Identik | Data Unik (57.170) |
|---|---:|---:|---:|
| `allow` | 37.640 (57,44%) | 201 (0,53%) | 37.439 (65,49%) |
| `deny` | 14.987 (22,87%) | 6.945 (46,34%) | 8.042 (14,07%) |
| `drop` | 12.851 (19,61%) | 1.216 (9,46%) | 11.635 (20,35%) |
| `reset-both` | 54 (0,08%) | 0 (0,00%) | 54 (0,09%) |

> **Catatan:** Kelas `reset-both` sangat minoritas (hanya 54 baris), sehingga evaluasi model tidak cukup hanya melihat *accuracy*, melainkan wajib memperhatikan *Macro F1*, *Balanced Accuracy*, dan *recall* per kelas.

---

[← Kembali ke README utama UAS](../README.md)

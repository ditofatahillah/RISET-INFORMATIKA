# Dataset Final — Panduan

## Dataset yang direncanakan
| Dataset | Cakupan label (ringkas) | Catatan |
|---|---|---|
| CICIDS2017 | Benign dan beberapa kategori serangan seperti DoS, DDoS, PortScan, brute force, web attack, bot, infiltration | Memiliki beberapa file/hari dan label rinci; perlu normalisasi label |
| CSE-CIC-IDS2018 | Benign, brute force, DoS/DDoS, bot, web attack, infiltration, dan kategori lain | Struktur fitur dan distribusi berbeda dari CICIDS2017 |
| UNSW-NB15 | Normal, Fuzzers, Analysis, Backdoor, DoS, Exploits, Generic, Reconnaissance, Shellcode, Worms | Fitur dan taksonomi berbeda; tidak identik dengan CIC datasets |

## Sumber awal
- CICIDS2017: https://www.unb.ca/cic/datasets/ids-2017.html
- CSE-CIC-IDS2018: https://www.unb.ca/cic/datasets/ids-2018.html
- UNSW-NB15: https://research.unsw.edu.au/projects/unsw-nb15-dataset

## Kebijakan penyimpanan
Jangan commit dataset mentah berukuran besar ke GitHub. Simpan lokal/Google Drive. Commit README, skrip pemrosesan, konfigurasi nonrahasia, dan hasil agregat yang boleh dibagikan.

## Wajib dicatat untuk setiap dataset
- URL sumber dan tanggal unduh
- Nama file dan ukuran
- Jumlah baris sebelum/sesudah pembersihan
- Daftar fitur yang dipakai
- Nama kolom label asli dan pemetaan label
- Jumlah sampel per kelas
- Missing value, duplikasi, dan nilai tak hingga
- SHA-256 checksum bila memungkinkan

## Catatan harmonisasi
Jangan melakukan cross-dataset dengan menyatukan kolom yang kebetulan memiliki nama sama tanpa verifikasi definisi, unit, dan cara ekstraksi. Mulai dari inventarisasi fitur, tentukan irisan fitur yang semakna, lalu dokumentasikan fitur yang dikeluarkan. Taksonomi label harus dipetakan melalui tabel eksplisit dan kelas yang tidak ekuivalen harus dikeluarkan dari eksperimen cross-dataset atau dilaporkan sebagai keterbatasan.

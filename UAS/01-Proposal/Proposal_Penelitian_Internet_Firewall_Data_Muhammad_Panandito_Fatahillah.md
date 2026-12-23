# PROPOSAL PENELITIAN

## ANALISIS PERBANDINGAN ALGORITMA DECISION TREE DAN RANDOM FOREST DALAM KLASIFIKASI AKTIVITAS TRAFIK FIREWALL MENGGUNAKAN DATASET INTERNET FIREWALL DATA

Disusun untuk memenuhi tugas mata kuliah Riset Informatika

Disusun oleh:  
**MUHAMMAD PANANDITO FATAHILLAH**  
NPM: 23081010200  
Program Studi: Informatika  
Kelas: Riset Informatika C081

**PROGRAM STUDI INFORMATIKA**  
**2026**

---

## IDENTITAS PENELITIAN

| Komponen | Keterangan |
|---|---|
| **Judul** | Analisis Perbandingan Algoritma Decision Tree dan Random Forest dalam Klasifikasi Aktivitas Trafik Firewall Menggunakan Dataset Internet Firewall Data |
| **Nama** | Muhammad Panandito Fatahillah |
| **NPM** | 23081010200 |
| **Program Studi** | Informatika |
| **Mata Kuliah** | Riset Informatika |
| **Kelas** | Riset Informatika C081 |
| **Bidang Kajian** | Jaringan Komputer, Keamanan Jaringan, dan Machine Learning |

---

## RINGKASAN PROPOSAL

Penelitian ini bertujuan membandingkan kinerja algoritma Decision Tree dan Random Forest dalam mengklasifikasikan aktivitas trafik berdasarkan catatan (log) firewall. Data yang digunakan adalah Internet Firewall Data dari UCI Machine Learning Repository, yang berisi 65.532 catatan dengan 12 atribut dan empat label tindakan firewall. Atribut masukan menggambarkan karakteristik koneksi, seperti port sumber dan tujuan, jumlah byte, jumlah paket, serta durasi koneksi. Label keluaran merepresentasikan tindakan firewall, yaitu `allow`, `deny`, `drop`, dan `reset-both`.

Penelitian dilaksanakan melalui tahapan pemahaman data, prapemrosesan, pembagian data secara *stratified*, pelatihan kedua algoritma, dan evaluasi menggunakan *accuracy*, *precision*, *recall*, *F1-score*, *macro-F1*, *balanced accuracy*, *confusion matrix*, serta waktu komputasi. Perhatian khusus diberikan pada ketidakseimbangan kelas, terutama kelas `reset-both` yang jumlahnya jauh lebih sedikit dibandingkan kelas lain. Hasil penelitian diharapkan memberikan gambaran empiris mengenai perbedaan kinerja kedua algoritma pada klasifikasi aktivitas firewall serta menjadi bahan pertimbangan dalam analisis log jaringan berbasis pembelajaran mesin.

**Kata kunci:** Decision Tree, Random Forest, firewall, klasifikasi trafik, machine learning, Internet Firewall Data.

---

## BAB I — PENDAHULUAN

### 1.1 Latar Belakang

Jaringan komputer menjadi infrastruktur penting dalam mendukung pertukaran informasi dan penyediaan layanan digital. Seiring meningkatnya jumlah perangkat dan aktivitas komunikasi data, lalu lintas jaringan yang melewati suatu organisasi juga semakin beragam. Kondisi tersebut menuntut pengelolaan jaringan yang tidak hanya memperhatikan ketersediaan konektivitas, tetapi juga aspek keamanan dan pengendalian akses terhadap sumber daya jaringan.

Salah satu komponen yang berperan dalam pengamanan jaringan adalah firewall. Firewall menerapkan seperangkat aturan untuk memeriksa lalu lintas yang masuk maupun keluar, kemudian menentukan tindakan terhadap koneksi atau paket yang diproses. Tindakan tersebut dapat berupa mengizinkan koneksi, menolak, membuang, atau mengirimkan reset terhadap koneksi. Aktivitas pemeriksaan dan keputusan firewall umumnya direkam dalam bentuk log. Catatan tersebut memuat informasi yang dapat digunakan untuk memahami karakteristik komunikasi jaringan dan pola keputusan kebijakan firewall.

Namun, jumlah catatan firewall yang terus bertambah dapat menyulitkan proses pemeriksaan secara manual. Analisis berbasis pembelajaran mesin (*machine learning*) dapat dimanfaatkan untuk mempelajari hubungan antara karakteristik trafik dan tindakan firewall. Dalam konteks klasifikasi, model dilatih menggunakan data berlabel untuk memprediksi kelas tindakan berdasarkan atribut yang tersedia. Pendekatan ini tidak dimaksudkan untuk menggantikan kebijakan keamanan firewall, melainkan untuk mengkaji kemampuan algoritma dalam mengenali pola pada data log.

Penelitian ini menggunakan algoritma Decision Tree dan Random Forest. Decision Tree membentuk aturan keputusan berbasis pemisahan atribut sehingga proses klasifikasinya relatif mudah ditelusuri. Sementara itu, Random Forest menggabungkan sejumlah pohon keputusan untuk menghasilkan prediksi berdasarkan mekanisme *ensemble*. Kedua algoritma dipilih karena sesuai untuk data tabular, dapat digunakan untuk klasifikasi multikelas, dan menyediakan pendekatan yang berbeda dalam membangun model.

Dataset yang digunakan adalah Internet Firewall Data yang tersedia pada UCI Machine Learning Repository. Berdasarkan dokumentasi UCI, dataset ini terdiri atas 65.532 *instance* dan 12 fitur, tidak memiliki nilai hilang, serta ditujukan antara lain untuk tugas klasifikasi. File `log2.csv` berukuran sekitar 2,7 MB sehingga relatif ringan untuk diolah menggunakan Google Colab atau komputer pribadi. Atributnya mencakup `Source Port`, `Destination Port`, `NAT Source Port`, `NAT Destination Port`, `Bytes`, `Bytes Sent`, `Bytes Received`, `Packets`, `Elapsed Time (sec)`, `pkts_sent`, dan `pkts_received`, sedangkan `Action` menjadi atribut target [1].

Karakteristik penting dataset adalah distribusi kelas yang tidak seimbang. Kelas `reset-both` hanya memiliki sebagian kecil catatan dibandingkan kelas `allow`, `deny`, dan `drop`. Ketidakseimbangan ini berpotensi menyebabkan model lebih mengutamakan kelas mayoritas. Oleh sebab itu, penilaian model tidak cukup hanya menggunakan *accuracy*. Penelitian ini juga menggunakan *macro-averaged F1-score*, *balanced accuracy*, *recall* per kelas, dan *confusion matrix* agar kinerja pada kelas minoritas tetap diperhatikan. Studi terkait klasifikasi firewall juga menunjukkan bahwa kelas `reset-both` merupakan kelas yang menantang dan bahwa ketidakseimbangan kelas perlu diperhatikan dalam evaluasi [3].

Berdasarkan uraian tersebut, penelitian ini dilakukan untuk membandingkan kinerja Decision Tree dan Random Forest secara terukur pada dataset Internet Firewall Data dengan prosedur pengujian yang sama. Fokus penelitian dibatasi pada klasifikasi label tindakan firewall berdasarkan atribut trafik yang tersedia, bukan pada implementasi firewall secara langsung atau deteksi serangan siber secara umum.

### 1.2 Identifikasi Masalah

- Catatan firewall mengandung sejumlah atribut trafik yang perlu dianalisis untuk memahami pola tindakan firewall.
- Analisis log secara manual dapat menjadi kurang efisien ketika jumlah catatan bertambah.
- Decision Tree dan Random Forest memiliki mekanisme pembelajaran yang berbeda sehingga kinerja keduanya pada dataset yang sama perlu dibandingkan.
- Distribusi label pada dataset tidak seimbang, sehingga *accuracy* saja belum cukup untuk menggambarkan kemampuan klasifikasi seluruh kelas.

### 1.3 Rumusan Masalah

1. Bagaimana tahapan pengolahan dataset Internet Firewall Data agar dapat digunakan untuk klasifikasi aktivitas trafik firewall?
2. Bagaimana kinerja algoritma Decision Tree dalam mengklasifikasikan tindakan firewall berdasarkan atribut trafik?
3. Bagaimana kinerja algoritma Random Forest dalam mengklasifikasikan tindakan firewall berdasarkan atribut trafik?
4. Algoritma manakah yang menunjukkan kinerja lebih baik berdasarkan *accuracy*, *precision*, *recall*, *F1-score*, *macro-F1*, *balanced accuracy*, dan waktu komputasi?

### 1.4 Batasan Masalah

- Penelitian menggunakan dataset publik Internet Firewall Data yang diterbitkan melalui UCI Machine Learning Repository.
- Penelitian dibatasi pada dua algoritma *supervised learning*, yaitu Decision Tree dan Random Forest.
- Target klasifikasi adalah kolom `Action` dengan kelas yang ditemukan pada data mentah, yaitu `allow`, `deny`, `drop`, dan `reset-both`. Penamaan label akan diverifikasi kembali saat proses pemuatan data karena dokumentasi repositori dan sejumlah publikasi dapat menampilkan variasi penulisan label.
- Atribut masukan menggunakan fitur numerik yang tersedia pada dataset. Kolom `Action` tidak digunakan sebagai fitur masukan.
- Eksperimen dilakukan secara *offline* menggunakan Python dan Google Colab atau lingkungan Python setara.
- Penelitian tidak mencakup penerapan model secara langsung pada perangkat firewall, pemblokiran trafik secara otomatis, maupun pengujian serangan secara *real-time*.
- Hasil penelitian hanya menggambarkan kinerja model pada dataset dan skema pengujian yang digunakan, sehingga tidak langsung digeneralisasikan ke seluruh jaringan atau perangkat firewall.

### 1.5 Tujuan Penelitian

1. Menjelaskan dan menerapkan tahapan prapemrosesan dataset Internet Firewall Data untuk klasifikasi aktivitas trafik firewall.
2. Membangun model klasifikasi menggunakan algoritma Decision Tree dan Random Forest.
3. Mengukur kinerja kedua algoritma menggunakan metrik evaluasi klasifikasi multikelas.
4. Membandingkan hasil kedua algoritma dan mengidentifikasi kelebihan serta keterbatasannya pada dataset yang digunakan.

### 1.6 Manfaat Penelitian

#### 1.6.1 Manfaat Teoretis

Penelitian ini diharapkan menambah pemahaman mengenai penerapan dan perbandingan algoritma Decision Tree dan Random Forest pada data log firewall. Penelitian juga memberikan contoh penggunaan metrik evaluasi multikelas, khususnya ketika distribusi label tidak seimbang.

#### 1.6.2 Manfaat Praktis

Secara praktis, hasil penelitian dapat menjadi referensi awal bagi mahasiswa atau administrator jaringan dalam memahami pemanfaatan data log firewall untuk analisis berbasis *machine learning*. Perbandingan model dapat membantu menentukan algoritma yang lebih sesuai berdasarkan keseimbangan kinerja, kemudahan interpretasi, dan waktu komputasi. Hasil ini tidak dimaksudkan sebagai rekomendasi langsung untuk mengubah kebijakan firewall tanpa validasi lebih lanjut.

### 1.7 Sistematika Penulisan

Proposal ini disusun ke dalam tiga bab. Bab I menjelaskan latar belakang, identifikasi masalah, rumusan masalah, batasan masalah, tujuan, manfaat, dan sistematika penulisan. Bab II membahas landasan teori dan penelitian terdahulu yang relevan. Bab III menjelaskan metode penelitian, dataset, tahapan eksperimen, teknik evaluasi, serta rencana waktu pelaksanaan.

---

## BAB II — TINJAUAN PUSTAKA

### 2.1 Jaringan Komputer dan Trafik Jaringan

Jaringan komputer merupakan sekumpulan perangkat yang saling terhubung untuk bertukar data dan berbagi sumber daya. Komunikasi antar perangkat menghasilkan trafik jaringan yang dapat diamati melalui karakteristik seperti alamat atau port komunikasi, jumlah paket, volume data, dan durasi koneksi. Dalam penelitian ini, karakteristik trafik direpresentasikan oleh atribut yang tercatat pada log firewall.

### 2.2 Firewall dan Log Firewall

Firewall adalah mekanisme keamanan jaringan yang mengendalikan lalu lintas berdasarkan aturan atau kebijakan tertentu. Firewall dapat memutuskan untuk mengizinkan, menolak, membuang, atau mereset suatu koneksi. Log firewall merupakan catatan aktivitas yang merekam informasi koneksi dan tindakan yang diambil. Analisis log dapat membantu memahami pola penggunaan jaringan dan perilaku kebijakan penyaringan. Naryanto dan Delimayanti [2] membahas klasifikasi data Internet Firewall menggunakan pendekatan *machine learning* dan menjelaskan bahwa atribut `Action` dapat digunakan sebagai label kelas.

### 2.3 Machine Learning untuk Klasifikasi

*Machine learning* merupakan pendekatan komputasional yang memungkinkan sistem mempelajari pola dari data untuk menghasilkan prediksi atau keputusan. Pada *supervised learning*, proses pembelajaran menggunakan data yang telah memiliki label. Klasifikasi merupakan salah satu tugas *supervised learning* yang bertujuan memetakan data masukan ke dalam kelas yang telah ditentukan. Penelitian ini menggunakan klasifikasi multikelas karena target `Action` memiliki lebih dari dua kategori.

### 2.4 Algoritma Decision Tree

Decision Tree merupakan algoritma klasifikasi yang membangun struktur menyerupai pohon. Setiap simpul internal merepresentasikan pengujian terhadap suatu atribut, cabang merepresentasikan hasil pengujian, dan simpul daun menunjukkan kelas prediksi. Pemisahan data dapat didasarkan pada kriteria seperti *Gini impurity* atau *entropy/information gain*. Kelebihan Decision Tree adalah alur keputusan relatif mudah dijelaskan. Namun, pohon yang terlalu kompleks berisiko mengalami *overfitting*, sehingga parameter seperti `max_depth`, `min_samples_split`, dan `min_samples_leaf` perlu dikendalikan.

### 2.5 Algoritma Random Forest

Random Forest merupakan metode *ensemble* yang membangun sejumlah Decision Tree menggunakan variasi sampel dan pemilihan fitur secara acak. Pada klasifikasi, hasil prediksi umumnya ditentukan melalui *voting* mayoritas dari pohon-pohon yang dibangun. Penggabungan banyak pohon dapat meningkatkan stabilitas dan mengurangi varians dibandingkan satu pohon keputusan, meskipun interpretasi model secara keseluruhan menjadi lebih kompleks. Parameter yang dapat diatur antara lain `n_estimators`, `max_depth`, `min_samples_split`, `min_samples_leaf`, dan `max_features`.

### 2.6 Evaluasi Model Klasifikasi

Evaluasi dilakukan dengan membandingkan label aktual dan label hasil prediksi pada data pengujian. Metrik yang digunakan meliputi:

- **Accuracy:** proporsi seluruh prediksi yang benar terhadap jumlah seluruh data uji.
- **Precision:** proporsi prediksi positif suatu kelas yang benar. Pada klasifikasi multikelas, *precision* dihitung per kelas dan dapat dirata-ratakan.
- **Recall:** proporsi data aktual suatu kelas yang berhasil dikenali oleh model.
- **F1-score:** rata-rata harmonis antara *precision* dan *recall*.
- **Macro-F1:** rata-rata *F1-score* seluruh kelas dengan bobot yang sama, sehingga kelas minoritas tetap berkontribusi setara.
- **Balanced accuracy:** rata-rata *recall* setiap kelas, berguna ketika distribusi kelas tidak seimbang.
- **Confusion matrix:** matriks yang menunjukkan jumlah prediksi benar dan salah untuk setiap pasangan kelas aktual dan prediksi.
- **Waktu komputasi:** waktu pelatihan dan prediksi yang dicatat untuk membandingkan efisiensi kedua model.

*Accuracy* tetap dilaporkan, tetapi tidak dijadikan satu-satunya dasar pemilihan model. Pada data yang tidak seimbang, model dapat memperoleh *accuracy* tinggi dengan mengutamakan kelas mayoritas, sementara kemampuan mengenali kelas minoritas tetap rendah. Karena itu, *macro-F1*, *balanced accuracy*, dan *recall* tiap kelas menjadi ukuran penting dalam penelitian ini.

### 2.7 Dataset Internet Firewall Data

Internet Firewall Data tersedia melalui UCI Machine Learning Repository dan dikumpulkan dari catatan trafik internet pada firewall sebuah universitas. Dokumentasi UCI mencatat 65.532 *instance*, 12 fitur, tidak adanya *missing values*, serta file `log2.csv` berukuran sekitar 2,7 MB [1]. Dataset ini sesuai untuk penelitian kelas karena dapat diolah pada perangkat komputasi umum tanpa kebutuhan infrastruktur jaringan khusus.

| Atribut | Peran | Keterangan ringkas |
|---|---|---|
| `Source Port` | Fitur | Port sumber koneksi. |
| `Destination Port` | Fitur | Port tujuan koneksi. |
| `NAT Source Port` | Fitur | Port sumber setelah translasi NAT. |
| `NAT Destination Port` | Fitur | Port tujuan setelah translasi NAT. |
| `Bytes` | Fitur | Total volume data dalam byte. |
| `Bytes Sent` | Fitur | Volume byte yang dikirim. |
| `Bytes Received` | Fitur | Volume byte yang diterima. |
| `Packets` | Fitur | Jumlah paket pada koneksi. |
| `Elapsed Time (sec)` | Fitur | Durasi koneksi dalam detik. |
| `pkts_sent` | Fitur | Jumlah paket yang dikirim. |
| `pkts_received` | Fitur | Jumlah paket yang diterima. |
| `Action` | Target | Tindakan firewall: `allow`, `deny`, `drop`, atau `reset-both`. |

Distribusi kelas pada dataset yang umum dilaporkan adalah 37.640 catatan `allow`, 14.987 `deny`, 12.851 `drop`, dan 54 `reset-both` [3]. Distribusi tersebut perlu dihitung ulang dari file yang diunduh sebagai bagian dari validasi data. Perbedaan dokumentasi label dapat terjadi; karena itu, penelitian akan menggunakan label aktual yang ditemukan dalam CSV dan mencatat hasil pemeriksaan tersebut secara eksplisit.

### 2.8 Penelitian Terdahulu

Naryanto dan Delimayanti [2] menerapkan Decision Tree dan K-Nearest Neighbor untuk klasifikasi Internet Firewall Data menggunakan RapidMiner. Penelitian tersebut menunjukkan bahwa dataset yang sama dapat digunakan untuk mengkaji klasifikasi tindakan firewall dan melaporkan Decision Tree sebagai model dengan *accuracy* tertinggi pada eksperimen mereka. Studi ini relevan sebagai bukti bahwa data firewall dapat dianalisis melalui algoritma klasifikasi, tetapi belum secara langsung menjawab perbandingan Decision Tree dengan Random Forest dalam rancangan eksperimen yang ditetapkan pada proposal ini.

Korkmaz et al. [3] meneliti klasifikasi firewall dengan pendekatan jaringan saraf tiruan dan teknik penyeimbangan kelas. Penelitian tersebut menyoroti kesulitan model dalam mengklasifikasikan kelas `reset-both` ketika distribusi kelas tidak seimbang. Temuan tersebut memperkuat alasan penggunaan metrik yang memperhatikan performa per kelas, bukan hanya *accuracy*.

Dengan demikian, penelitian ini mengambil ruang lingkup yang lebih terfokus dan dapat direplikasi untuk tugas riset informatika, yaitu membandingkan dua algoritma berbasis pohon keputusan menggunakan data, pembagian data, dan metrik evaluasi yang sama. Kontribusi yang ditargetkan bukan klaim penciptaan algoritma baru, melainkan evaluasi komparatif yang transparan, sederhana, dan memperhatikan ketidakseimbangan kelas.

### 2.9 Kerangka Pemikiran

Penelitian diawali dengan permasalahan berupa kebutuhan untuk menganalisis catatan aktivitas firewall secara sistematis. Dataset Internet Firewall Data digunakan sebagai sumber data berlabel. Setelah data diperiksa dan dipersiapkan, fitur trafik digunakan sebagai masukan bagi dua model, yaitu Decision Tree dan Random Forest. Kedua model dilatih dan diuji menggunakan pembagian data yang sama. Hasil prediksi kemudian dievaluasi dengan metrik klasifikasi multikelas dan dibandingkan untuk menentukan model yang memberikan kinerja paling seimbang pada dataset tersebut.

| Tahap | Keluaran |
|---|---|
| Identifikasi masalah dan studi pustaka | Rumusan masalah, tujuan, dan dasar teori. |
| Pengumpulan dan pemeriksaan dataset | Data CSV dan profil awal data. |
| Prapemrosesan | Data bersih, fitur, target, dan pembagian data. |
| Pemodelan Decision Tree dan Random Forest | Dua model klasifikasi terlatih. |
| Evaluasi | Nilai metrik, *confusion matrix*, dan waktu komputasi. |
| Perbandingan dan pembahasan | Analisis kelebihan, keterbatasan, dan kesimpulan. |

---

## BAB III — METODOLOGI PENELITIAN

### 3.1 Jenis dan Pendekatan Penelitian

Penelitian ini merupakan penelitian kuantitatif eksperimental berbasis data sekunder. Pendekatan kuantitatif digunakan karena kinerja model diukur melalui nilai metrik evaluasi. Eksperimen dilakukan dengan melatih dan menguji dua algoritma klasifikasi pada dataset yang sama, menggunakan prosedur prapemrosesan dan pembagian data yang konsisten.

### 3.2 Objek dan Sumber Data

Objek penelitian adalah aktivitas trafik yang tercatat pada log firewall. Data diperoleh dari Internet Firewall Data pada UCI Machine Learning Repository melalui alamat https://archive.ics.uci.edu/dataset/542/internet%2B. Dataset dapat diunduh dalam format CSV atau diakses melalui paket `ucimlrepo`. Penelitian akan menyimpan salinan data yang digunakan, mencatat tanggal pengunduhan, serta mencantumkan sitasi dataset sesuai ketentuan repositori.

### 3.3 Variabel Penelitian

| Jenis variabel | Variabel | Keterangan |
|---|---|---|
| Variabel bebas / fitur | `Source Port`, `Destination Port`, `NAT Source Port`, `NAT Destination Port`, `Bytes`, `Bytes Sent`, `Bytes Received`, `Packets`, `Elapsed Time (sec)`, `pkts_sent`, `pkts_received` | Atribut numerik yang digunakan model untuk mempelajari pola trafik. |
| Variabel terikat / target | `Action` | Label kelas tindakan firewall. |
| Variabel perlakuan | Algoritma klasifikasi | Decision Tree dan Random Forest. |
| Variabel evaluasi | Accuracy, precision, recall, F1-score, macro-F1, balanced accuracy, waktu komputasi | Digunakan untuk mengukur dan membandingkan performa model. |

### 3.4 Perangkat dan Perangkat Lunak

- **Perangkat keras:** komputer atau laptop dengan kemampuan menjalankan browser dan notebook Python.
- **Platform eksperimen:** Google Colab atau Jupyter Notebook.
- **Bahasa pemrograman:** Python.
- **Pustaka pengolahan data:** `pandas` dan `NumPy`.
- **Pustaka visualisasi:** `Matplotlib` dan `Seaborn`.
- **Pustaka machine learning:** `scikit-learn`.

### 3.5 Tahapan Penelitian

#### 3.5.1 Studi Literatur

Studi literatur dilakukan dengan menelaah sumber ilmiah mengenai firewall, log jaringan, klasifikasi, Decision Tree, Random Forest, evaluasi klasifikasi, dan ketidakseimbangan kelas. Literatur digunakan untuk menyusun dasar teori, menentukan metrik evaluasi, dan membandingkan hasil penelitian.

#### 3.5.2 Pengumpulan dan Pemahaman Data

Dataset diunduh dari UCI Machine Learning Repository. Pada tahap awal dilakukan pemeriksaan dimensi data, tipe atribut, nilai kosong, nilai duplikat, rentang nilai, serta distribusi label `Action`. Nama kelas pada file CSV diverifikasi secara langsung. Hasil pemeriksaan dicatat agar proses penelitian dapat direplikasi.

#### 3.5.3 Prapemrosesan Data

1. Memastikan kolom target `Action` tersedia dan tidak tercampur ke dalam fitur masukan.
2. Memeriksa nilai kosong, tipe data, nilai tidak wajar, dan duplikasi baris. Karena dokumentasi UCI menyatakan tidak ada *missing values*, pemeriksaan tetap dilakukan untuk memvalidasi file yang digunakan.
3. Memeriksa duplikasi data secara eksplisit. Jika ditemukan baris identik, jumlah dan kebijakan penanganannya dilaporkan. Untuk eksperimen utama, baris duplikat identik dapat dihapus sebelum pembagian data guna mengurangi risiko catatan yang sama muncul pada data latih dan data uji; jumlah data sebelum dan sesudah proses harus dicatat.
4. Memisahkan 11 fitur masukan dari kolom `Action` sebagai target.
5. Melakukan *encoding* label jika diperlukan oleh pustaka, dengan tetap menyimpan pemetaan antara kode dan nama kelas asli.
6. Membagi data menjadi 80% data latih dan 20% data uji menggunakan *stratified split* agar proporsi kelas dipertahankan sejauh memungkinkan. Gunakan `random_state` tetap, misalnya `42`, agar eksperimen dapat direproduksi.
7. Tidak menerapkan normalisasi fitur pada eksperimen utama karena Decision Tree dan Random Forest berbasis pohon umumnya tidak mensyaratkan skala fitur yang seragam.

**Catatan metodologis:** kelas `reset-both` sangat kecil. *Stratified split* dapat mempertahankan keberadaan kelas pada data latih dan data uji, tetapi jumlah contoh uji kelas tersebut tetap terbatas. Oleh karena itu, *recall* dan *F1-score* kelas minoritas perlu ditafsirkan secara hati-hati. Teknik *oversampling* seperti SMOTE tidak dijadikan bagian wajib eksperimen utama agar perbandingan dua algoritma tetap sederhana; jika digunakan pada pengembangan lanjutan, *oversampling* hanya boleh diterapkan pada data latih, bukan sebelum pembagian data.

#### 3.5.4 Pembangunan Model

Dua model dibangun menggunakan pustaka `scikit-learn`. Kedua algoritma menggunakan fitur dan pembagian data yang sama. Untuk mengurangi pengaruh ketidakseimbangan kelas, eksperimen utama dapat menggunakan `class_weight="balanced"` pada Decision Tree dan Random Forest. Pengaturan tersebut diterapkan secara konsisten sebagai konfigurasi pembanding, kemudian dicatat pada laporan eksperimen.

| Model | Konfigurasi awal yang diusulkan | Keterangan |
|---|---|---|
| Decision Tree | `criterion="gini"`; `max_depth=None` atau dibatasi melalui validasi; `class_weight="balanced"`; `random_state=42` | Model pohon tunggal sebagai pembanding yang relatif mudah diinterpretasikan. |
| Random Forest | `n_estimators=100`; `criterion="gini"`; `class_weight="balanced_subsample"`; `random_state=42` | Ensemble pohon keputusan dengan voting mayoritas. |

Parameter di atas merupakan konfigurasi awal, bukan hasil penelitian. Untuk menjaga ruang lingkup tetap sesuai tugas kelas, penelitian dapat menggunakan parameter awal tersebut tanpa pencarian hiperparameter yang luas. Apabila waktu memungkinkan, pengujian tambahan dengan beberapa nilai `max_depth` atau `n_estimators` dapat dilakukan dan dilaporkan sebagai eksperimen lanjutan.

#### 3.5.5 Pengujian dan Evaluasi

Model yang telah dilatih digunakan untuk memprediksi label pada data uji. Nilai prediksi dibandingkan dengan label aktual. Evaluasi mencakup *accuracy*, *precision*, *recall*, *F1-score*, *macro-F1*, *balanced accuracy*, *confusion matrix*, serta waktu pelatihan dan prediksi. Untuk *precision*, *recall*, dan *F1-score*, hasil per kelas dan rata-rata *macro* serta *weighted* dilaporkan agar pembaca dapat melihat performa secara menyeluruh.

#### 3.5.6 Analisis Hasil

Hasil kedua algoritma disajikan dalam tabel dan grafik perbandingan. Analisis tidak hanya menentukan model dengan *accuracy* tertinggi, tetapi juga mempertimbangkan *macro-F1*, *balanced accuracy*, *recall* kelas minoritas, serta waktu komputasi. Apabila satu model memiliki *accuracy* lebih tinggi tetapi gagal mengenali kelas minoritas, kondisi tersebut harus dibahas sebagai keterbatasan, bukan diabaikan.

### 3.6 Rancangan Eksperimen

| Komponen | Rancangan |
|---|---|
| Dataset | Internet Firewall Data, file `log2.csv`. |
| Target | `Action`: `allow`, `deny`, `drop`, `reset-both` (diverifikasi dari CSV). |
| Fitur | Seluruh atribut masukan yang relevan, tanpa kolom target. |
| Pembagian data | 80% latih dan 20% uji; *stratified*; `random_state=42`. |
| Algoritma | Decision Tree dan Random Forest. |
| Penanganan kelas | Eksperimen utama menggunakan `class_weight` seimbang; tidak melakukan *oversampling* pada data uji. |
| Metrik | Accuracy, precision, recall, F1-score, macro-F1, balanced accuracy, confusion matrix, waktu pelatihan dan prediksi. |
| Lingkungan | Python, pandas, scikit-learn, Google Colab/Jupyter. |

### 3.7 Teknik Analisis Data

Analisis dilakukan secara deskriptif-komparatif. Pertama, profil dataset dijelaskan melalui jumlah data, atribut, tipe data, nilai kosong, duplikasi, dan distribusi kelas. Kedua, performa masing-masing algoritma dihitung pada data uji. Ketiga, hasil metrik dibandingkan dalam tabel dan grafik. Keempat, *confusion matrix* dan metrik per kelas dianalisis untuk mengetahui kelas yang paling mudah maupun paling sulit dikenali. Terakhir, waktu komputasi digunakan sebagai informasi tambahan dalam menilai efisiensi.

### 3.8 Validitas dan Reprodusibilitas

Untuk menjaga keterulangan eksperimen, penelitian akan mencatat sumber dan versi dataset, tanggal pengunduhan, proses pembersihan, jumlah data sebelum dan sesudah prapemrosesan, daftar fitur, nilai `random_state`, konfigurasi model, versi pustaka utama, dan hasil evaluasi. Pembagian data yang sama digunakan untuk kedua model. Seluruh transformasi yang mempelajari parameter dari data, apabila ada, harus dipelajari hanya dari data latih untuk mencegah kebocoran data (*data leakage*).

### 3.9 Luaran Penelitian

- Dokumen proposal dan laporan hasil penelitian.
- Notebook Google Colab berisi proses pemuatan data, eksplorasi, prapemrosesan, pelatihan, dan evaluasi.
- Tabel perbandingan kinerja Decision Tree dan Random Forest.
- Visualisasi distribusi kelas dan *confusion matrix* masing-masing model.
- Kesimpulan mengenai kinerja kedua algoritma berdasarkan hasil eksperimen.

### 3.10 Rencana Jadwal Penelitian

| Kegiatan | Minggu 1 | Minggu 2 | Minggu 3 | Minggu 4 |
|---|---|---|---|---|
| Studi literatur dan finalisasi proposal | ✓ | | | |
| Pengunduhan dan eksplorasi dataset | ✓ | ✓ | | |
| Prapemrosesan data | | ✓ | | |
| Implementasi Decision Tree dan Random Forest | | ✓ | ✓ | |
| Evaluasi dan analisis hasil | | | ✓ | |
| Penyusunan laporan dan revisi | | | ✓ | ✓ |

Jadwal bersifat tentatif dan dapat disesuaikan dengan kalender perkuliahan serta arahan dosen pengampu.

---

## DAFTAR PUSTAKA

- **[1]** UCI Machine Learning Repository, “Internet Firewall Data,” 2019. [Online]. Available: https://archive.ics.uci.edu/dataset/542/internet%2B. doi: `10.24432/C5131M`. [Diakses: 23-Des-2026].
- **[2]** R. F. Naryanto and M. K. Delimayanti, “Machine Learning Technique for Classification of Internet Firewall Data Using RapidMiner,” in *2022 6th International Conference on Electrical, Telecommunication and Computer Engineering (ELTICOM)*, 2022, pp. 155–159. doi: `10.1109/ELTICOM57747.2022.10037798`.
- **[3]** A. Korkmaz, S. Bulut, T. Talan, S. Kosunalp, and T. Iliev, “Enhancing Firewall Packet Classification through Artificial Neural Networks and Synthetic Minority Over-Sampling Technique: An Innovative Approach with Evaluative Comparison,” *Applied Sciences*, vol. 14, no. 16, art. 7426, 2024. doi: `10.3390/app14167426`.
- **[4]** L. Breiman, “Random Forests,” *Machine Learning*, vol. 45, pp. 5–32, 2001. doi: `10.1023/A:1010933404324`.
- **[5]** L. Rokach and O. Maimon, “Decision Trees,” in *Data Mining and Knowledge Discovery Handbook*, 2nd ed. Springer, 2010, pp. 165–192.

---

## LAMPIRAN A. RINGKASAN RENCANA EKSPERIMEN

Rencana eksperimen berikut dapat digunakan sebagai daftar pemeriksaan ketika implementasi dilakukan di Google Colab:

1. Unduh file `log2.csv` dari halaman resmi UCI dan simpan salinan dataset yang digunakan.
2. Baca CSV menggunakan `pandas`, lalu tampilkan lima baris pertama, ukuran data, tipe data, dan ringkasan statistik.
3. Periksa nilai kosong, duplikasi, dan distribusi label `Action`.
4. Pisahkan fitur dan target; pastikan `Action` tidak masuk ke dalam fitur.
5. Lakukan `train_test_split` dengan `test_size=0.20`, `stratify=y`, dan `random_state=42`.
6. Latih Decision Tree dan Random Forest pada data latih.
7. Prediksi label data uji menggunakan masing-masing model.
8. Hitung `classification_report`, `confusion_matrix`, `accuracy`, `macro-F1`, `balanced accuracy`, serta waktu pelatihan dan prediksi.
9. Bandingkan hasil dan bahas dampak ketidakseimbangan kelas.

---

## LAMPIRAN B. CATATAN KETERBATASAN DATASET

Dataset Internet Firewall Data berasal dari catatan firewall pada satu lingkungan universitas. Dengan demikian, pola trafik dan distribusi labelnya belum tentu mewakili jaringan lain, jenis perangkat firewall lain, atau kondisi jaringan terkini. Selain itu, kelas `reset-both` memiliki jumlah sampel yang sangat kecil. Oleh karena itu, kesimpulan penelitian harus dibatasi pada dataset dan rancangan pengujian yang dilakukan. Penelitian ini mengukur kemampuan model mempelajari label tindakan firewall yang tercatat, bukan membuktikan bahwa label tersebut selalu identik dengan kategori serangan atau kondisi berbahaya.

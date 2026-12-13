# Research Gap dan Posisi Penelitian

## Isu yang diteliti
1. **Ketergantungan pada satu dataset:** skor tinggi pada satu dataset belum cukup untuk menyimpulkan generalisasi.
2. **Dataset shift:** distribusi fitur dan label dapat berubah antar sumber dataset.
3. **Ketidakseimbangan kelas:** accuracy dapat menutupi kegagalan mendeteksi kelas minoritas.
4. **Harmonisasi lintas dataset:** fitur dan label tidak selalu ekuivalen; keputusan pemetaan memengaruhi validitas evaluasi.
5. **Trade-off performa dan biaya:** model perlu dibandingkan bukan hanya dari skor klasifikasi, tetapi juga waktu pelatihan/inferensi.

## Posisi penelitian
Penelitian ini memfokuskan evaluasi komparatif Random Forest, XGBoost, dan LightGBM pada klasifikasi multikelas, dengan pemisahan hasil in-domain dan cross-dataset. Kontribusi yang realistis adalah protokol evaluasi yang transparan, pemetaan fitur/label yang dapat diaudit, serta analisis kelas yang mengalami penurunan recall.

## Klaim yang harus dihindari
- "Model mendeteksi zero-day" hanya karena diuji pada dataset lain.
- "Model terbaik secara universal" berdasarkan satu split atau satu dataset.
- "Cross-dataset valid" tanpa membuktikan kesetaraan fitur dan label.
- "Akurasi tinggi berarti IDS andal" tanpa melihat Macro-F1, recall per kelas, dan false positive.

## Referensi awal untuk ditelaah
- Sharafaldin, I., Lashkari, A. H., & Ghorbani, A. A. (2018). Toward generating a new intrusion detection dataset and intrusion traffic characterization. *ICISSP*.
- Moustafa, N., & Slay, J. (2015). UNSW-NB15: a comprehensive data set for network intrusion detection systems. *Military Communications and Information Systems Conference*.
- Dokumentasi dataset resmi Canadian Institute for Cybersecurity dan UNSW Canberra.

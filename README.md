<div align="center">

# 🔥 SmokeGuard

**Deteksi dini kebakaran dari data sensor IoT dengan k-Nearest Neighbor**

Tugas Besar Kecerdasan Buatan, Semester Ganjil 2026/2027 (Pembelajaran Mesin untuk Pengenalan Pola)

[Buka di Google Colab](https://colab.research.google.com/github/USERNAME/smokeguard-knn/blob/main/SmokeGuard_KNN.ipynb)

</div>

---

## 📌 Ringkasan

SmokeGuard menerima lima nilai sensor (suhu, kelembapan, TVOC, eCO2, dan PM2.5) lalu memutuskan apakah **alarm kebakaran harus menyala (1)** atau kondisi masih **normal (0)**. Modelnya adalah k-Nearest Neighbor dengan k = 3, dilatih pada 5.000 sampel dari Smoke Detection Dataset.

| Aspek | Keterangan |
|---|---|
| **Masalah** | Klasifikasi biner (alarm vs normal) |
| **Algoritma** | k-Nearest Neighbor, jarak Euclidean, voting mayoritas |
| **Fitur** | Temperature, Humidity, TVOC, eCO2, PM2.5 |
| **Label** | Fire Alarm (1 = alarm, 0 = normal) |
| **Metrik utama** | Recall kelas alarm, karena kebakaran yang terlewat jauh lebih berbahaya daripada alarm palsu |

## 📊 Hasil

Dievaluasi pada 1.000 data uji (seed 42):

| Metrik | Model k-NN | Baseline (selalu alarm) |
|---|---|---|
| Akurasi | **97,80%** | 71,50% |
| Precision | 98,06% | 71,50% |
| Recall | **98,88%** | 100,00% |
| F1-score | 98,47% | 83,38% |

Hasil yang stabil dan terverifikasi:

- **5 seed (0 sampai 4):** akurasi 97,58% ± 0,53%, recall 99,02% ± 0,34%
- **5-fold cross validation:** 97,72% ± 0,42%
- **Tanpa normalisasi:** akurasi turun menjadi 97,00%
- **k-NN buatan sendiri** (`knn_scratch`) menghasilkan prediksi identik dengan scikit-learn pada seluruh data uji
- **Kesalahan:** 22 dari 1.000 data (14 alarm palsu dan 8 kebakaran terlewat), terkumpul di wilayah TVOC rendah

## 🔬 Alur Kerja

1. Dataset mentah (62.630 baris, 16 kolom)
2. Pilih 5 fitur dan 1 label, buang 10 kolom lain, hapus 5 baris duplikat
3. Ambil 5.000 sampel secara stratified
4. Bagi 80:20 menjadi 4.000 data latih dan 1.000 data uji
5. Normalisasi z-score dengan `StandardScaler` (di-fit hanya pada data latih)
6. Pilih nilai k dengan 5-fold cross validation (k ganjil 3 sampai 21, terbaik k = 3)
7. Latih k-NN dan evaluasi pada data uji
8. Validasi tambahan: baseline, 5 seed, k-NN dari nol, analisis prediksi salah, dan kasus uji manual

## 📁 Isi Repository

| File | Keterangan |
|---|---|
| [`SmokeGuard_KNN.ipynb`](SmokeGuard_KNN.ipynb) | Program utama (Python, Google Colab): data, preprocessing, pencarian k, evaluasi, validasi tambahan, dan analisis prediksi salah |
| [`smoke_detection_bersih.csv`](smoke_detection_bersih.csv) | 5.000 data hasil preprocessing |
| [`kasus_uji_manual.csv`](kasus_uji_manual.csv) | 8 sampel (6 data latih dan 2 data uji) untuk perhitungan manual |
| [`Hitungan_Manual_kNN.xlsx`](Hitungan_Manual_kNN.xlsx) | Perhitungan manual di spreadsheet: μ dan σ, nilai z, jarak Euclidean, dan voting k = 3 |
| [`requirements.txt`](requirements.txt) | Daftar library |
| [`README.md`](README.md) | Dokumen ini |

## 🚀 Cara Menjalankan

### Opsi 1: Google Colab (disarankan)

1. Klik tautan **Buka di Google Colab** di bagian atas halaman ini.
2. Pilih menu **Runtime → Run all**.
3. Saat diminta, unggah `smoke_detection_iot.csv` (cara mendapatkannya ada di bagian Dataset).

### Opsi 2: Di komputer sendiri

```bash
git clone https://github.com/USERNAME/smokeguard-knn.git
cd smokeguard-knn
pip install -r requirements.txt
jupyter notebook SmokeGuard_KNN.ipynb
```

Letakkan `smoke_detection_iot.csv` di folder yang sama dengan notebook sebelum menjalankannya.

## 🗂️ Dataset

Data berasal dari **Smoke Detection Dataset** di Kaggle: [kaggle.com/datasets/deepcontractor/smoke-detection-dataset](https://www.kaggle.com/datasets/deepcontractor/smoke-detection-dataset).

- 62.630 baris dan 16 kolom rekaman sensor IoT dari berbagai skenario
- 44.757 data alarm (71,5%) dan 17.873 data normal (28,5%)
- Dataset mentah **tidak disertakan** di repository ini. Unduh lewat tombol **Download** di halaman dataset (perlu login Kaggle), lalu ekstrak file `smoke_detection_iot.csv`.

## 🌡️ Penjelasan Sensor

| Sensor | Satuan | Arti | Hubungannya dengan kebakaran |
|---|---|---|---|
| **Temperature** | °C | Suhu udara | Bisa naik saat ada api, tetapi dataset juga memuat data bersuhu dingin dan di luar ruangan, jadi tidak membedakan kelas dengan jelas |
| **Humidity** | % | Kelembapan relatif udara | Sedikit lebih tinggi saat alarm, pembedanya lemah |
| **TVOC** | ppb | *Total Volatile Organic Compounds*, total gas organik yang mudah menguap | Dilepas bahan yang terbakar atau memanas (plastik, kayu, kertas, kabel). **Fitur yang paling membedakan** normal dan kebakaran |
| **eCO2** | ppm | *Equivalent CO2*, perkiraan kadar karbon dioksida yang dihitung dari gas organik, bukan diukur langsung | Nilai terendahnya selalu 400 ppm (batas bawah sensor), baru naik pada sebagian kondisi kebakaran |
| **PM2.5** | tidak dicantumkan di dataset | Partikel halus di udara berdiameter 2,5 µm atau lebih kecil (sekitar sepersepuluh tebal rambut) | Berasal dari asap dan jelaga, tetapi nilai tengahnya mirip antar kelas dan hanya ekstrem pada sebagian data kebakaran |

## 📏 Rentang Nilai Sensor

### Batas nilai di seluruh data (5.000 sampel)

| Sensor | Minimum | Maksimum |
|---|---|---|
| Temperature (°C) | -22,01 | 59,65 |
| Humidity (%) | 10,80 | 74,89 |
| TVOC (ppb) | 0 | 60.000 |
| eCO2 (ppm) | 400 | 52.456 |
| PM2.5 | 0 | 44.786,43 |

Nilai ekstrem seperti suhu negatif dan TVOC 60.000 ppb (kemungkinan batas atas pembacaan sensor) tidak dibuang, karena bagian dari skenario perekaman dan muncul di kedua kelas.

### Nilai umum pada tiap kondisi

Rentang di bawah adalah setengah data di tengah (kuartil 1 sampai kuartil 3) dengan nilai tengah (median) di dalam kurung.

| Sensor | Kondisi normal (0) | Kondisi ada asap (1) | Dapat membedakan? |
|---|---|---|---|
| Temperature (°C) | 13,6 sampai 27,0 (20,7) | 6,5 sampai 24,8 (20,3) | Tidak, tumpang tindih |
| Humidity (%) | 41 sampai 50 (46,2) | 48 sampai 54 (51,6) | Sedikit |
| **TVOC (ppb)** | **17,5 sampai 181 (86)** | **341 sampai 1.205 (1.103)** | **Ya, paling jelas** |
| eCO2 (ppm) | 400 sampai 415 (400) | 400 sampai 493 (405) | Hampir tidak |
| PM2.5 | 0,7 sampai 2,0 (1,6) | 1,7 sampai 2,2 (2,0) | Hampir tidak |

Cara membacanya:

- **TVOC di bawah sekitar 200 ppb:** hampir selalu kondisi normal.
- **TVOC sekitar 1.000 ppb atau lebih:** hampir selalu ada asap atau alarm.
- **TVOC 300 sampai 900 ppb:** wilayah abu-abu tempat kedua kelas saling tumpang tindih. Di sinilah model paling sering salah menebak: semua 14 alarm palsu di data uji ber-TVOC di bawah 200 ppb, dan 7 dari 8 kebakaran yang terlewat ber-TVOC di bawah 300 ppb.
- Suhu, eCO2, dan PM2.5 tidak cukup untuk memutuskan sendirian. Model memakai kelima sensor sekaligus lewat jarak Euclidean.

## ⚠️ Batasan

- Data berasal dari skenario percobaan dan belum diuji dengan sensor di lingkungan nyata.
- Pembagian data acak bisa membuat akurasi terlalu optimis, karena sampel dari sesi rekaman yang sama dapat masuk ke data latih dan data uji sekaligus.
- Hanya 5.000 dari 62.625 data yang dipakai supaya k-NN tetap cepat.
- Nilai ekstrem (suhu negatif, TVOC 60.000 ppb) tidak dibuang, sehingga dapat memengaruhi normalisasi.

## 📚 Referensi

1. deepcontractor, "Smoke Detection Dataset," Kaggle.
2. Ayrancı dan Erkmen, "IoT-Based Fire Detection: A Comparative Study of Machine Learning Techniques," [akses terbuka](https://dergipark.org.tr/en/pub/ngumuh/article/1444349).
3. Liecero dkk., "Comparative Analysis of Four Machine Learning Algorithms for Smoke Detection Using SMOTE-Rebalanced Sensor Data," *Sinkron*, 2026, [akses terbuka](https://jurnal.polgan.ac.id/index.php/sinkron/article/view/15546).
4. J. H. Cho, "Detection of Smoking in Indoor Environment Using Machine Learning," *Applied Sciences*, 2020, [akses terbuka](https://www.mdpi.com/2076-3417/10/24/8912).
5. Jamal dkk., "Optimizing Fire Safety: Reducing False Alarms Using Advanced Machine Learning Techniques," arXiv:2503.09960, 2025, [akses terbuka](https://arxiv.org/pdf/2503.09960).
6. F. Pedregosa dkk., "Scikit-learn: Machine Learning in Python," *Journal of Machine Learning Research*, vol. 12, 2011.

## 👤 Penyusun

**Achmad Syauqi Ariyadi** (101032400180)

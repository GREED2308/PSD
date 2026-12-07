# Proses dan Hasil Klasifikasi Kerapian Citra Sepatu

Bagian ini menjelaskan persiapan citra, ekstraksi fitur, pemodelan, evaluasi,
dan deployment setelah pemahaman masalah dan data.

Repositori sumber:
[Clasifikasi Image](https://github.com/Deocandra/Clasifikasi_image).

## 1. Persiapan Data dan Ekstraksi Fitur

Pipeline memindai citra dengan ekstensi yang didukung, membaca citra sebagai
RGB, lalu menggunakan SHA-256 untuk mengidentifikasi berkas identik. Salinan
duplikat tidak diberi bobot berulang pada dataset fitur, sedangkan citra
identik yang muncul pada label berbeda dikeluarkan agar tidak memasukkan
konflik target ke pemodelan.

Citra yang lolos pemeriksaan diubah ukurannya menjadi **256 × 256 piksel**.
Selanjutnya, satu citra diubah menjadi **42 fitur numerik**:

| Kelompok fitur | Jumlah | Informasi yang diringkas |
|---|---:|---|
| Canny edge | 3 | Kepadatan dan statistik tepi |
| GLCM | 6 | Kontras, dissimilarity, homogenitas, energi, korelasi, dan entropi tekstur |
| Statistik RGB | 9 | Mean, standar deviasi, dan skewness kanal merah, hijau, biru |
| Statistik HSV | 6 | Mean dan standar deviasi hue, saturation, dan value |
| LBP | 10 | Histogram pola tekstur lokal |
| Tata letak spasial | 4 | Kepadatan tepi pada tiga pita horizontal dan variasinya |
| Hough dan kontur | 4 | Jumlah/variasi sudut garis serta jumlah/luas kontur |
| **Total** | **42** | |

Nilai non-finite ditangani sebelum data dipakai model. Hasil ekstraksi
disimpan sebagai dataset tabular dengan satu baris per citra dan satu kolom
target label.

### Catatan tentang preprocessing

Materi sumber juga memuat contoh umum seperti augmentasi, HOG, pembagian
80:20, dan `StandardScaler`. Namun, hasil model yang dilaporkan pada proyek
ini berasal dari implementasi aktual: deduplikasi, resize 256 × 256, ekstraksi
42 fitur di atas, dan evaluasi silang terstratifikasi. Augmentasi, HOG, serta
scaling tidak digunakan dalam pipeline yang menghasilkan metrik tersebut.
Pembedaan ini penting agar laporan hasil tidak mencampur contoh pembelajaran
dengan proses eksperimen yang benar-benar dijalankan.

## 2. Pemodelan

Model utama adalah **Extra Trees Classifier**, sebuah ensemble pohon keputusan
yang menguji pemisahan fitur secara acak. Karena model menerima fitur numerik
tabular dan berbasis pohon, pipeline ini tidak memerlukan penskalaan fitur
seperti yang sering digunakan pada model berbasis jarak.

Evaluasi memakai **5-fold stratified cross-validation**. Pada tiap fold,
hyperparameter dicari dengan `GridSearchCV` di dalam data latih, kemudian
model terbaik diuji pada fold luar. Dengan demikian, setiap prediksi
out-of-fold dibuat pada sampel yang tidak dipakai melatih model fold
tersebut. Model final dipilih melalui pencarian parameter pada keseluruhan
dataset dan disimpan untuk aplikasi.

Konfigurasi model final yang tercatat:

| Parameter | Nilai |
|---|---|
| Jumlah pohon | 250 |
| Kriteria pemisahan | Entropy |
| `max_features` | 0,25 |
| `min_samples_split` | 2 |
| `min_samples_leaf` | 1 |
| `class_weight` | Balanced |
| Seed acak | 42 |

## 3. Evaluasi dan Hasil

Hasil berikut adalah evaluasi out-of-fold dari 184 citra, bukan hasil
pembanding model lain:

| Metrik | Hasil |
|---|---:|
| Accuracy OOF | 80,43% |
| Rata-rata accuracy per fold | 80,45% ± 4,26% |
| Macro precision | 80,50% |
| Macro recall | 80,41% |
| Macro F1 OOF | 80,41% |
| Rata-rata macro F1 per fold | 80,32% ± 4,42% |
| ROC-AUC | 87,67% |

Dengan urutan kelas **Tidak Rapi, Rapi**, confusion matrix out-of-fold adalah:

| Aktual \ Prediksi | Tidak Rapi | Rapi |
|---|---:|---:|
| Tidak Rapi | 77 | 16 |
| Rapi | 20 | 71 |

Artinya, 77 citra Tidak Rapi dan 71 citra Rapi diklasifikasikan dengan benar
dalam prediksi out-of-fold. Sebanyak 16 citra Tidak Rapi diprediksi Rapi dan
20 citra Rapi diprediksi Tidak Rapi.

Fitur importance tertinggi pada model final mencakup `lbp_3`, `mean_h`, dan
`lbp_7`; sejumlah fitur LBP juga muncul dalam sepuluh besar. Ini menunjukkan
fitur tekstur dan warna berkontribusi pada pemisahan menurut model, tetapi
tidak membuktikan hubungan sebab-akibat atau menjamin pola yang sama pada
dataset lain.

### Interpretasi dan keterbatasan hasil

Setiap fold hanya menguji sekitar 36–37 citra, sehingga beberapa sampel
ambigu dapat mengubah skor. Akurasi fold tercatat bervariasi dari 72,97%
hingga 83,78%. Kesalahan dapat berkaitan dengan latar bermotif, pencahayaan,
atau sudut pengambilan; faktor tersebut perlu diuji lebih lanjut, bukan
dianggap sebagai penyebab pasti hanya dari metrik.

Dataset 184 citra masih terbatas dan dikumpulkan dari lingkungan tertentu.
Hasil cross-validation tidak otomatis menjamin kinerja pada lokasi, kamera,
jenis sepatu, atau kondisi cahaya yang berbeda. Angka baseline model lain
yang masih berupa placeholder pada materi sumber tidak disajikan sebagai
hasil eksperimen.

## 4. Deployment dan Penggunaan

Model diintegrasikan ke aplikasi web **Streamlit**. Pengguna dapat memberi
masukan melalui unggahan foto atau kamera, lalu aplikasi menampilkan kelas
prediksi dan skor model. Proyek juga menyediakan dukungan kamera ESP32-CAM
untuk pengambilan gambar, serta konfigurasi Docker dan Docker Compose.

Deployment lokal dengan Docker Compose dikonfigurasi untuk diakses pada
`http://localhost:8081`. Fitur kamera memerlukan perangkat dan koneksi lokal
yang sesuai. Repositori belum menyediakan URL aplikasi publik yang dapat
dianggap sebagai deployment online aktif.

Model yang digunakan aplikasi adalah model terlatih yang dimuat saat aplikasi
berjalan; pengguna tidak perlu melatih ulang model untuk setiap prediksi.
Apabila model dilatih kembali, versi dependensi dan berkas model perlu dijaga
agar konsisten.

## 5. Kesimpulan dan Pengembangan

Proyek membangun alur dari pembersihan 388 berkas mentah menjadi 184 citra
unik, ekstraksi 42 fitur, evaluasi Extra Trees menggunakan 5-fold stratified
cross-validation, hingga aplikasi Streamlit yang dapat dikemas dengan Docker.
Pada evaluasi out-of-fold, model memperoleh accuracy 80,43%, macro F1 80,41%,
dan ROC-AUC 87,67%.

Pengembangan selanjutnya dapat memperluas variasi data, menguji kondisi
pencahayaan dan latar yang lebih beragam, serta membandingkan fitur buatan
tangan dengan pendekatan lain menggunakan evaluasi yang sama. Deteksi lokasi
sepatu dapat dipertimbangkan sebelum klasifikasi agar latar yang tidak
relevan lebih sedikit memengaruhi keputusan. Setiap klaim peningkatan perlu
didukung hasil eksperimen pada data uji yang sesuai.

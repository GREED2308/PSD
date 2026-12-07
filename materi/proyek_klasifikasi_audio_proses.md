# Proses dan Hasil Klasifikasi Audio

Bagian ini menjelaskan persiapan data, ekstraksi fitur, pemodelan, evaluasi,
dan deployment setelah pemahaman masalah dan data.

Repositori sumber: [PSD Audio Detect](https://github.com/GREED2308/PSD_Audio_detect).

## 1. Persiapan Data dan Ekstraksi Fitur

Berkas asli dipertahankan. Pipeline membuat manifest dan fingerprint SHA-256
untuk mengidentifikasi konten yang sama, memilih satu wakil deterministik bagi
duplikasi dalam kelas, dan menandai konflik lintas kelas. Konflik tidak
diperbaiki secara otomatis berdasarkan prediksi model.

Semua audio didekode sebagai **mono 16 kHz**. Librosa menjadi decoder utama,
dengan FFmpeg sebagai jalur cadangan untuk kontainer yang tidak berhasil
dibaca. Audio tidak dinormalisasi volumenya dan bagian hening tidak dibuang
otomatis karena energi maupun konteks keheningan mungkin relevan untuk tugas
ini. Prinsip pentingnya adalah preprocessing training dan deployment memakai
definisi fitur yang sama.

Setiap berkas kemudian diubah menjadi 32 nilai numerik:

| Kelompok fitur | Isi | Jumlah |
|---|---|---:|
| RMS | Mean dan standar deviasi energi | 2 |
| Spectral centroid | Mean dan standar deviasi pusat spektral | 2 |
| Zero-crossing rate | Mean dan standar deviasi laju lintasan nol | 2 |
| MFCC 1–13 | Mean dan standar deviasi untuk tiap koefisien | 26 |
| **Total** | | **32** |

Fitur merangkum sinyal dalam satu vektor per rekaman. RMS menggambarkan
karakteristik energi, sedangkan centroid, zero-crossing rate, dan MFCC
merangkum karakteristik spektral. Tidak satu pun fitur tersebut sendirian
menentukan apakah sebuah rekaman benar-benar berisik.

## 2. Pemodelan

Model yang digunakan adalah **Random Forest** dari scikit-learn. Untuk
mengurangi kebocoran data, sampel yang berasal dari kelompok rekaman yang sama
ditempatkan pada partisi yang sama. Evaluasi menggunakan `StratifiedGroupKFold`
5-fold; satu fold menjadi test set, sedangkan pencarian parameter dilakukan
dengan grouped cross-validation pada data train.

| Partisi | Sampel | Berisik | Non-berisik | Grup sumber |
|---|---:|---:|---:|---:|
| Train | 149 | 74 | 75 | 21 |
| Test | 34 | 18 | 16 | 6 |
| Grup sumber yang tumpang tindih | **0** | | | |

Pencarian parameter mempertimbangkan jumlah pohon 200 atau 400, kedalaman
pohon tanpa batas atau 12, `min_samples_leaf` 1/2/4, serta `max_features`
`sqrt` atau 0,7. Kriteria pemilihan adalah macro F1 pada grouped
cross-validation. Konfigurasi terpilih pada eksperimen ini menggunakan 200
pohon, `max_depth=None`, `min_samples_leaf=4`, dan `max_features=sqrt`.

## 3. Evaluasi dan Hasil

Pada satu held-out test set berisi 34 sampel, model memperoleh:

| Metrik | Hasil |
|---|---:|
| Accuracy | 88,24% |
| Balanced accuracy | 88,54% |
| Macro precision | 88,54% |
| Macro recall | 88,54% |
| Macro F1 | 88,24% |
| Macro F1 terbaik pada grouped CV internal | 73,23% |

Rincian per kelas:

| Kelas | Precision | Recall | F1-score | Sampel |
|---|---:|---:|---:|---:|
| Non-berisik | 83,33% | 93,75% | 88,24% | 16 |
| Berisik | 93,75% | 83,33% | 88,24% | 18 |

Dengan urutan baris dan kolom **Non-berisik, Berisik**, confusion matrix-nya:

| Aktual \ Prediksi | Non-berisik | Berisik |
|---|---:|---:|
| Non-berisik | 15 | 1 |
| Berisik | 3 | 15 |

Sebagai pembanding, `DummyClassifier` yang selalu memilih kelas mayoritas
mendapat accuracy 47,06% dan macro F1 32,00% pada test set yang sama. Hasil
Random Forest lebih baik pada pembagian ini, tetapi belum membuktikan
generalisasi ke semua perangkat atau lingkungan.

### Cara membaca hasil

Test set hanya berisi 34 sampel dan enam grup sumber. Macro F1 pada grouped
cross-validation internal (73,23%) lebih rendah daripada macro F1 pada test
set (88,24%), sehingga skor cukup sensitif terhadap sampel dan grup yang
terpilih. Label folder juga belum diverifikasi manual satu per satu. Hasil
ini mengukur kecocokan terhadap label sumber, bukan kepastian bahwa label
tersebut benar secara semantik.

Importance fitur dari Random Forest membantu melihat fitur yang dipakai model,
namun bukan bukti sebab-akibat. Kandidat label yang tidak konsisten perlu
diperiksa kembali dengan mendengarkan rekaman dan menelusuri sumbernya; label
tidak seharusnya diganti otomatis berdasarkan prediksi.

## 4. Deployment dan Penggunaan

Aplikasi Streamlit menerima suara dari mikrofon browser melalui WebRTC. Audio
dikonversi ke mono 16 kHz, disusun menjadi jendela bergulir (default 10 detik),
lalu diproses memakai 32 fitur yang sama dengan pipeline training. Prediksi
kelas dan skor model diperbarui berkala; interval pembaruan default adalah
dua detik. Pengguna dapat memulai dan menghentikan stream melalui antarmuka.

Aplikasi tidak menyimpan stream audio ke berkas secara permanen. Namun, audio
dikirim ke proses Python yang menjalankan aplikasi untuk dianalisis. Jika
di-host online, pemrosesan berlangsung di server hosting. Akses mikrofon
memerlukan izin browser; hosting publik umumnya memerlukan HTTPS dan koneksi
WebRTC yang berfungsi.

Pipeline dan prediksi CLI telah diuji, dan lima tes otomatis proyek dilaporkan
lulus. Antarmuka mikrofon belum divalidasi end-to-end pada lingkungan
pembuatan paket, sehingga pengujian langsung di perangkat presentasi tetap
diperlukan. Kinerja pada rekaman file tidak dapat langsung dianggap sebagai
kinerja pada stream live yang jendela audionya lebih pendek.

## 5. Kesimpulan dan Pengembangan

Proyek menghasilkan pipeline dari audit duplikasi hingga deployment prototipe:
207 entri awal diproses menjadi 183 sampel unik untuk pemodelan, setiap audio
direpresentasikan dengan 32 fitur, dan Random Forest mencapai accuracy
88,24% pada satu held-out test set. Validasi berbasis grup membantu mencegah
rekaman dari sumber yang sama tersebar antara train dan test.

Pengembangan berikutnya sebaiknya memverifikasi label yang berkonflik dan
kandidat bermasalah, mengumpulkan rekaman independen dari kondisi yang lebih
beragam, mengulang evaluasi grouped cross-validation, serta menguji aplikasi
live secara khusus. Sistem ini bukan pengukur dB dan belum boleh dianggap
sebagai alat pengukuran kebisingan tersertifikasi.

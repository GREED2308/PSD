# Data Understanding — Klasifikasi Kerapian Citra Sepatu

## Sumber dan Distribusi Dataset

Dataset berupa foto primer yang dikumpulkan di lingkungan kampus dan
diorganisasi menurut label kelas. Data awal berisi 388 berkas. Setelah
pembersihan berbasis hash, 184 citra unik dipertahankan untuk pemodelan;
berkas identik dan konflik label tidak dihitung sebagai sampel unik.

| Kelas | Citra unik | Proporsi |
|---|---:|---:|
| Tidak Rapi (berantakan) | 93 | 50,54% |
| Rapi | 91 | 49,46% |
| **Total** | **184** | **100%** |

Distribusi kelas relatif seimbang. Berkas sumber menggunakan format citra
umum seperti JPG, JPEG, dan PNG; resolusi awal bervariasi dan diseragamkan
pada tahap persiapan data.

## Variasi dan Kualitas Data

Foto berbeda dalam pencahayaan (terang, redup, atau berbayang), sudut
pengambilan, jarak kamera, dan latar seperti lantai atau rak. Variasi ini
dapat mengubah fitur tepi, tekstur, warna, dan tata letak meskipun label
kerapian sama.

| Aspek | Dampak yang perlu diperhatikan |
|---|---|
| Pencahayaan | Mengubah intensitas warna dan respons deteksi tepi. |
| Sudut dan jarak | Mengubah skala, orientasi, dan kepadatan pola sepatu. |
| Latar | Tekstur lantai atau rak dapat ikut menjadi sinyal bagi model. |
| Duplikasi | Salinan identik dapat membuat evaluasi tampak lebih baik jika tersebar ke data uji. |
| Asal data | Koleksi kampus belum tentu mewakili lokasi dan kamera lain. |

Pipeline menggunakan SHA-256 untuk mengidentifikasi gambar identik sebelum
ekstraksi fitur. Citra konflik yang sama tetapi berada di label berbeda
dikeluarkan agar tidak mengajarkan target yang bertentangan.

## Interpretasi Dataset

Jumlah 184 citra cukup untuk menjalankan eksperimen awal, tetapi masih
terbatas untuk menyimpulkan kinerja pada kondisi umum. Karena citra berasal
dari lingkungan tertentu, evaluasi lanjutan perlu mencakup lokasi, jenis
sepatu, kamera, latar, dan pencahayaan yang lebih beragam. Hasil evaluasi dan
keterbatasan fold dijelaskan pada halaman
[Proses, evaluasi, dan deployment](proyek_klasifikasi_citra_sepatu_proses.md).

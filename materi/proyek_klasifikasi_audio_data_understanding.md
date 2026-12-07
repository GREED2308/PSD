# Data Understanding — Klasifikasi Audio

## Sumber dan Jumlah Data

Dataset awal terdiri dari dua arsip audio yang disediakan untuk proyek.

| Label sumber | Entri |
|---|---:|
| Berisik | 104 |
| Non-berisik | 103 |
| **Total** | **207** |

Seluruh 207 berkas berhasil didekode saat audit. Pemeriksaan isi menemukan
204 kontainer MP3, dua AAC, dan satu kontainer MOV/MP4 dengan codec AAC.
Karena ekstensi tidak selalu menunjukkan format isi, pipeline membaca dan
mendekode konten berkas, bukan hanya mengandalkan nama ekstensi.

## Karakteristik Rekaman

| Karakteristik | Temuan |
|---|---|
| Sample rate sumber | 129 berkas 48 kHz, 72 berkas 44,1 kHz, 6 berkas 16 kHz |
| Kanal sumber | 147 berkas stereo, 60 berkas mono |
| Durasi | Mayoritas sekitar 30 detik |
| Rentang durasi kelas berisik | 18,039–48,170 detik |
| Rentang durasi kelas non-berisik | 29,510–38,496 detik |

Variasi format, sample rate, kanal, dan durasi menjadi alasan perlunya
standardisasi sebelum fitur dihitung.

## Duplikasi dan Konflik Label

Audit SHA-256 menemukan 184 hash unik dari 207 entri. Terdapat 18 kelompok
konten byte-identik yang melibatkan 41 entri: 17 kelompok berlabel sama dan
satu kelompok muncul pada dua label berbeda.

Konflik yang teridentifikasi adalah `24-034 berisik 1.mp3` dan
`24-034 non-berisik 1.mp3`. Kedua berkas identik, sehingga hash tidak dapat
menentukan label yang benar. Keduanya dikeluarkan sementara dari pemodelan.
Duplikasi di dalam label yang sama diwakili satu sampel agar konten yang
identik tidak mendapat bobot berlebih.

| Hasil pembersihan untuk pemodelan | Jumlah |
|---|---:|
| Berisik | 92 |
| Non-berisik | 91 |
| **Total sampel unik** | **183** |

## Kualitas dan Batas Interpretasi

Semua file berhasil diproses secara teknis dalam audit, tetapi keberhasilan
decoding tidak membuktikan bahwa labelnya benar. Label folder belum
diverifikasi manual satu per satu. Screening fitur atau prediksi model dapat
membantu memilih rekaman untuk ditinjau, tetapi bukan dasar yang cukup untuk
mengubah label otomatis.

Dataset berasal dari sumber kelas tertentu dan belum mewakili seluruh
perangkat, jarak mikrofon, ruangan, serta jenis suara lingkungan. Karena itu,
hasil evaluasi perlu dibatasi pada data dan pembagian yang digunakan.

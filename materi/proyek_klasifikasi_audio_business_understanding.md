# Business Understanding — Klasifikasi Audio

## Latar Belakang

Audio lingkungan memiliki perbedaan energi dan karakteristik spektral.
Memeriksa banyak rekaman satu per satu memerlukan waktu, sehingga proyek ini
menguji apakah fitur akustik dapat membantu membedakan audio yang diberi label
berisik dan non-berisik.

## Rumusan Masalah

Bagaimana membangun prototipe yang mengklasifikasikan audio lingkungan menjadi
**berisik** atau **non-berisik** menggunakan fitur akustik dan Random Forest?

## Tujuan

1. Memahami kelengkapan, format, durasi, dan kualitas label data audio.
2. Menyamakan representasi audio sebelum ekstraksi fitur.
3. Melatih dan mengevaluasi model dengan pemisahan data yang mengurangi
   kebocoran rekaman sejenis.
4. Menyajikan prediksi melalui prototipe aplikasi mikrofon langsung.

## Pengguna dan Keluaran

Pengguna utama adalah mahasiswa atau penguji yang mencoba demonstrasi
klasifikasi. Aplikasi menerima audio langsung dari mikrofon browser dan
menampilkan label serta skor model per kelas. Jendela audio default aplikasi
adalah 10 detik dan prediksi diperbarui secara berkala.

## Ruang Lingkup dan Batasan

- Label mengikuti folder dataset: `berisik` dan `non_berisik`.
- Sistem adalah prototipe klasifikasi, bukan alat ukur kebisingan tersertifikasi.
- Keluaran model bukan pengukuran desibel (dB) dan skornya bukan probabilitas
  yang telah dikalibrasi.
- Kebenaran semantik label perlu dikonfirmasi terhadap panduan dataset dan
  pemeriksaan audio; model tidak digunakan untuk mengganti label otomatis.
- Performa pada rekaman file tidak langsung mewakili performa stream mikrofon
  di semua perangkat dan kondisi ruangan.

## Kriteria Keberhasilan

Keberhasilan teknis dinilai dari pipeline yang dapat dijalankan, konsistensi
fitur antara training dan inferensi, evaluasi metrik tiap kelas, perbandingan
dengan baseline, serta tidak adanya kelompok sumber yang tumpang tindih antara
data train dan test. Penggunaan live tetap memerlukan pengujian tersendiri.

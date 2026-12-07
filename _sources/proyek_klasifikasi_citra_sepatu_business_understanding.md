# Business Understanding — Klasifikasi Kerapian Citra Sepatu

## Latar Belakang

Penataan sepatu yang konsisten dapat membantu kenyamanan dan efisiensi di area
display toko, gudang, atau proses pemeriksaan hasil laundry. Pengecekan manual
memerlukan perhatian pengamat dan hasilnya dapat berbeda antar-orang. Proyek
ini mengeksplorasi klasifikasi citra untuk membantu proses pemeriksaan
tersebut.

## Rumusan Masalah

Bagaimana membangun model yang membedakan citra susunan sepatu **Rapi** dan
**Tidak Rapi** menggunakan fitur visual dan Extra Trees Classifier?

## Tujuan dan Manfaat

1. Menyusun pipeline persiapan dan ekstraksi fitur citra yang konsisten.
2. Melatih serta mengevaluasi model klasifikasi biner dengan metrik per kelas.
3. Menyediakan prototipe dashboard yang dapat menerima gambar dari pengguna.
4. Menjelajahi penggunaan kamera untuk membantu pemantauan tanpa mengklaim
   bahwa sistem menggantikan pemeriksaan manusia.

## Definisi Tugas

| Elemen | Definisi |
|---|---|
| Jenis tugas | Klasifikasi citra biner terawasi |
| Masukan | Citra RGB yang menampilkan susunan sepatu |
| Target | `rapi` atau `berantakan` (ditampilkan sebagai Tidak Rapi) |
| Keluaran | Label prediksi dan skor model |
| Algoritma utama | Extra Trees Classifier |
| Metrik evaluasi | Accuracy, macro precision/recall/F1, dan ROC-AUC |

Dokumen perumusan masalah menetapkan target awal metrik klasifikasi setidaknya
80%. Nilai hasil eksperimen aktual dan batas interpretasinya dijelaskan pada
halaman [Proses, evaluasi, dan deployment](proyek_klasifikasi_citra_sepatu_proses.md).

## Ruang Lingkup dan Asumsi

Model mengklasifikasikan citra secara keseluruhan (*whole-image
classification*). Model tidak melokalisasi sepatu satu per satu dan tidak
menghasilkan bounding box. Asumsi proyek adalah sepatu terlihat cukup jelas
dalam foto; pencahayaan, sudut, jarak, latar, dan kondisi kamera dapat
memengaruhi prediksi.


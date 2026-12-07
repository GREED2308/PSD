# Proyek Sains Data (PSD)

Dokumentasi ini merangkum analisis data lingkungan dan beberapa proyek
klasifikasi. Materi disusun agar pembaca dapat menelusuri konteks, data,
proses analisis, hasil, dan implementasi pada tiap kajian.

## Kajian Utama

| Kajian | Ringkasan |
|---|---|
| Analisis polutan atmosfer | Eksplorasi parameter polutan, analisis deret waktu, dan clustering data. |
| Klasifikasi lahan | Klasifikasi lahan sawah dan non-sawah menggunakan citra Sentinel-2A. |

## Proyek Klasifikasi Tambahan

### Audio Berisik dan Non-berisik

Proyek ini menggunakan Librosa untuk menstandarkan audio dan mengekstrak
fitur akustik, lalu melatih Random Forest untuk klasifikasi dua kelas.
Dokumentasi mencakup audit dataset, preprocessing, evaluasi, dan prototipe
Streamlit yang menerima audio dari mikrofon browser.

- [Repositori PSD Audio Detect](https://github.com/GREED2308/PSD_Audio_detect)
- [Baca penjelasan proyek audio](proyek_klasifikasi_audio.md)

### Kerapian Citra Sepatu

Proyek ini mengklasifikasikan susunan sepatu sebagai **Rapi** atau
**Tidak Rapi** menggunakan fitur citra dan Extra Trees Classifier. Aplikasi
Streamlit mendukung unggahan gambar, kamera, dan deployment lokal dengan
Docker.

- [Repositori Clasifikasi Image](https://github.com/Deocandra/Clasifikasi_image)
- [Baca penjelasan proyek citra sepatu](proyek_klasifikasi_citra_sepatu.md)

## Navigasi Materi

Gunakan daftar isi berikut atau navigasi di sisi halaman untuk membuka bab:

```{tableofcontents}
```

## Biodata Diri

| Keterangan | Detail |
|---|---|
| Nama Lengkap | Verdi Setyawan Ardiansyah Putra |
| NIM | 240411100100 |
| Kelas | PROYEK SAINS DATA A |
| Email | setiawanferdi622@gmail.com |
| Program Studi | Teknik Informatika |

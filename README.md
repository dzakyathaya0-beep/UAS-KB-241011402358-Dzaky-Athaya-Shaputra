# DASHealth

Sistem pakar diagnosa penyakit diabetes berdasarkan gejala, menggunakan metode **Certainty Factor (CF)**.

Proyek [isi jenis tugas, misalnya UAS Kecerdasan Buatan], [nama kampus], [fakultas].

- Penulis: [Nama Lengkap] (NIM [NIM]), [Program Studi]
- Dosen pengampu: [Nama Dosen]
- Aplikasi: [file:///C:/Semester%205/Kecerdasan%20Buatan/DASHealth.html](https://github.com/dzakyathaya0-beep/UAS-KB-241011402358-Dzaky-Athaya-Shaputra/issues/1)

## Fitur

- Login dengan dua peran (Pasien dan Admin).
- Formulir konsultasi dengan 10 gejala; tiap gejala dinilai dengan 6 tingkat keyakinan.
- 3 hasil diagnosa: Diabetes Tipe 1, Diabetes Tipe 2, dan Prediabetes.
- Keluaran: diagnosa dengan nilai CF tertinggi beserta persentase keyakinannya.
- Dashboard statistik: jumlah gejala, jenis diagnosa, dan riwayat konsultasi.
- Grafik doughnut (kategori keyakinan) dan grafik garis (tren persentase diagnosa).
- Riwayat konsultasi tersimpan di browser.
- Mode gelap (dark mode) yang tersimpan antar sesi.
- Informasi edukasi: tentang diabetes dan pencegahannya.

## Dependensi

| Komponen | Keterangan |
|---|---|
| Browser | Chrome, Edge, Firefox, atau Safari versi terbaru (mendukung JavaScript ES6, CSS variables, dan LocalStorage) |
| Chart.js | Dimuat lewat CDN (jsDelivr). Dibutuhkan untuk grafik; tanpa internet, grafik tidak tampil |
| Library atau framework lain | Tidak ada. HTML, CSS, dan JavaScript murni |
| Font | Segoe UI dengan cadangan font bawaan sistem (sans-serif) |
| Server, database, atau API | Tidak diperlukan. Seluruh proses berjalan di browser |

## Cara menjalankan

Tidak perlu instalasi.

1. Unduh atau clone repository ini.
2. Buka berkas `index.html` di browser.
3. Masuk memakai akun demo di bawah ini.

Atau buka langsung versi online pada tautan di atas.

| Peran | Username | Password |
|---|---|---|
| Admin | `admin` | `admin123` |
| Pasien | `pasien` | `123` |

## Cara kerja

1. Pengguna memilih tingkat keyakinan untuk setiap gejala.
2. Untuk tiap penyakit, sistem menghitung CF gejala: `CF = CF user x CF pakar`. Gejala yang dipilih "Tidak" (nilai 0) diabaikan.
3. CF dari beberapa gejala digabung dengan rumus: `CF gabungan = CF lama + CF baru x (1 - CF lama)`.
4. Penyakit diurutkan berdasarkan CF gabungan, lalu yang tertinggi ditampilkan sebagai hasil. Persentase = CF gabungan x 100.
5. Hasil disimpan ke riwayat (LocalStorage) dan grafik diperbarui.

Fungsi utamanya adalah `prosesDiagnosa()` pada `index.html`.

### Nilai keyakinan pengguna

| Pilihan | Nilai CF user |
|---|---|
| Tidak | 0 |
| Tidak Tahu | 0,2 |
| Sedikit Yakin | 0,4 |
| Cukup Yakin | 0,6 |
| Yakin | 0,8 |
| Sangat Yakin | 1 |

### Kategori keyakinan pada grafik doughnut

| Persentase | Kategori |
|---|---|
| 80% ke atas | Tinggi |
| 60% sampai di bawah 80% | Sedang |
| Di bawah 60% | Rendah |

### Basis pengetahuan (ringkasan)

Data gejala:

| Kode | Gejala |
|---|---|
| G01 | Sering Haus |
| G02 | Sering Buang Air Kecil |
| G03 | Berat Badan Menurun |
| G04 | Mudah Lelah |
| G05 | Penglihatan Kabur |
| G06 | Luka Sulit Sembuh |
| G07 | Kesemutan |
| G08 | Sering Lapar |
| G09 | Kulit Gatal |
| G10 | Riwayat Diabetes Keluarga |

Aturan dan bobot CF pakar:

| Penyakit | Gejala (CF pakar) |
|---|---|
| Diabetes Tipe 1 | G01 (0,8), G02 (0,9), G03 (0,8), G08 (0,7) |
| Diabetes Tipe 2 | G01 (0,8), G02 (0,8), G04 (0,7), G05 (0,8), G10 (0,9) |
| Prediabetes | G01 (0,5), G04 (0,6), G09 (0,4) |

## Contoh masukan dan hasil

Gejala yang tidak disebut dianggap "Tidak".

| No | Masukan | Hasil |
|---|---|---|
| 1 | G01 Yakin, G02 Yakin, G03 Sangat Yakin, G08 Cukup Yakin | Diabetes Tipe 1, 98,83% |
| 2 | G01 Yakin, G02 Yakin, G04 Cukup Yakin, G05 Yakin, G10 Sangat Yakin | Diabetes Tipe 2, 99,73% |
| 3 | G01 Sedikit Yakin, G04 Sedikit Yakin, G09 Sangat Yakin | Prediabetes, 63,52% |
| 4 | Hanya G10 Sangat Yakin | Diabetes Tipe 2, 90,00% |
| 5 | Semua gejala "Tidak" | Diabetes Tipe 1, 0,00% (lihat keterbatasan) |

Data gejala dan aturan ada di bagian `<script>` pada `index.html` (konstanta `gejala` dan `penyakit`).

## Struktur berkas

```
index.html   Aplikasi lengkap (HTML, CSS, JavaScript)
README.md    Dokumentasi ini
```

## Keterbatasan

- Login hanya simulasi: username dan password tertulis di kode, tidak aman untuk produksi.
- Riwayat disimpan di LocalStorage, sehingga tidak dibagi antar perangkat atau pengguna, dan tidak dipisah per akun.
- Gejala G06 (Luka Sulit Sembuh) dan G07 (Kesemutan) belum dipakai pada aturan penyakit mana pun.
- Jika semua gejala diisi "Tidak", sistem tetap menampilkan hasil (Diabetes Tipe 1 dengan 0%), belum ada pesan khusus.
- Satu gejala dengan bobot tinggi sudah dapat menghasilkan persentase besar (contoh no. 4).
- Basis pengetahuan dan bobot CF belum divalidasi oleh pakar medis.
- Prototipe untuk edukasi, bukan pengganti pemeriksaan dokter.

## Referensi

- [Isi referensi jurnal atau buku yang Anda gunakan untuk metode Certainty Factor dan gejala diabetes.]

## Penggunaan AI generatif

[Isi sesuai kenyataan, misalnya: Claude (Anthropic) digunakan sebagai alat bantu untuk menyusun README. Seluruh kode telah dibaca dan dapat dijelaskan oleh penulis.]

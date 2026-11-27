# KALCER — Kalkulator Ceria

![Banner KALCER](og-image.jpg)

Website edukasi status gizi untuk remaja. Pengguna memasukkan berat badan, tinggi badan, tanggal lahir, dan jenis kelamin, lalu mendapat nilai IMT, Z-score, dan kategori status gizi berdasarkan tabel referensi WHO 2007 — dilengkapi cerita gizi, video edukasi, kuis, dan tips.

**Live:** [kalcer.owebku.site](https://kalcer.owebku.site)

## Fitur

- **Cek Gizi** — kalkulator IMT dan Z-score (metode LMS) dari tabel BMI-for-age WHO 2007 untuk usia 5–19 tahun, dengan gauge hasil dan kategori status gizi.
- **Belajar** — cerita gizi bergambar dan video edukasi 62 detik.
- **Tips dan Kuis** — panduan praktis gizi remaja serta kuis 6 soal dengan tampilan skor akhir.

## Arsitektur

Seluruh aplikasi hidup dalam **satu file `index.html`** (±3,4 MB): HTML, CSS, JavaScript, tabel data WHO, gambar, dan video semuanya tertanam langsung di dalam file. Tidak ada dependensi, tidak ada build step, dan aplikasi tetap berjalan penuh saat offline.

`server.cjs` adalah server statis Node.js tanpa dependensi untuk deployment. Server ini menyajikan `index.html` di `/` dan satu rute khusus `/og-image.jpg`, karena pratinjau WhatsApp dan media sosial tidak bisa membaca gambar yang tertanam sebagai data URI di dalam HTML.

## Menjalankan

Buka `index.html` langsung di browser, atau jalankan servernya:

```bash
node server.cjs
# http://localhost:3124 (atau PORT dari environment)
```

## Catatan data

Kategori status gizi dihitung dari parameter LMS tabel BMI-for-age WHO 2007 (usia 5–19 tahun). Usia di luar rentang tabel tidak dipaksakan menghasilkan nilai — pengguna diarahkan untuk memeriksa ulang data yang dimasukkan.

# MedCoach Indonesia — Landing Page

Website resmi informasi kelas bimbingan, kelas tambahan, tryout BTKV, dan cek kesiapan persiapan PPDS dari **MedCoach Indonesia** (*From Doctor to Specialist*).

Live site: [https://medcoachid.github.io](https://medcoachid.github.io)

## Fitur Utama

- **Nametag Interaktif:** Calon peserta dapat mengetik nama dan memilih prodi incaran langsung di bagian hero.
- **Tahap & Countdown Otomatis:** Harga, badge tahap pendaftaran, hitung mundur, banner pengumuman, dan timeline berubah otomatis mengikuti tanggal (WIB).
- **Kartu Prodi Unggulan & Passing Rate:** Menampilkan statistik kelulusan peserta aktif untuk prodi unggulan (Sp.BS, Sp.B.P.R.E, Sp.BTKV).
- **Katalog Filter & Pop-up Detail:** Mencakup bimbingan batch, kelas tambahan (Wawancara & Journal Reading PPDS), tryout BTKV (Pretest, Midtest, Posttest), dan slot talkshow/freeclass.
- **Daftar & Pencarian Prodi:** 16 program studi dengan status otomatis (`buka`, `waiting`, `tanya`, `tutup`).
- **Cek Kesiapan PPDS Mandiri:** Checklist berkas, ujian tulis, dan wawancara dengan urutan prioritas serta tombol kirim hasil langsung ke WhatsApp admin.
- **Cerita Alumni & FAQ:** Kumpulan testimoni alumni yang bisa diperluas (*Baca selengkapnya*) dan pertanyaan umum.

## Struktur File

```text
medcoachid.github.io/
├── index.html      # Seluruh konten, konfigurasi DATA, tampilan, logo & favicon (base64)
├── README.md       # Dokumentasi repository
└── (opsional)      # File poster 4:5 (.jpg / .png) jika mengganti sampul otomatis
```

## Konfigurasi Aktif Saat Ini

- **Batch:** Batch 6 (kelas mulai awal Februari 2027)
- **Harga normal:** Rp4.750.000 per prodi
- **Tahap pendaftaran:**
  - Early Bird: 22–31 Desember 2026 (Rp4.500.000)
  - Regular: 1–25 Januari 2027 (Rp4.750.000)
  - Late: 25–30 Januari 2027 (Rp4.750.000)
- **Kelas tambahan:** Kelas Wawancara PPDS (Rp2.000.000–Rp2.500.000) & Kelas Journal Reading PPDS (Rp2.000.000)
- **Tryout BTKV:** Pretest (40 soal), Midtest (50 soal), Posttest (70 soal) — harga & link soal lewat admin

## Cara Memperbarui Konten

Seluruh teks yang rutin berubah berada di **satu blok** `const DATA = { ... }` di bagian atas `index.html` (ditandai komentar `EDIT DI SINI` hingga `BATAS EDIT`).

1. Buka `index.html` di GitHub, lalu klik ikon pensil (**Edit this file**).
2. Ubah nilai yang dibutuhkan tanpa menghapus tanda petik (`""`) atau koma (`,`):
   - **Format tanggal:** `"TAHUN-BULAN-TANGGAL"` (contoh: `"2027-01-26"`).
   - **Format harga:** angka saja tanpa titik/Rp (contoh: `4500000`).
   - **Status prodi:** isi salah satu dari `"buka"`, `"waiting"`, `"tanya"`, atau `"tutup"`.
   - **Link pendaftaran:** isi `linkDaftar` jika sudah ada formulir; jika dikosongkan, tombol *Daftar* otomatis mengarah ke WhatsApp.
   - **Menambah acara / mentor / testimoni:** salin satu blok `{ ... }`, beri koma di antaranya, lalu hapus tanda `//` jika berasal dari contoh yang dikomentari.
3. Klik **Commit changes** dan tunggu ±1–2 menit agar perubahan tayang di GitHub Pages.

### Menambahkan Poster Desain (4:5)

1. Klik **Add file** → **Upload files**, lalu unggah gambar rasio `4:5` (misalnya `batch6.jpg`) sejajar dengan `index.html`.
2. Tulis nama file yang sama persis (peka huruf besar-kecil) pada kolom `poster:` di bagian `DATA`, contoh: `poster: "batch6.jpg"`.
3. Jika dikosongkan (`""`), website otomatis menampilkan sampul bawaan.

## Catatan Keamanan

Repository ini bersifat **Public** agar dapat tayang di GitHub Pages gratis. **Jangan pernah menaruh link soal tryout berbayar, data pribadi sensitif, atau dokumen internal** di dalam `index.html` maupun file lain di repository ini.

## Kontak Resmi

- **WhatsApp Admin:** [+62 819-4608-2022](https://wa.me/6281946082022)
- **Instagram:** [@medcoach.id](https://instagram.com/medcoach.id)
- **TikTok:** [@medcoach.indonesia](https://tiktok.com/@medcoach.indonesia)

---

*Program bimbingan belajar persiapan PPDS. Hasil seleksi ditentukan oleh masing-masing institusi pendidikan.*
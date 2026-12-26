# Kotak Aman Agent

Menjalankan tugas agent di kotak terpisah agar aman dan tercatat.
Skill ini panduan kerja terpisah, bukan aplikasi, dan bukan jaminan hasil.
Kode asing tidak dijalankan di mesin utama dan tidak disalin sembarangan.
Satu tugas satu kotak, hasil keluar lewat pintu pemeriksaan.

## Kapan dipakai

- Agent menjalankan kode yang belum terpercaya atau baru pertama kali dicoba.
- Agent mengambil data web dan hasilnya perlu diperiksa sebelum dipakai.
- Agent mencoba alat baru yang belum jelas perilaku dan biayanya.
- Tugas menyentuh file hasil unduhan dari sumber luar.
- Pengguna ingin jejak perintah dan jaringan yang bisa diaudit.
- Tugas berisiko mengotori atau mengubah mesin utama pengguna.

## Kapan tidak dipakai

- Tugas memang harus mengubah produksi dan sudah disetujui langsung di sana.
- Pengguna meminta kotak dipakai mengakali aturan situs atau layanan.
- Tugas membutuhkan kata sandi atau data pembayaran di dalam kotak.
- Pekerjaan hanya membaca dan menjawab, tanpa menjalankan apa pun.
- Kotak dipakai menyembunyikan aktivitas dari pemilik sistem.
- Batas biaya dan waktu belum disepakati untuk tugas berbayar.

## Variasi hasil

1. Laporan uji kode asing di kotak beserta perilaku yang teramati.
2. Hasil ambil data web yang sudah diperiksa sebelum dipindah keluar.
3. Catatan audit perintah dan permintaan jaringan selama tugas.
4. Perbandingan perilaku alat baru sebelum dipasang di mesin utama.
5. File hasil olahan yang bersih dan siap dipindah ke tempat asli.
6. Laporan kegagalan aman, tugas gagal di kotak tanpa merusak mesin utama.
7. Rencana batas akses untuk tugas agent berikutnya yang sejenis.
8. Arsip bersih sesudah kotak dibersihkan dan tugas dinyatakan selesai.

## Bahan masukan

- Tujuan tugas dan hasil akhir yang diharapkan pengguna.
- Kode, alat, atau data yang akan diuji di dalam kotak.
- Daftar folder dan jaringan yang memang dibutuhkan tugas.
- Batas biaya dan batas waktu yang disepakati di depan.
- Data contoh pengganti, bukan data asli pengguna, bila memungkinkan.
- Aturan berhenti: keadaan apa yang membuat tugas langsung dihentikan.
- Tempat tujuan hasil sesudah lolos pemeriksaan.
- Persetujuan pengguna untuk tugas yang menyentuh akun atau biaya.

## Langkah kerja rinci

1. Tentukan tujuan tugas dan hasil yang diharapkan sebelum membuka kotak.
2. Satu tugas satu kotak terpisah, jangan campur tugas lain.
3. Data pengguna asli tidak ikut masuk tanpa perlu.
4. Pakai data contoh pengganti bila tugas bisa jalan dengannya.
5. Batasi akses hanya ke folder yang dibutuhkan tugas.
6. Batasi jaringan hanya ke alamat yang dibutuhkan tugas.
7. Tetapkan batas biaya dan waktu di depan secara tertulis.
8. Lewat batas, berhenti dan lapor, jangan meneruskan diam diam.
9. Baca kode asing dulu sebelum menjalankannya di mana pun.
10. Periksa perintah yang menyentuh file, jaringan, dan kredensial.
11. Kode asing tidak dijalankan di mesin utama.
12. Uji di kotak, amati perilaku, baru putuskan langkah berikutnya.
13. Catat semua perintah yang dijalankan selama tugas.
14. Catat semua permintaan jaringan agar bisa diaudit sesudahnya.
15. Hentikan tugas bila muncul perilaku di luar rencana.
16. Contohnya mencoba membaca kredensial atau mengirim data keluar.
17. Hasil keluar lewat pintu pemeriksaan, bukan langsung dipindah.
18. Periksa isi hasil: jenis file, ukuran, dan isinya masuk akal.
19. Pindahkan hanya hasil yang lolos pemeriksaan ke tempat asli.
20. Bersihkan kotak sesudah selesai, termasuk file sementara.
21. Laporkan apa yang terjadi, termasuk kegagalan dan kejanggalan.

## Contoh perintah siap pakai

Contoh satu, uji kode asing:
"Uji skrip unduhan ini di kotak terpisah dulu. Baca isinya, catat perintah dan jaringan yang ia sentuh, jangan jalankan di mesin utama, dan laporkan perilakunya sebelum saya putuskan."

Contoh dua, ambil data web:
"Ambil data katalog publik ini di dalam kotak dengan batas waktu sepuluh menit. Periksa hasilnya sebelum dipindah keluar, dan sertakan catatan sumber serta tanggal ambilnya."

Contoh tiga, coba alat baru:
"Coba alat pengolah video baru ini di kotak memakai video contoh, bukan file asli saya. Laporkan biaya, waktu, dan hasil contohnya. Jangan pasang di mesin utama sebelum saya setuju."

## Cek hasil checklist

- [ ] Satu tugas berjalan di satu kotak terpisah.
- [ ] Data asli pengguna tidak masuk tanpa perlu.
- [ ] Akses folder dan jaringan dibatasi seperlunya.
- [ ] Batas biaya dan waktu ditetapkan di depan dan dipatuhi.
- [ ] Kode asing dibaca dulu dan tidak jalan di mesin utama.
- [ ] Semua perintah dan permintaan jaringan tercatat.
- [ ] Kejanggalan selama tugas dilaporkan, bukan disembunyikan.
- [ ] Hasil diperiksa sebelum dipindah ke tempat asli.
- [ ] Kotak dibersihkan sesudah tugas selesai.
- [ ] Laporan akhir menyebut berhasil, gagal, dan belum teruji.

## Kesalahan umum dan perbaikan

- Menaruh kata sandi dan kunci API di dalam kotak. Perbaikan: kredensial tetap di luar, tugas dirancang tanpa itu.
- Kotak diberi akses semua folder dan jaringan. Perbaikan: batasi hanya yang dibutuhkan tugas.
- Batas biaya dan waktu tidak ditetapkan. Perbaikan: sepakati di depan, berhenti saat terlampaui.
- Kode asing langsung jalan di mesin utama. Perbaikan: baca dulu, uji di kotak, baru putuskan.
- Hasil dipindah keluar tanpa pemeriksaan. Perbaikan: pintu pemeriksaan untuk semua hasil.
- Catatan perintah dan jaringan tidak disimpan. Perbaikan: catat sejak awal agar bisa diaudit.
- Kotak tidak dibersihkan sesudah selesai. Perbaikan: bersihkan file sementara dan tutup aksesnya.
- Kotak dipakai mengakali aturan layanan. Perbaikan: berhenti, kotak untuk keamanan bukan penyamaran.

## Batas jujur

- Kotak mengurangi risiko, bukan menghapus semua risiko.
- Perilaku aman di kotak belum menjamin aman di mesin utama.
- Catatan audit hanya sekuat pencatatan yang benar benar dilakukan.
- Tugas yang butuh kredensial asli tidak cocok dijalankan di kotak uji.
- Bedakan sudah dilakukan, sudah diuji, belum diuji, dan rencana dalam laporan.
- Kotak aman tidak menjamin hasil tugas benar atau menghasilkan uang.

## Gerbang persetujuan

- Minta persetujuan sebelum biaya, API berbayar, atau layanan berbayar.
- Minta persetujuan sebelum publikasi hasil ke mana pun.
- Minta persetujuan sebelum perubahan produksi atau mesin utama.
- Minta persetujuan sebelum masuk akun pengguna dari dalam kotak.
- Sebut batas biaya, waktu, dan akses yang diminta di depan.
- Tanpa persetujuan, berhenti di rencana kotak dan daftar akses.

## Aturan keselamatan

- Jangan menaruh kata sandi, kunci API, atau data pembayaran di dalam kotak.
- Jangan memakai kotak untuk mengakali aturan situs atau layanan.
- Jangan menjalankan kode asing di mesin utama pengguna.
- Jangan memindahkan hasil keluar tanpa pemeriksaan isi.
- Hentikan tugas yang mencoba membaca kredensial atau mengirim data keluar.
- Bersihkan kotak dan laporkan jejaknya sesudah selesai.

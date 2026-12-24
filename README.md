# Kotoba Memory

Aplikasi hafalan kotoba bahasa Jepang. Jalan offline, tanpa akun, semua data tersimpan di HP.
Kamu menempel daftar kotoba sendiri, lalu app mengatur jadwal ulangnya.

## Tampilan

| Layar awal | Menu belajar | Kenali 5 kata | Jawaban |
|---|---|---|---|
| <img src="screenshots/layar-awal.jpg" width="200"> | <img src="screenshots/menu-belajar.jpg" width="200"> | <img src="screenshots/kenali-kata.jpg" width="200"> | <img src="screenshots/jawaban.jpg" width="200"> |

Catatan: kata di tangkapan layar hanyalah contoh.

## Fitur utama
- **Paket 5 kata baru**: kenali 5 kata, lalu dites berulang sampai kamu menekan "Aku hafal". Target kata baru per hari bisa diatur (mis. 50).
- **Atur per bab**: kata diambil urut per bab. Hari terakhir sebuah bab jadi pas (mis. bab 77 kata = 50 + 27).
- **Review otomatis**: tiap kata yang dipelajari masuk jadwal ulang (besok, beberapa hari lagi, dst).
- **Kata sulit**: ditandai manual atau terdeteksi (sering lupa), bisa dibagi grup, Mode Fokus, dan Review kebut untuk semua kata yang sudah kuat.
- **Petunjuk dan tebak ketik**: bantu mengingat tanpa langsung membuka jawaban.
- **Catatan jembatan keledai**, statistik, kuis, backup dan pulihkan.

## Cara membuat APK (dari HP)
1. Repo berisi: `index.html`, `package.json`, `capacitor.config.json`, `icon-only.png`, `icon-foreground.png`, `icon-background.png`, `splash.png`, `splash-dark.png`, `.gitignore`, `README.md`, folder `screenshots`, dan `.github/workflows/main.yml`.
2. Nama berkas HTML harus tepat `index.html`.
3. Buka tab **Actions**, tunggu hijau (sekitar 5-8 menit), lalu unduh `KotobaMemory-apk` dari Artifacts.

## Backup dan pindah data
Backup berisi semua: kotoba, bab, jadwal ulang, riwayat jawaban (hari beruntun), kata sulit, catatan, dan setelan.
Setelan, Cadangan Data, Buat backup, Salin atau Bagikan. Untuk memulihkan: tempel atau pilih berkas, tekan Baca backup ini, lalu pilih **Gabungkan** (tidak menghapus apa pun, cocok kalau kamu belajar di dua app) atau Timpa semua.

## Batasan
- Skor kata dan pemeriksa jawaban ketik adalah perkiraan, bukan jaminan (skor maksimal 95).
- Arti dan bacaan berasal dari daftar yang kamu tempel sendiri.
- APK debug untuk pemakaian pribadi.

## Versi 8: Program 7 hari (statistik diperbaiki)
- "Minggu ini" sekarang minggu kalender (Senin sampai Minggu), bukan 7 hari terakhir. Hari dihitung otomatis dari jawabanmu.
- Ada kotak 7 hari: ✓ belajar, ○ hari ini belum, – libur, redup = belum datang. Tidak ada yang kosong.
- Minggu baru mulai sendiri setelah hari ke-7. Ada tabel 6 minggu terakhir.
- Kartu "Program 7 hari" di Beranda.
- Pengaturan: pilih minggu mulai Senin atau Minggu.
- Tombol "Salin ringkasan statistik" (pendek, tanggal dan jumlah jawaban per hari).
- Riwayat jawaban ganda dibersihkan otomatis.

## v9 (24 Des 2026)
- Hafal, kuat, dan dipelajari memakai satu hitungan di Beranda, Statistik, dan Peta bab. Hafal = skor 90+, kuat = skor 70+. Ringkasan punya tabel rincian per bab.
- Setelan > Cadangan Data: Backup bertahap (dikompres, dibagi bagian), Salin diagnosa, Cek kesehatan data, Backup otomatis di HP.
- Backup otomatis harian disimpan terpisah (IndexedDB), maksimal 10 salinan.
- Peringatan kalau jumlah kartu tiba-tiba turun.
- Paket 3000 kotoba ikut dibundel supaya terpasang juga di APK.

## Update tanpa kehilangan data
File debug.keystore di repo dipakai tiap build, jadi tanda tangan APK selalu sama. Update berikutnya dari repo ini bisa dipasang di atas app yang sudah ada tanpa menghapus data. Pemasangan pertama di atas app lama dari repo lain tetap bisa ditolak Android (tanda tangan beda). Kalau ditolak, jangan uninstall app lama.

## v9.1 (25 Des 2026)
- Patokan hafal bawaan jadi 80 (bisa pilih 80 atau 90 di Statistik > Ringkasan). Kuat tetap 70.
- Rincian per bab, Peta bab, dan Statistik > Bab dikelompokkan per 10 bab, kelompok yang sedang dikerjakan terbuka.
- Panel Simpan dan pulihkan data ditulis ulang dengan langkah A, B, C.

## v9.2 (25 Des 2026)
- Setelan > Simpan dan pulihkan data > C: tombol "Data perkiraan (darurat)". Isinya perkiraan dari foto statistik 24 Des 2026 (868 kata Bab 1-10, 581 hafal, 811 kuat, 58 hari belajar, 22.542 review, hari beruntun 18). Ini BUKAN data asli. Mode aman hanya mengisi yang kosong. Salinan pengaman dibuat dulu.

## v9.3 (25 Des 2026)
- Patokan hafal bawaan jadi 70 (sama dengan "kuat" di Peta bab). Pilihan 70, 80, atau 90 di Statistik > Ringkasan.

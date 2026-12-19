# PJOK Guru SMA/SMK – proyek APK

Isi: folder `www` (aplikasi), konfigurasi Capacitor, ikon logo PJOK SMA/SMK, dan workflow GitHub Actions.

## Cara membuat APK lewat GitHub (tanpa Android Studio)
1. Buat repositori baru di GitHub (boleh privat).
2. Unggah **seluruh isi** folder ini (termasuk folder `.github`, `www`, `assets`) ke cabang `main`.
3. Buka tab **Actions** → pilih **Build APK PJOK Guru SMA/SMK** → **Run workflow**. (Workflow juga jalan otomatis setiap ada push.)
4. Tunggu sekitar 5–10 menit. Setelah hijau, buka run tersebut dan unduh artefak **PJOK-Guru-SMA-apk** (berisi `app-debug.apk`).
5. Pasang `app-debug.apk` di HP (izinkan "pasang dari sumber tidak dikenal").

## Catatan
- `appId` ada di `capacitor.config.json` (`id.mhrnki.pjoksma`); sengaja berbeda dari aplikasi SMP dan SD.
- APK bertanda tangan debug, cukup untuk dipasang langsung. Untuk Play Store diperlukan APK/AAB rilis bertanda tangan sendiri.
- Memperbarui isi aplikasi: ganti file di `www`, push ulang, jalankan workflow lagi.

## Fitur pengingat
Menu "Jadwal & Pengingat": input kelas, hari, dan jam ke-; beranda menampilkan jadwal hari ini dan pengingat sebelum mengajar. Notifikasi HP memakai plugin @capacitor/local-notifications (aktifkan lewat tombol di menu tersebut pada APK).

## Isi v1.0
- Bahan: *MASTER ENSIKLOPEDIA PJOK SMA/SMK X–XII dengan Bagian III* (327 bab: rancangan induk, CP–TP–ATP–Prota–Promes, dan ensiklopedia materi III.1–III.16).
- Kelas X (Fase E), XI dan XII (Fase F): 13 / 12 / 12 unit materi dengan TP operasional, ATP per elemen, Prota, Promes mingguan,.
- Generator modul ajar (otomatis atau manual), LKPD rinci dengan galeri gambar, jurnal dengan referensi isian; modul ajar pembelajaran mendalam dengan 12 model skenario dan 15 paket materi tingkat SMA/SMK; LKPD; presensi; nilai; jurnal; KKG/MGMP; peran tambahan; pustaka olahraga; ekspor PDF/Word/Excel.
- Prota/Promes memakai asumsi 18 minggu efektif per semester dan JP per minggu yang dapat diubah di halaman Prota & Prosem.

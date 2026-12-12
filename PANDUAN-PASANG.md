# SWM Production App — Pasang paket "aman bertahun-tahun"

Panduan lengkap: https://claude.ai/artifact/A9uUiR7kajwqUZrpNFfAwX

## Urutan pasang (sekali saja)
1. Apps Script: ganti seluruh isi **Code.gs** dengan file baru → Simpan.
2. Pilih fungsi **cekIzinDrive** → Run → izinkan akses.
3. Pilih fungsi **pasangSemuaJadwal** → Run (cadangan jam 01.00, cek arsip jam 02.00, laporan mesin tiap 15 menit).
4. Deploy → Manage deployments → Edit → Version: **New version** → Deploy (link /exec tetap sama).
5. Upload ke GitHub: index.html, 404.html, operator.html, backoffice.html, gudang.html, shim.js, sw.js.
   **Jangan timpa config.js.**
6. Tutup & buka lagi aplikasi di HP/tablet.
7. Backoffice (Admin Sistem) → ADMINISTRASI → **Kesehatan Sistem**: pastikan "Semua sehat", klik "Cadangkan sekarang" sekali.

## Yang baru
- Cadangan harian otomatis ke Drive "SWM Backup" (30 terakhir).
- Sinkron ringan: perangkat hanya mengambil data yang berubah.
- Arsip bulanan otomatis: data > 3 bulan ke "SWM Arsip Data <tahun>". Stok tetap sama (baris "Saldo awal (arsip)").
- Laporan periode lama: klik "Muat arsip".
- Halaman Kesehatan Sistem.

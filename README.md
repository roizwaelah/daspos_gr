# DasPos — Aplikasi Point of Sale Android

Aplikasi kasir (Point of Sale) untuk Android: pencatatan penjualan, manajemen
produk & stok, pelanggan, piutang/tempo, laporan, dan modul shift — dengan
sinkronisasi cloud Supabase dan dukungan printer thermal ESC/POS
(Bluetooth / LAN / USB OTG).

## Fitur Utama

- **Kasir / POS** — transaksi cepat, multi-satuan & harga tier, diskon,
  pembayaran Tunai / QRIS / Transfer / Tempo
- **Produk** — kategori, satuan kemasan, harga grosir, foto produk,
  peringatan stok menipis
- **Stok/Gudang** — mutasi stok otomatis dari transaksi + penyesuaian manual
- **Pelanggan** — segmentasi retail/grosir, syarat untuk pembayaran tempo
- **Piutang** — daftar tempo, pencatatan pembayaran, jatuh tempo
- **Laporan** — penjualan, stok, laba rugi; filter metode bayar, pelanggan, shift
- **Shift** — buka/tutup shift dengan modal kas, laporan closing struk
- **Modul toggle** — aktif/nonaktifkan fitur (Shift, Piutang, Multi&Tier,
  Kategori, Pelanggan) per perangkat
- **Sinkronisasi** — offline-first Room DB + sync delta ke Supabase,
  migrasi antar project
- **Printer** — struk ESC/POS 58/80mm via Bluetooth, LAN (9100), atau USB OTG;
  cash drawer via RJ11
- **RBAC** — role Owner/Kasir dengan pembatasan akses
- **In-app updater** — cek & install update langsung dari GitHub Releases

## Instalasi

Unduh APK dari [Releases](https://github.com/roizwaelah/daspos_gr/releases)
→ tap file APK → izinkan "install from unknown sources" → install.

> **Catatan signature**: sejak v1.1.0 APK ditandatangani release key.
> Versi debug lama (v1.0.x) harus di-uninstall dulu sebelum install rilis
> (signature berbeda → data lokal tidak terbawa).

## Update Aplikasi

Aplikasi mengecek update otomatis saat Dashboard dibuka, dan manual lewat
**Pengaturan → Tentang → Cek Update Aplikasi**. Proses: unduh APK dari
release → konfirmasi installer Android → data tetap aman.

Panduan rilis versi baru untuk developer: [`docs/PANDUAN_RELEASE.md`](docs/PANDUAN_RELEASE.md)
di repository source.

## Repo terkait

- Source code: `roizwaelah/daspos_rw` (private)
- Update manifest: [`latest.json`](latest.json) di branch `main`

## Lisensi

[GPL-3.0](LICENSE) — bebas digunakan, dimodifikasi, dan didistribusikan
selama source code tetap tersedia.

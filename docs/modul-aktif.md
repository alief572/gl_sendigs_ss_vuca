# Upgrade PHP 8.5.12 dan Katalog Modul Aktif (gl_sendigs_ss_vuca)

Framework tetap CodeIgniter 3.1.13; folder `system/` tidak diubah.

## Modul aktif

Sumber: `dk_menu` + `dk_menu_akses` di `db_sendigs_ss_vuca` (dibaca read-only, 2026-12-03).
Aktif = menu dan induknya `tampil='Y'`, serta ada akses `r='Y'`.

| Modul | Menu (URL) |
|---|---|
| Dashboard, Pilih Cabang | `dashboard`, `login/bekasi`, `login/pemalang` |
| Master | `Gl_laporan/master_coa`, `Gl_laporan/master_cabang`, `Gl_laporan/saldoawal`, `master/jurnal_header` |
| Jurnal | `jurnal/dana_keluar`, `jurnal/dana_masuk`, `jurnal/jvcost`, `jurnal/list_jv`, `Multi_bum`, `Multi_buk` |
| Posting | `posting_new` |
| Laporan Keuangan | `report/{jurnal,labarugi,neraca,ledger,trial_balance,query_jurnal}`, `latihan/Trend_Account`, `latihan/list_ledger_control`, `Ledger_in_query/list_liq3` |
| Kartu Hutang | `kartu_hutang/`: kartu, rekap, umur, rekap umur |
| Kartu Piutang | `kartu_piutang/`: kartu, rekap, umur, rekap umur, detail invoice |
| Konsolidasi | `report/konsolidasi_{neraca,labarugi,trial_balance}` |
| Tutup Buku | `report/tutup_bulan`, `report/tutup_tahun`, `report/refresh_periode` |
| Utility | `latihan/JV`, `latihan/no_buk_setup`, `latihan/no_bum_setup`, `Gl_laporan/repleace_coa` |
| Setup | `setup/setup_menu`, `setup/setup_akses`, `setup/user_login` |

Menu lain (Proses Marketing, Invoicing, Request, Komisi, In/Out Barang, Approval) nonaktif dan tidak ikut di-upgrade.
File dari modul nonaktif yang masih dipanggil halaman aktif (mis. `order_model`, `invoice_model`, `Model_latihan2`) ikut dites.

## Perubahan

Sebagian besar di-port dari `gl_sendigs_ss_sustain` commit `a5977b2`.

| Perubahan | Alasan |
|---|---|
| `docker/Dockerfile`: `php:8.5.12-apache` + `mysqli pdo_mysql mbstring gd` | target upgrade; `gd` dan `mbstring` dibutuhkan mpdf |
| `composer.json`, `composer.lock`, `vendor/`: `mpdf/mpdf` 8.3.2 | pengganti `MPDF57` |
| `application/libraries/M_pdf.php` | `MPDF57` fatal; `new mPDF(...)` di controller tetap jalan |
| `index.php`: `E_ALL & ~E_DEPRECATED` | CI 3.1.13 memunculkan banyak deprecation di PHP 8.2+ |
| View: `error_reporting` juga menyembunyikan Warning/Deprecated | banyak Notice naik menjadi Warning dan tercetak di halaman/Excel |
| `controllers/Jurnal.php` (print_request_buk/bum) | `count()` pada string fatal di PHP 8 |
| `views/report/view_excel.php`, `view_excel_qjurnal.php`, `views/jurnal/view_excel_bum.php`, `view_excel_bum_detail.php` | export Excel fatal di PHP 8 saat hasil filter kosong (`count(0)`) |
| `views/latihan/ledger_control.php` | konstanta `All` fatal di PHP 8 |
| `models/Piutang_cabang_m.php` | output setelah tag penutup menggagalkan PDF |
| `views/jurnal/v_print_bum.php`, `v_print_bum_2.php`, `v_print_buk_2.php`, `v_print_all_buk.php`, `views/Multi_bum/print_jv.php`: `FROM COA` menjadi `FROM coa` | cetak BUM/BUK error di MySQL Linux (bug lama, diperbaiki atas permintaan) |

## Hasil tes

Tes dijalankan pada salinan lokal sementara database (sudah dihapus), PHP 7.4 (kode lama) dibanding PHP 8.5.12.

- `php -l` 8.5.12: parse error hanya di file yang tidak dipakai modul aktif (`controllers/Flasher.php`, `core/Flasher.php`,
  `views/contoh.php`, `views/invoicing/v_detail.php`, `views/trendacount/view_excel.php`, `system/libraries/mpdf*`).
- Semua menu aktif, form filter, dan export diuji untuk periode 11-2026, 10-2026, dan periode kosong.
- Teks 223 respons non-PDF identik antara 7.4 dan 8.5 (blok pesan error PHP diabaikan). Isi PDF tidak bisa dibandingkan
  karena semua PDF gagal di image PHP 7.4.
- Input BUM, BUK, JV, posting, refresh periode, tutup bulan, tutup tahun, dan setup nomor: isi database hasilnya identik
  (kecuali `dk_log_akses` yang tidak dibandingkan).
- Cetak setelah perbaikan `coa`: 18 BUM (`print_request_bum` dan `Multi_bum/print_jv`) dan 16 BUK (`print_request_buk`)
  sejak 09-2026, serta cetak pilihan ganda BUM/BUK, semuanya menghasilkan PDF.

## Bug lama yang belum diperbaiki (bukan akibat PHP 8.5)

- Query ke tabel `COA` huruf besar (di server yang ada `coa`) masih ada di luar view cetak: `Ledger_in_query/list_liq3`
  dan edit master jurnal (`master/edit_master_jurnal`) error.
- Kartu Hutang, Umur Kartu Hutang, Kartu Piutang, Umur Kartu Piutang, Detail Invoice: query ke database `db_sendigs_gl_ss`
  (`ms_vendor`/`ms_customer`) yang tidak tersedia.
- `jurnal/multi_print_bum`, `multi_print_buk`: jumlah argumen ke model salah. `Latihan/detail_list_jv` memanggil method yang tidak ada.
- Simpan BUM/BUK: data tersimpan, tetapi muncul warning "headers already sent" (alert dicetak sebelum redirect).
- Form filter `Multi_bum`/`Multi_buk` punya satu URL action yang salah (`index.phpindex.php`).
- Pesan notice/warning di `master/view_master_jurnal`, `latihan/Trend_Account`, `report/refresh_periode`, Excel konsolidasi.
- Password database tersimpan di file config; SQL memakai interpolasi string; login memakai MD5; `phpinfo.php`, `tes.php`, `proses.php` ada di root web.

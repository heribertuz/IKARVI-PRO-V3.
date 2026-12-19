# IKARVI PRO V3

Aplikasi web responsif untuk administrasi anggota dan proyeksi pensiun usia 55 tahun.

## Privasi
Repository publik ini tidak menyertakan data pribadi anggota. Jangan commit NIK, nama, tanggal lahir, foto, CSV backup, atau JSON berisi data anggota.

## Fitur
- Dashboard jumlah anggota dan ringkasan pensiun.
- Laporan pensiun per bulan.
- Pencarian dan filter unit kerja/tahun pensiun.
- Import CSV dan backup CSV.
- Tampilan responsif untuk ponsel.

## Penyimpanan
Data yang diimpor disimpan di localStorage browser perangkat. Data tidak otomatis tersinkron antarperangkat.

## Keamanan
GitHub Pages bersifat publik. localStorage bukan autentikasi dan bukan perlindungan akses. Sebelum mengisi data anggota, pasang Cloudflare Access pada hostname produksi atau gunakan backend dengan autentikasi server-side.
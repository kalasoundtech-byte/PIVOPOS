# PIVO — One POS, Every Business
PIVO by A.Ginting

POS offline-first (PWA) dengan 4 mode: **Retail**, **Resto / Cafe**, **Foodcourt (sewa per porsi)**, **Foodcourt (persen / tetap)**.
Semua data tersimpan di perangkat (IndexedDB). Tanpa server, tanpa library, tanpa internet.

## Menjalankan
- Lokal: `python3 -m http.server 8000` lalu buka `http://localhost:8000`
- GitHub Pages: push, lalu Settings > Pages > Deploy from branch (root). Buka sekali saat online, setelah itu jalan offline.
- Android (tanpa APK): buka di Chrome > menu > "Tambahkan ke layar utama".
- APK: push ke GitHub (branch main). Tab Actions > "Build APK" > unduh artifact `PIVO-apk` (app-debug.apk), ekstrak zip-nya, lalu pasang di HP/tablet (izinkan install dari sumber tidak dikenal). Bisa juga dijalankan manual lewat "Run workflow". Ini APK debug; untuk Play Store perlu build release yang ditandatangani.

## Fitur
- Kasir: cari/scan barcode, diskon, pajak opsional, bayar Tunai/QRIS/Transfer/Kartu (hanya dicatat), struk cetak
- Menu dengan HPP, stok, barcode; nama/barcode harus unik; arsip, bukan hapus
- Shift: modal awal, kas masuk, biaya, hitung selisih saat tutup
- Void/retur dengan PIN pemilik + log aktivitas; status verifikasi untuk QRIS/Transfer
- Laporan harian/mingguan/bulanan/tahunan ke Excel (.xlsx); kirim via menu bagikan/email
- Foodcourt: tenant, aturan porsi, sewa, setoran per tenant, Excel per tenant
- Profil usaha (nama, alamat, telepon, sosmed, pesan struk) dan upload logo otomatis hitam-putih, tampil di struk
- Tarif sewa tenant bisa diatur (Atur > Ubah profil & pengaturan)
- Laporan per shift; PIN owner 6 angka, kasir 4 angka (terkunci 5 menit setelah 5x salah)
- Ukuran kertas struk 58/80 mm/A4 + cetak tes; logo menyesuaikan lebar kertas
- Belanja (menambah stok & HPP barang jadi), hitung HPP resep, biaya sekali bayar dan rutin dengan kategori sendiri, ubah nama tenant
- Backup/restore JSON

## Catatan
- Mode dipilih sekali saat membuat usaha dan tidak bisa diubah dari aplikasi. Satu instalasi = satu usaha.
- Pengiriman email otomatis di latar belakang belum ada (browser tidak mengizinkan). Saat ini lewat tombol "Kirim ke email".
- PIN disimpan sebagai hash sederhana; cukup untuk perangkat lokal, belum setara keamanan server.
- Diskon di foodcourt ditanggung pemilik; tenant dibayar dari harga penuh.


# KRITERIA PENERIMAAN MODUL 14

## 1. Pencarian sebagai pembaca
Diberikan akun pembaca dan data BK001/BK002.
Ketika GET /buku?cari=Laravel dibuka,
maka hanya BK002 tampil dan tidak ada kolom Aksi.

## 2. Pencarian sebagai admin
Diberikan akun admin.
Ketika GET /buku?cari=Laravel dibuka,
maka hanya BK002 tampil dan kolom Aksi tetap muncul.

## 3. Filter kategori
Diberikan akun admin atau pembaca.
Ketika kategori Pemrograman dipilih,
maka BK001 dan BK002 tampil.

## 4. Pencarian kosong
Diberikan akun apa pun.
Ketika pencarian kosong atau tanpa parameter,
maka seluruh daftar buku tampil tanpa error.

## 5. Pembatasan akses
Diberikan akun pembaca.
Ketika /buku/create dibuka langsung,
maka sistem menolak akses dengan status 403.

## 6. Validasi pencarian
Diberikan kata kunci lebih dari 100 karakter.
Ketika dikirim ke halaman pencarian,
maka sistem menolak input melalui validasi,
bukan menghasilkan error 500.

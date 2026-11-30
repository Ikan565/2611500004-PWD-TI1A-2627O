# pertemuan-12
1. Kondisi Awal dan Verifikasi Artefak Baseline P12 : Seluruh berkas P11 tersedia pada direktori pertemuan - 12 \ dan aplikasi dapat dijalankan. Tampilan profil, navigasi, formulir Kontak, dan penyajian data tetap berfungsi
seperti pada P11.
2. Menyalin dan Memeriksa Struktur Direktori pertemuan - 12.
3. Memeriksa Ketersediaan Basis Data dan Tabel Kontak : basis data db_pwd_nim dan tabel tbl_kontak_nim tersedia. Periksa kesesuaian sembilan atribut tabel, primary key, dan AUTO_INCREMENT .
4. Mengaktifkan Session pada Halaman Utama : Session start ditulis ditulis sebelum pemanggilan berkas
lain dan sebelum keluaran HTML.
5. Memahami Pengiriman Data Formulir Menggunakan POST : halaman dapat ditampilkan tanpa menjalankan
pemrosesan formulir. dan dijalankan dengan metode post.
6.Mengambil dan Menormalisasi Data Formulir : Kata yang awalnya di spasi dan akhir di spasi menjadi tanpa spasi.
7. Menerapkan Validasi Sisi Peladen : Pengujian masukan memenuhi dan tidak memenuhi
ketentuan, seperti nama terlalu pendek, format email tidak valid, semester di luar rentang, tanggal tidak valid,
serta pesan kosong atau melebihi batas karakter.
8. Mengolah Pilihan Checkbox dan Menyiapkan Nilai Data : formulir dengan memilih satu topik dan kemudian dua topik. pilihan yang diproses hanya berasal dari nilai HTML atau CSS.
9. Menguji Validasi dan Normalisasi Data Formulir : Pengujian menunjukkan bahwa PHP dapat membedakan data yang valid dan tidak valid. Data yang memenuhi ketentuan tidak menghasilkan pesan kesalahan, sedangkan data yang tidak memenuhi ketentuan, seperti nama terlalu pendek, email tidak valid, atau semester di luar rentang, menghasilkan pesan sesuai aturan yang dilanggar. Dengan demikian, validasi sisi peladen tetap berfungsi meskipun validasi JavaScript dinonaktifkan sementara.
10. Menentukan Kueri INSERT pada Tabel Kontak : nama tabel dan delapan kolom sesuai dengan struktur tbl_kontak_nim pada phpMyAdmin.
11. Menyiapkan Statement Menggunakan mysqli_prepare() : Periksa bahwa mysqli_prepare($koneksi, $sqlInsert) memakai $koneksi dan $sqlInsert.
Periksa cabang else untuk kegagalan prepare: ada $_SESSION["form_errors"], $_SESSION["old_input"] = $oldInput;, dan unset($_SESSION["status_validasi"]).
12. Mengikat Parameter Menggunakan mysqli_stmt_bind_param() : Jumlah tipe data (8) sama dengan jumlah variabel (8) dan jumlah placeholder (8): [sesuai / tidak sesuai].
- Tipe `i` dipakai untuk semester (`$semesterValid`), tipe `s` untuk tujuh parameter lain: sesuai
- Urutan variabel sama dengan urutan kolom pada INSERT: sesuai 
- Halaman tetap dapat dibuka tanpa error PHP
13. Menjalankan Kueri Menggunakan mysqli_stmt_execute()
 - `mysqli_stmt_execute()` dipanggil dan hasilnya diperiksa dengan `if`: sesuai 
- Penanganan session untuk kondisi berhasil dan gagal: sesuai 
- Halaman tetap dapat dibuka tanpa error PHP
14. Memeriksa Hasil Eksekusi dan Menutup Statement : mysqli_stmt_close($stmt) ditulis
setelah pemeriksaan hasil eksekusi,
15. Menguji PRG, Flash Message, dan Old Input :Pengujian data valid (PRG dan flash message)**
- Data yang diisi: Nama "siBudi", email "budi@gmail.com", semester 1, tanggal 2025-12-12, jenis pesan "saran", minat HTML dan CSS, prodi Teknik informatika, pesan "si budi beli ikan".
- Pesan yang muncul: "Data berhasil disimpan ke database." (kotak hijau).
- Peramban kembali ke bagian `#contact`: ya.
- Record baru di `tbl_kontak_2611500004` (ID: [isi ID]): ada, nilai setiap kolom sesuai data yang dikirim (kolom `minat` berisi "HTML, CSS").
- Data baru tampil pada bagian "Data Kontak dari Basis Data": ya.
- Setelah muat ulang, data tidak terkirim ulang dan tidak ada record ganda

### Pemeriksaan Kode Penanganan Kegagalan INSERT
- Cabang `else` pada `mysqli_stmt_execute()` menyimpan pesan "Data gagal disimpan ke database." dan `old_input` ke session.
- Kegagalan INSERT tidak dipaksakan dengan mengubah atau menghapus struktur basis data, sehingga dicatat sebagai pemeriksaan kode, bukan pengujian kegagalan yang berhasil dilakukan.

### Masalah dan Perbaikan
- Kurung `}` pada blok `if/else` belum seimbang, sehingga `header` dan `exit` berada di dalam `else`. Diperbaiki dengan menutup `else` sebelum redirect.
- `mysqli_stmt_close($stmt)` sempat berada di luar `if ($stmt)`. Dipindahkan ke dalam `if ($stmt)`.
- Validasi minat sempat tertulis dua kali dan komentar sisa dibersihkan.
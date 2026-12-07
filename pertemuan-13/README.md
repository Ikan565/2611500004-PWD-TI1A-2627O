# pertemuan-13
## B.1 Pemeriksaan Artefak Baseline P12
- Direktori sumber: `pertemuan - 12/`
- Status aplikasi: Dapat dijalankan
- Tampilan profil dan navigasi: Berfungsi
- Formulir Kontak: Dapat ditampilkan
- Fitur READ: Data kontak berhasil ditampilkan
- Fitur CREATE: Data kontak baru berhasil disimpan
Catatan hasil pemeriksaan:
Aplikasi P12 dapat dijalankan melalui localhost. Data kontak dari tabel `tbl_kontak_nim` berhasil
ditampilkan. Formulir tambah juga dapat digunakan untuk menyimpan data kontak baru.
Status pemeriksaan: Berhasil
Catatan kendala:
[Tidak ada.]

## B.2 Pemeriksaan Struktur Direktori dan Lingkungan Pengembangan
**Lokasi direktori proyek:**
`C: \ laragon \ www\ pwd\ 0344300002 - PWD- TI1A - 2627O \ pertemuan - 13 \ `
**Hasil pemeriksaan struktur direktori:**
- `index.php`: [Sesuai]
- `fungsi.php`: [Tersedia]
- `koneksi.php`: [Tersedia]
- `script.js`: [Tersedia]
- `style.css`: [Tersedia]
- `README.md`: [Tersedia]
- `db_pwd_nim.sql`: [Tersedia]
- Direktori `img/` dan berkas `foto - profil.jpg`: [Tersedia]
**Hasil pemeriksaan layanan:**
- Apache: [Berjalan]
- MySQL: [Berjalan]
**Alamat aplikasi P13:**
`http://localhost/pwd/2611500004-PWD-TI1A-2627O/pertemuan-13/`
**Hasil pengujian aplikasi:**
- Halaman utama: [Dapat diakses]
- Tampilan profil dan navigasi: [Sesuai]
- Formulir Kontak: [Dapat ditampilkan]
- Penyajian data kontak: [Data berhasil ditampilkan]
**Catatan hasil pemeriksaan:**
[Aplikasi P13 dapat diakses melalui localhost dan data kontak dapat
ditampilkan, tidak ada kendala yang ditemukan.]
**Status pemeriksaan:** [Berhasil]
**Catatan kendala:**
["Tidak ada".]

## B.3 Pemeriksaan Basis Data dan Tabel Kontak
- Nama basis data: db_pwd_2611500004
- Nama tabel: tbl_kontak_2611500004
- Atribut primary key: id
- Tipe data id: INT
- AUTO_INCREMENT: Ya
- Jumlah record saat pemeriksaan: [2]
- Record yang tersedia untuk pengujian: [3,4,5,6,7]
Hasil pemeriksaan:
- Basis data tersedia: Ya
- Tabel kontak tersedia: Ya
- Primary key dan AUTO_INCREMENT sesuai: Ya
- Record kontak tersedia: Ya
Catatan: [tidak ada kendala yang ditemukan.]

## D.3 Pengujian Tautan Edit dan Pengiriman Primary Key
**Hasil pemeriksaan tautan Edit:**
| ID Record | Tautan Edit | Parameter ID pada URL | Hasil |
| --- | --- | --- | --- |
| 1 | Dipilih | `id=1` | [Sesuai] |
| 2 | Dipilih | `id=2` | [Sesuai] |
**Contoh URL yang dihasilkan:**
- Record ID 1: `index.php?id=1#contact`
- Record ID 2: `index.php?id=2#contact`
**Catatan hasil pengujian:**
[Tidak ada kendala yang ditemukan, pada URL sesuai dengan ID record
yang dipilih dan tampilan diarahkan ke bagian formulir Kontak.]
**Status pengujian:** [Berhasil]
**Catatan kendala:**
["Tidak ada".]

## E.4 Pengujian Penerimaan dan Validasi Primary Key melalui GET
**Hasil pengujian:**
| Parameter ID | Kondisi yang Diuji | Hasil Aktual |
| ------------ | ------------------------ | ------------------------ |
| `9` | Bilangan bulat positif | [Lolos validasi] |
| `abc` | Bukan bilangan bulat | [Ditolak] |
| `0` | Di bawah batas minimal 1 | [Ditolak] |
**Contoh URL yang diuji:**
- ID valid: `index.php?id=1#contact`
- ID tidak valid: `index.php?id=abc#contact`
- ID tidak valid: `index.php?id=0#contact`
**Catatan hasil pengujian:**
[**Catatan hasil pengujian:**
Parameter `id` dari tautan Edit berhasil diterima melalui `$_GET`. ID valid
(contoh `id=1`) lolos validasi dan tidak menghasilkan pesan kesalahan validasi.
Nilai `abc` ditolak karena bukan bilangan bulat, dan nilai `0` ditolak karena
berada di bawah batas minimal 1. Kedua nilai tersebut menghasilkan pesan
`ID data tidak valid.` pada halaman]
**Status pengujian:** [Berhasil]
**Catatan kendala:**
["Tidak ada".]

## F.7 Pengujian Pengambilan Satu Record Menggunakan MySQLi Prepared Statement
### 1. Kueri SELECT
Kueri yang digunakan untuk mengambil satu record berdasarkan primary key:
```sql
SELECT * FROM tbl_kontak_2611500004 WHERE id = 1 ?
```
### 2. Penggunaan MySQLi Prepared Statement
- `mysqli_prepare()`: menyiapkan statement SELECT.
- `mysqli_stmt_bind_param()`: mengikat parameter ID menggunakan tipe `i` (integer).
- `mysqli_stmt_execute()`: menjalankan statement.
- `mysqli_stmt_get_result()`: mengambil hasil kueri.
- `mysqli_fetch_assoc()`: mengambil satu record dalam bentuk larik asosiatif.
- `mysqli_free_result()`: melepaskan hasil kueri.
- `mysqli_stmt_close()`: menutup statement.
### 3. Penanganan Kondisi
| Kondisi | Pesan aplikasi |
| ------------------------- | ---------------------------------------- |
| Persiapan statement gagal | Kueri pengambilan data gagal disiapkan. |
| Eksekusi kueri gagal | Kueri pengambilan data gagal dijalankan. |
| Hasil kueri gagal dibaca | Hasil pengambilan data gagal dibaca. |
| Record tidak ditemukan | Data dengan ID tersebut tidak ditemukan. |
| Record ditemukan | Data berhasil ditemukan. |
### 4. Hasil Pengujian
| ID yang Diuji | Kondisi Record | Pesan Aktual | Hasil |
| ------------- | --------------------- | ---------------------------- | --------------------- |
| 1 | Record tersedia | [Tuliskan pesan yang tampil] | [Sesuai] |
| 122 | Record tidak tersedia | [Data dengan ID tersebut tidak ditemukan.] | [Sesuai] |
### 5. Catatan Hasil Pengujian
[Aplikasi berhasil mengambil satu record berdasarkan primary key menggunakan
MySQLi Prepared Statement. Ketika tautan Edit pada record dengan ID 1 dipilih,
aplikasi menampilkan pesan `Data berhasil ditemukan.`. Ketika parameter `id`
diubah menjadi 122 (ID positif yang tidak terdapat pada tabel
`tbl_kontak_2611500004`), aplikasi menampilkan pesan
`Data dengan ID tersebut tidak ditemukan.`.]
**Status pengujian:** [Berhasil]
**Catatan kendala:**
["Tidak ada".]

## G.1 Penentuan Sumber Nilai Formulir
**Variabel yang digunakan:**
| Variabel | Fungsi |
| ------------------ | ---------------------------------------------------------- |
| `$modeEdit` | Menentukan apakah URL memuat parameter `id` |
| `$recordDitemukan` | Menentukan apakah record berhasil diperoleh melalui SELECT |
| `$nilaiForm` | Menentukan sumber nilai awal formulir |
| `$oldInput` | Mempertahankan masukan sebelumnya pada formulir tambah |
**Hasil pemeriksaan kode:**
- Kode pengambilan `$oldInput` dari session: [Tetap tersedia]
- Deklarasi `$modeEdit`: [Sesuai]
- Deklarasi `$recordDitemukan`: [Sesuai]
- Penentuan `$nilaiForm`: [Sesuai]
**Catatan hasil pemeriksaan:**
Variabel `$modeEdit`, `$recordDitemukan`, dan `$nilaiForm` dideklarasikan
setelah proses pengambilan dan penghapusan data session. Sumber nilai formulir
telah dibedakan: `$dataEdit` (hasil SELECT) dipakai saat record ditemukan,
sedangkan `$oldInput` tetap dipakai untuk formulir tambah.

**Status pemeriksaan:** [Sesuai]

**Catatan kendala:**
Tidak ada.

## G. 2 Pengolahan Data Minat untuk Checkbox
**Kode pengolahan:**
```php
$minatForm = $recordDitemukan
? array_map("trim", explode(",", $dataEdit["minat"]))
: ($oldInput["minat"] ?? []);
```
**Hasil pemeriksaan kode:**
- Sumber data mode edit: `$dataEdit["minat"]`
- Pemisah data: koma (`,`)
- Fungsi pemisah teks: `explode()`
- Fungsi penghapus spasi: `array_map("trim", ...)`
- Sumber data mode tambah: `$oldInput["minat"]`
**Contoh perubahan data:**
Data teks: `HTML, CSS`
Hasil larik: `["HTML", "CSS"]`
**Catatan hasil pemeriksaan:**
[Kode pengolahan data minat sudah ditempatkan setelah deklarasi `$nilaiForm`.
Pada mode edit, data minat dari `$dataEdit["minat"]` dipecah menggunakan
`explode()` dan dibersihkan dengan `array_map("trim", ...)`. Pada mode tambah,
`$minatForm` memakai `$oldInput["minat"]` atau larik kosong jika tidak tersedia.]
**Status pemeriksaan:** [Sesuai]
**Catatan kendala:**
["Tidak ada".]

## G.3 Penerapan Nilai Awal pada Input dan Textarea
**Elemen formulir yang diperbarui:**
| Elemen | Sumber nilai | Pengamanan keluaran |
| -------- | ------------------------ | ------------------- |
| Nama | `$nilaiForm["nama"]` | `bersihkan()` |
| Email | `$nilaiForm["email"]` | `bersihkan()` |
| Semester | `$nilaiForm["semester"]` | `bersihkan()` |
| Tanggal | `$ nilaiForm["tanggal"]` | `bersihkan()` |
| Pesan | `$nilaiForm["pesan"]` | `bersihkan()` |
**Hasil pemeriksaan kode:**
- Input nama: [Sesuai]
- Input email: [Sesuai]
- Input semester: [Sesuai]
- Input tanggal: [Sesuai]
- Textarea pesan: [Sesuai]
**Catatan hasil pemeriksaan:**
[Kelima elemen (empat input dan satu textarea) menggunakan `$nilaiForm` sebagai
sumber nilai dan tetap memakai `bersihkan()` sebelum ditampilkan ke HTML.
Pada `index.php?id=1#contact`, kolom nama, email, semester, tanggal, dan pesan
terisi sesuai record ID 1. Pada `index.php#contact` tanpa parameter `id`, kolom
tampil kosong. Pilihan radio, checkbox, dan select belum terisi karena
diterapkan pada G.4.]
**Status pemeriksaan:** [Sesuai]
**Catatan kendala:**
["Tidak ada".]

## G.4 Pengujian Prefill Radio, Checkbox, dan Select
**Data pilihan pada record yang diuji:**
- ID record: [1]
- Jenis pesan: [saran]
- Minat: [HTML CSS]
- Program studi: [Teknik Informatika]
**Hasil pemeriksaan formulir edit:**
| Elemen | Data pada record | Hasil tampilan |
| -------------------- | ----------------------- | --------------------- |
| Radio jenis pesan | [Nilai record] | [ Sesuai] |
| Checkbox HTML | [Dipilih] | [Sesuai] |
| Checkbox CSS | [Dipilih] | [Sesuai] |
| Select program studi | [Nilai record] | [Sesuai] |
**Pemeriksaan formulir tambah:**
- Radio jenis pesan: [Sesuai]
- Checkbox minat: [Sesuai]
- Select program studi: [Sesuai]
**Catatan hasil pengujian:**
[Pada formulir edit (`index.php?id=1#contact`), radio jenis pesan, checkbox minat,
dan select program studi menampilkan pilihan sesuai data record yang dipilih.
Pengujian pada record lain dengan pilihan berbeda juga menampilkan pilihan yang
sesuai. Pada formulir tambah (`index.php#contact` tanpa parameter `id`), seluruh
pilihan tampil kosong, dan mekanisme old input tetap mengembalikan pilihan
sebelumnya setelah validasi gagal..]
**Status pengujian:** [Berhasil/Belum berhasil]
**Catatan kendala:**
["Tidak ada".]

## G.5 Pengujian Mode Formulir Tambah dan Edit
### 1. Mode Tambah
- Tombol Kirim: [Ditampilkan]
- Tombol Batal: [Ditampilkan]
- Validasi JavaScript: [Berfungsi]
### 2. Mode Edit
- Data awal formulir: [Sesuai]
- Tombol Kirim: [ tidak ditampilkan]
- Tombol Batal: [Tidak ditampilkan]
- Keterangan penyimpanan perubahan P14: [Ditampilkan]
- Pengiriman formulir edit: [Dicegah]
**Catatan hasil pengujian:**
[Pada mode tambah (`index.php#contact`), tombol Kirim dan Batal tampil dan
validasi JavaScript tetap berjalan seperti P12. Pada mode edit
(`index.php?id=1#contact`), formulir menampilkan data record, tombol Kirim dan
Batal tidak ditampilkan, keterangan penyimpanan perubahan pada P14 tampil, dan
pengiriman formulir dicegah melalui `onsubmit="return false;"`.]
**Batas implementasi P13:*
Formulir edit belum memiliki mekanisme penyimpanan perubahan. Operasi UPDATE akan dikembangkan
pada P14.
**Status pengujian:** [Berhasil]
**Catatan kendala:**
["Tidak ada".]
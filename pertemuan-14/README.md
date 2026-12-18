# PWD – Pertemuan 14 (UPDATE II)
## Identitas Pengembangan
- Mata kuliah: Pemrograman Web Dasar
- Pertemuan: 14
- Topik: CRUD – UPDATE II: Validasi dan Penyimpanan Perubahan Data
- Direktori pengembangan: `pertemuan - 14/`
- Baseline: Kode final P13
## Ruang Lingkup P14
Pengembangan P14 melanjutkan aplikasi P13 dengan menambahkan proses validasi dan penyimpanan
perubahan data melalui operasi UPDATE pada tabel `tbl_kontak_nim`.
Ruang lingkup pengembangan meliputi:
1. Pemrosesan formulir edit menggunakan metode POST.
2. Validasi primary key dan data masukan di sisi peladen.
3. Normalisasi masukan sebelum penyimpanan.
4. Penyimpanan perubahan menggunakan MySQLi Prepared Statement.
5. Penerapan PRG dan flash message berbasis session.
6. Pemertahanan nilai masukan ketika validasi atau UPDATE tidak berhasil.
7. Pengujian UPDATE dan verifikasi hasil melalui READ.
8. Dokumentasi dan pengelolaan perkembangan kode menggunakan Git/GitHub.
Operasi CREATE dan READ dari P13 tetap dipertahankan. Operasi DELETE tidak termasuk dalam pembahasan
P14.
## Catatan Tahapan Pengembangan
**Tahap A – Pendahuluan**
- Posisi P14: Melanjutkan proses UPDATE dari pemilihan data dan formulir edit pada P13.
- Fokus pengembangan: Validasi dan penyimpanan perubahan data.
- Status: Ruang lingkup pengembangan telah dipahami.
- Perubahan kode: Belum dilakukan pada tahap ini.

## B.1 Pemeriksaan Artefak P13
- Direktori sumber: `pertemuan - 13/`
- Status aplikasi: [Dapat dijalankan]
- Tampilan profil dan navigasi: [Berfungsi]
- Fitur READ: [Data berhasil ditampilkan]
- Formulir edit: [Data record berhasil ditampilkan]
- Fitur CREATE: [Berhasil]
**Catatan hasil pemeriksaan:**
[Tidak ada galat yang di temukan, fitur create menampilkan hasil dan menampilkan edit.]
**Status pemeriksaan:** [Berhasil]
**Catatan kendala:**
["Tidak ada".]

## B.2 Pemeriksaan Struktur Direktori dan Lingkungan Pengembangan
**Lokasi direktori proyek:**
`C: \ laragon \ www\ pwd\ [direktori - proyek] \ pertemuan - 14 \ `
**Hasil pemeriksaan struktur direktori:**
- `index.php`: [Tersedia]
- `fungsi.php`: [Tersedia]
- `koneksi.php`: [Tersedia]
- `script.js`: [Tersedia]
- `style.css`: [Tersedia]
- `README.md`: [Tersedia]
- `database p13.sql`: [Tersedia]
- Direktori `img/` dan berkas `foto - profil.jpg`: [Tersedia]
**Hasil pemeriksaan layanan:**
- Apache: [Berjalan]
- MySQL: [Berjalan]
**Alamat aplikasi P14:**
`http://localhost/PWD/2627O/TI1A/2611500004-PWD-TI1A-2627O/pertemuan-14/`
**Hasil pengujian aplikasi:**
- Halaman utama: [Dapat diakses]
- Tampilan profil dan navigasi: [Sesuai]
- Penyajian data kontak: [Data berhasil ditampilkan]
**Catatan hasil pemeriksaan:**
[Struktur sudah sama dengan P13, Pemeriksaan layanan berjalan, hasil pengujian : halaman utama dapat diakses , navigasi sesuai, data berhasil ditampilkan, tidak ada galat yang di temukan.]
**Status pemeriksaan:** [Berhasil]
**Catatan kendala:**
[ "Tidak ada".]

## B.3 Pemeriksaan Basis Data dan Tabel Kontak
- Nama basis data: `db_pwd_2611500004`
- Nama tabel: `tbl_kontak_2611500004`
- Atribut primary key: `id`
- Tipe data `id`: `INT`
- `AUTO_INCREMENT`: [Ya]
- Jumlah record saat pemeriksaan: [3]
- Record yang tersedia untuk pengujian: [3]
**Hasil pemeriksaan:**
- Basis data tersedia: [Ya]
- Tabel kontak tersedia: [Ya]
- Struktur atribut sesuai: [Ya]
- Primary key dan `AUTO_INCREMENT` sesuai: [Ya]
- Record kontak tersedia : [Ya]
**Catatan hasil pemeriksaan:**
[Basis data ad. tabel ada, atribut primary key : int, Auto increment : int, jumlah record : 3, tidak ada kendala yang ditemukan]
**Status pemeriksaan:** [Berhasil]
**Catatan kendala:**
[Tidak Ada]

## C. Pemahaman Alur Validasi dan Penyimpanan Perubahan Data
Materi yang telah dipelajari:
1. Alur UPDATE tahap kedua.
2. Pengiriman data formulir edit menggunakan POST.
3. Pemeriksaan metode permintaan dan aksi formulir.
4. Validasi primary key sebelum UPDATE.
5. Normalisasi dan validasi data masukan.
6. Penyimpanan perubahan menggunakan MySQLi Prepared Statement.
7. Pola Post - Redirect - Get (PRG) dan flash message.
8. Pemertahanan nilai masukan menggunakan session.
9. Verifikasi perubahan melalui operasi READ.
**Hasil pemahaman:**
[Pada P13, formulir edit hanya menampilkan data lama (prefill) dari record yang dipilih
melalui GET. Pada P14, alur dilanjutkan: formulir mengirim perubahan melalui POST bersama
`aksi=update` dan primary key `id`. Peladen memeriksa metode permintaan dan aksi formulir
(`tambah` atau `update`), lalu memvalidasi `id` dengan `FILTER_VALIDATE_INT` (minimal 1).

Data masukan dinormalisasi dengan `trim()` dan divalidasi di sisi peladen (nama, email,
semester, tanggal, jenis pesan, minat, program studi, pesan). Jika ada kesalahan, pesan
kesalahan dan nilai masukan disimpan ke session dan UPDATE tidak dijalankan. Jika valid,
aplikasi memeriksa keberadaan record dengan SELECT terparameterisasi, lalu menjalankan UPDATE
dengan `mysqli_prepare()`, `mysqli_stmt_bind_param()`, dan `mysqli_stmt_execute()` dengan
kondisi `WHERE id = ?`. Prepared statement memisahkan struktur SQL dari nilai masukan.

Setelah pemrosesan, aplikasi menerapkan PRG: redirect ke `index.php#contact` jika berhasil,
atau ke `index.php?id=[id]#contact` jika UPDATE gagal agar konteks edit tetap tersedia.
Pesan hasil disimpan sebagai flash message (`$_SESSION["status_validasi"]` dan
`$_SESSION["form_errors"]`), sedangkan nilai masukan sebelumnya disimpan di
`$_SESSION["old_input"]` dan dihapus setelah ditampilkan sekali..]
**Status pembelajaran:** [Selesai]
**Perubahan kode:** Belum ada. Pembahasan bagian C berfokus pada pemahaman konsep dan alur
pengembangan P14.

## D.1 Pemeriksaan Struktur Formulir Edit

- Berkas yang diperiksa: `index.php`
- Elemen formulir: `#contactForm`
- Metode formulir: `POST`
- Tujuan pengiriman: `index.php`
- Pencegahan pengiriman pada mode edit: Ditemukan
- Data lama pada formulir edit: Ditampilkan
- Tombol formulir tambah: Tersedia

**Hasil pemeriksaan aktual:**

Pada `index.php`, elemen `<form id="contactForm">` menggunakan `action="index.php"`,
`method="post"`, dan atribut `novalidate`. Pada mode edit, formulir masih memakai
`onsubmit="return false;"` sehingga pengiriman perubahan dicegah (belum dapat menyimpan).
Formulir membedakan mode tambah dan edit melalui variabel `$modeEdit`, nilai formulir
ditampilkan melalui `$nilaiForm`, dan pilihan checkbox melalui `$minatForm`.

Ketika tautan Edit dipilih (contoh: `index.php?id=1#contact`), formulir menampilkan data lama
sesuai record yang dipilih dan belum dapat mengirim perubahan. Pada mode tambah
(`index.php#contact`), tombol Kirim dan Batal masih tersedia.

**Status pemeriksaan:** Selesai

## D.2 Mengaktifkan Pengiriman Formulir Edit
- Berkas: `index.php`
- Lokasi perubahan: Elemen pembuka `#contactForm`
- Metode pengiriman: `POST`
- Atribut `onsubmit="return false;"`: [Sudah dihapus]
**Hasil pemeriksaan aktual:**
[Atribut `onsubmit="return false;"` pada elemen pembuka `#contactForm` telah dihapus. Elemen
formulir kini mempertahankan pemisahan kelas `form-edit` dan `form-tambah`, atribut
`data-validation="contact"` hanya pada formulir tambah, serta `action="index.php"`,
`method="post"`, dan `novalidate`. Dengan demikian formulir edit dapat dikirim ke peladen
menggunakan POST..]
**Status:** [Selesai]
**Catatan:** Pengiriman formulir telah diaktifkan. Informasi aksi dan primary key akan ditambahkan
pada tahap berikutnya.

## D.3 Menambahkan Aksi Formulir dan Primary Key

- Berkas: `index.php`
- Lokasi penambahan: Setelah elemen pembuka `<form>` dan sebelum `form-feedback`.
- Input tersembunyi `aksi`: Sudah ditambahkan
- Input tersembunyi `id` pada mode edit: Sudah ditambahkan
**Hasil pemeriksaan formulir edit:**
- Nilai `aksi`: update
- Nilai `id`: 1
**Hasil pemeriksaan formulir tambah:**
- Nilai `aksi`: tambah
**Status:** Selesai
**Catatan kendala:**
Tidak ada.

## D.4 Pemisahan Tombol Formulir Tambah dan Edit
**Hasil pemeriksaan formulir tambah:**
- Tombol Kirim: Ditampilkan
- Tombol Batal: Ditampilkan
**Hasil pemeriksaan formulir edit:**
- Tombol Simpan Perubahan: Ditampilkan
- Tautan Batal: Ditampilkan
- Tujuan tautan Batal: Sesuai
**Hasil pemeriksaan record tidak ditemukan:**
- Tombol pengiriman formulir: Tidak ditampilkan
**Catatan hasil pengujian:**
Blok pesan "Formulir edit sedang dalam tahap penyajian data" telah diganti dengan percabangan
berdasarkan `$modeEdit` dan `$recordDitemukan`. Pada mode tambah, tombol Kirim dan Batal tetap
tampil. Pada mode edit dengan record ditemukan, tampil tombol Simpan Perubahan dan tautan Batal
yang mengarah ke `index.php#contact`. Pada mode edit dengan record tidak ditemukan, tidak ada
tombol pengiriman. Pengujian penyimpanan UPDATE belum dilakukan karena pemrosesan POST di sisi
peladen dikembangkan pada bagian berikutnya.

**Status:** Selesai
**Catatan kendala:**
Tidak ada.

## E.1 Pemeriksaan Metode Permintaan
- Berkas: `index.php`
- Pemeriksaan: `$_SERVER["REQUEST_METHOD"] === "POST"`
- Kondisi pemeriksaan: Tetap tersedia
- Posisi pemeriksaan: Sebelum pemrosesan data formulir.
**Hasil pemeriksaan aktual:**
Pemeriksaan `$_SERVER["REQUEST_METHOD"] === "POST"` dari baseline masih tersedia dan berada
tepat setelah inisialisasi `$errors = [];`. Blok pemrosesan formulir hanya dijalankan ketika
peladen menerima permintaan POST, dan berada sebelum kode pengambilan data formulir
(`$nama`, `$email`, `$semesterForm`, dan seterusnya). Tidak ada pemeriksaan POST baru yang
ditambahkan.
**Status:** Selesai

## E.2 Pemeriksaan Aksi Formulir
- Berkas: `index.php`
- Variabel aksi: `$aksiForm`
- Nilai yang diizinkan: `tambah` dan `update`
- Pemeriksaan menggunakan: `in_array()`
- Penanganan aksi tidak valid: Session, redirect, dan `exit`.
**Hasil pemeriksaan aktual:**
Kode pemeriksaan aksi ditempatkan di dalam blok `if ($_SERVER["REQUEST_METHOD"] === "POST")`,
tepat setelah kurung kurawal pembuka dan sebelum kode pengambilan data formulir. Variabel
`$aksiForm` mengambil nilai dari `$_POST["aksi"]` jika berupa teks, dan `$idUpdate` disiapkan
bernilai `null`. Nilai yang diizinkan (`tambah` dan `update`) sesuai dengan nilai hidden input
yang ditambahkan pada bagian D. Jika aksi tidak valid, pesan kesalahan dan `blokir_form`
disimpan ke session, peramban diarahkan ke `index.php#contact`, dan pemrosesan dihentikan
dengan `exit`.
**Status:** Selesai
**Catatan kendala:**
Tidak ada.

## E.3 Validasi Primary Key
- Berkas: `index.php`
- Variabel masukan: `$idInput`
- Variabel hasil validasi: `$idUpdate`
- Sumber nilai: `$_POST["id"]`
- Fungsi validasi: `FILTER_VALIDATE_INT`
- Batas minimum: `1`
- Penanganan primary key tidak valid: Session, redirect, dan `exit`.
**Hasil pemeriksaan aktual:**
Kode validasi primary key berada di dalam blok POST, setelah pemeriksaan aksi formulir dan
sebelum pengambilan data formulir. Validasi hanya dijalankan ketika `$aksiForm` bernilai
`update`, bukan untuk aksi `tambah`. Nilai `id` diambil dari `$_POST["id"]`, dibersihkan
dengan `trim()`, lalu diperiksa dengan `FILTER_VALIDATE_INT` dan `min_range` 1. Jika tidak
valid, pesan kesalahan dan `blokir_form` disimpan ke session, `old_input` dikosongkan,
peramban diarahkan ke `index.php#contact`, dan pemrosesan dihentikan dengan `exit`.
**Status:** Selesai

## E.4 Pemeriksaan Penanganan Permintaan Tidak Valid
**Hasil pemeriksaan kode:**
- Aksi formulir tidak valid: Ditangani
- Primary key tidak valid: Ditangani
- Pesan kesalahan disimpan melalui session: Ya
- Redirect dilakukan: Ya
- Pemrosesan dihentikan menggunakan `exit`: Ya
- Urutan pemeriksaan: Sesuai
**Catatan hasil pemeriksaan:**
Urutan kode di dalam blok POST sudah sesuai: pengambilan `$aksiForm` dan `$idUpdate`,
pemeriksaan aksi dengan `in_array()`, validasi primary key (hanya untuk aksi `update`), lalu
dilanjutkan ke pengambilan data formulir. Pada kedua kondisi tidak valid, pesan kesalahan
disimpan ke `$_SESSION["form_errors"]`, `blokir_form` diaktifkan, peramban diarahkan ke
`index.php#contact`, dan pemrosesan dihentikan dengan `exit` sehingga tidak berlanjut ke
pengambilan data formulir.
**Status:** Selesai
**Catatan kendala:**
Tidak ada.

## F.1 Pengambilan Data Masukan Formulir
- Berkas: `index.php`
- Sumber data: `$_POST`
- Data teks: nama, email, semester, tanggal, jenis pesan, program studi, dan pesan.
- Data checkbox: `minat`
- Pemeriksaan tipe data: `is_string()` dan `is_array()`
- Pembatasan pilihan checkbox: `HTML` dan `CSS`
- Penghapusan pilihan ganda: `array_unique()`
**Hasil pemeriksaan aktual:**
Seluruh elemen formulir diambil melalui `$_POST` di dalam blok POST, setelah pemeriksaan aksi
dan primary key. Data teks diperiksa dengan `is_string()` lalu dibersihkan dengan `trim()`.
Data checkbox `minat` diperiksa sebagai larik dengan `is_array()`, dibatasi pada nilai `HTML`
dan `CSS` menggunakan `in_array()`, kemudian duplikasinya dihapus dengan
`array_values(array_unique($minatValid))` yang ditempatkan setelah `foreach`.
**Status:** Selesai
**Catatan kendala:**
Tidak ada.

## F.2 Normalisasi Data Masukan
- Normalisasi teks: `trim()`
- Pembatasan checkbox: `in_array()` dengan nilai `HTML` dan `CSS`
- Penghapusan duplikasi: `array_unique()`
- Penyusunan ulang indeks: `array_values()`
**Hasil pemeriksaan aktual:**
Normalisasi data teks dilakukan dengan `trim()` saat pengambilan data dari `$_POST`. Pilihan
checkbox `minat` disaring dengan `in_array()` agar hanya `HTML` dan `CSS` yang diterima,
kemudian duplikasinya dihapus dengan `array_unique()` dan indeks larik disusun ulang dengan
`array_values()`. Baris `$minatValid = array_values(array_unique($minatValid));` berada
setelah `foreach` yang mengisi `$minatValid` dan masih di dalam blok POST. Tidak ada blok
normalisasi baru yang ditambahkan.
**Status:** Selesai
**Catatan kendala:**
Tidak ada.

## F.3 Validasi Data Masukan
Validasi sisi peladen telah disesuaikan untuk memeriksa nama, email, semester, tanggal, jenis
pesan, minat, program studi, dan pesan.
**Hasil pemeriksaan aktual:**
- Nama: Sesuai
- Email: Sesuai
- Semester: Sesuai
- Tanggal: Sesuai
- Jenis pesan: Sesuai
- Minat: Sesuai
- Program studi: Sesuai
- Pesan: Sesuai
**Status:** Selesai
**Catatan kendala:**
Tidak ada. Rangkaian validasi baseline telah diganti sehingga tidak ada pemeriksaan yang
dijalankan dua kali.

## F.4 Penyusunan Nilai Masukan
- Nama larik: `$oldInput`
- Jumlah elemen: 8
- Data yang disimpan: nama, email, semester, tanggal, jenis pesan, minat, program studi, dan pesan.
**Hasil pemeriksaan aktual:**
Larik `$oldInput` disusun setelah seluruh kode validasi dan memuat 8 elemen: `nama`, `email`,
`semester`, `tanggal`, `jenis_pesan`, `minat`, `prodi`, dan `pesan`. Nama setiap kunci sesuai
dengan nama elemen formulir. Nilai semester menggunakan `$semesterForm` dan nilai checkbox
menggunakan `$minatValid`. Tidak dibuat larik baru dengan nama berbeda.
**Status:** Selesai
**Catatan kendala:**
Tidak ada.

## F.5 Penanganan Kesalahan Validasi
- Pemeriksaan kesalahan: `count($errors) > 0`
- Session pesan kesalahan: `$_SESSION["form_errors"]`
- Session nilai masukan: `$_SESSION["old_input"]`
- Penghapusan pesan keberhasilan sebelumnya: `unset($_SESSION["status_validasi"])`
- Proses penyimpanan hanya dilanjutkan jika tidak terdapat kesalahan.
**Hasil pemeriksaan aktual:**
Percabangan penanganan hasil validasi disusun sebagai `if (count($errors) > 0) ... elseif
($aksiForm === "update") ... else`. Jika terdapat kesalahan, pesan kesalahan dan nilai
masukan disimpan ke session dan pesan keberhasilan sebelumnya dihapus. Cabang `elseif` untuk
aksi `update` disiapkan sebagai tempat proses UPDATE yang dikembangkan pada bagian G, sedangkan
kode INSERT untuk CREATE tetap dipertahankan pada cabang `else`. Proses UPDATE maupun CREATE
hanya dijalankan ketika `$errors` kosong.
**Status:** Selesai
**Catatan kendala:**
Tidak ada.

## G.1 Pemeriksaan Keberadaan Record

- Berkas: `index.php`
- Variabel kueri: `$sqlCek`
- Tabel: `tbl_kontak_2611500004`
- Kondisi pencarian: `WHERE id = ?`
- Variabel statement: `$stmtCek`
- Variabel hasil pemeriksaan: `$recordAda`
- Parameter: `$idUpdate`
- Tipe parameter: `i`

**Hasil pemeriksaan aktual:**
Pemeriksaan keberadaan record ditambahkan di dalam cabang `elseif ($aksiForm === "update")`,
menggantikan komentar placeholder. Kueri `SELECT id FROM tbl_kontak_2611500004 WHERE id = ?`
disiapkan dengan `mysqli_prepare()`, parameter `$idUpdate` diikat dengan tipe `i`, lalu
dijalankan. Hasilnya diambil dengan `mysqli_stmt_get_result()` dan `$recordAda` bernilai
`true` hanya jika `mysqli_num_rows()` menghasilkan tepat satu baris. Setelah itu hasil
dibebaskan dan statement ditutup.
**Status:** Selesai
**Catatan kendala:**
Tidak ada.

## G.2 Penyusunan Kueri UPDATE
- Nama tabel: `tbl_kontak_2611500004`
- Variabel kueri: `$sqlUpdate`
- Jumlah atribut yang diperbarui: 8
- Kondisi record: `WHERE id = ?`
- Penggabungan pilihan minat: `implode(", ", $minatValid)`
- Tipe parameter: belum diikat (dilakukan pada G.4)
**Hasil pemeriksaan aktual:**
Di dalam cabang `elseif ($aksiForm === "update")`, setelah pemeriksaan `$recordAda`, ditambahkan
percabangan: jika record tidak ditemukan, pesan kesalahan dan `$oldInput` disimpan ke session;
jika ditemukan, pilihan minat digabung dengan `implode(", ", $minatValid)` ke `$minat` dan
kueri `UPDATE` disusun pada `$sqlUpdate`. Kueri menggunakan satu tabel, memperbarui delapan
kolom (`nama`, `email`, `semester`, `tanggal`, `jenis_pesan`, `minat`, `prodi`, `pesan`), dan
memakai `WHERE id = ?`. Kueri belum disiapkan maupun dijalankan pada tahap ini.
**Status:** Selesai

## G.3 Persiapan Kueri UPDATE
- Fungsi: `mysqli_prepare()`
- Koneksi: `$koneksi`
- Kueri: `$sqlUpdate`
- Variabel statement: `$stmtUpdate`
**Hasil pemeriksaan aktual:**
[Sudah dimasukkan di index.php.]
**Status:** [Selesai]

## G.4 Pengikatan Parameter UPDATE
- Fungsi: `mysqli_stmt_bind_param()`
- Statement: `$stmtUpdate`
- String tipe: `ssisssssi`
- Jumlah parameter: 9
- Primary key: `$idUpdate`
**Hasil pemeriksaan aktual:**
[Jumlah parameter 9 dan sudah di masukkan di index.php]

**Status:** [Selesai]

## G.5 Eksekusi Kueri UPDATE
- Fungsi eksekusi: `mysqli_stmt_execute()`
- Statement: `$stmtUpdate`
- Pesan keberhasilan: `$_SESSION["status_validasi"]`
- Pesan kegagalan: `$_SESSION["form_errors"]`
- Pemertahanan nilai masukan: `$_SESSION["old_input"]`
- Penutupan statement: `mysqli_stmt_close()`
**Hasil pemeriksaan aktual:**
[Hasil pemeriksaan tidak ada galat yang di temukan semua sudah dimasukkan di index.php]

**Status:** [Selesai]

## G.6 Penanganan Hasil dan Kegagalan UPDATE
**Hasil pemeriksaan kode:**
- Record tidak ditemukan atau tidak dapat diperiksa: [Ditangani]
- Kueri UPDATE gagal disiapkan: [Ditangani]
- Eksekusi UPDATE gagal: [Ditangani]
- Eksekusi UPDATE berhasil: [Ditangani]
- Nilai masukan dipertahankan ketika gagal: [Ya]
- Statement ditutup: [Ya]
- Kode CREATE P13 tetap dipertahankan: [Ya]
**Catatan hasil pemeriksaan:**
[Tidak ada galat yang ditemukan, penanganan dan pesan kegagalan sudah di masukkan di index.php dan berhasil.]
**Status:** [Selesai]
**Catatan kendala:**
["Tidak ada".]

## H.1 Memahami Pola PRG

- Metode pengiriman formulir: POST
- Metode setelah redirect: GET
- Fungsi redirect: `header()`
- Penghentian pemrosesan: `exit`
- Penyimpanan pesan sementara: Session

**Hasil pemeriksaan aktual:**

- Formulir tambah dan edit memakai satu elemen `<form id="contactForm">` dengan `action="index.php"` dan `method="post"`.
- Pemrosesan POST berada di bagian atas `index.php`, di dalam blok `if ($_SERVER["REQUEST_METHOD"] === "POST")`, sebelum `<!doctype html>`. Dengan begitu `header()` dapat dipanggil sebelum ada keluaran HTML.
- Setiap cabang pemrosesan (validasi gagal, UPDATE, dan CREATE) berakhir pada `header("Location: index.php#contact");` yang langsung diikuti `exit;`, sehingga kode HTML tidak ikut dijalankan pada permintaan POST.
- Pesan hasil pemrosesan disimpan di `$_SESSION["form_errors"]`, `$_SESSION["status_validasi"]`, dan `$_SESSION["old_input"]`. Setelah redirect, nilai tersebut diambil pada permintaan GET lalu dihapus dengan `unset()`.
- Pada tahap ini tujuan redirect masih satu, yaitu `index.php#contact`. Pembedaan tujuan berdasarkan hasil UPDATE akan dikerjakan pada H.2.
- Tidak ada perubahan kode pada H.1.

**Status:** Selesai

## H.2 Penentuan Tujuan Redirect
- Variabel pemeriksaan: `$updateGagal`
- Kondisi: Aksi `update` dan terdapat pesan kesalahan.
- Tujuan ketika UPDATE gagal: `index.php?id={id}#contact`
- Tujuan ketika UPDATE berhasil: `index.php#contact`
- Fungsi redirect: `header()`
- Penghentian pemrosesan: `exit`
**Hasil pemeriksaan aktual:**
[Tidak adda galat yang ditemukan, pesan update sudah dimasukkan di index,php.]

**Status:** [Selesai]
**Catatan kendala:**
["Tidak ada".]

## H.3 Pemertahanan Konteks Edit
**Hasil pemeriksaan kode:**
- Kondisi kegagalan UPDATE: [Sesuai/Belum sesuai]
- Primary key disertakan pada tujuan redirect ketika gagal: [Ya]
- Tujuan redirect ketika gagal: `index.php?id={id}#contact`
- Tujuan redirect ketika berhasil: `index.php#contact`
**Catatan hasil pemeriksaan:**
[Tidak ada galat yang ditemukan, Tujuan redirect ketika gagal: `index.php?id={id}#contact`, Tujuan redirect ketika berhasil: `index.php#contact`]

**Status:** [Selesai]

## H.4 Penampilan Flash Message
- Variabel pesan kesalahan: `$errors`
- Variabel pesan keberhasilan: `$statusValidasi`
- Tampilan pesan kesalahan: `form - feedback - error`
- Tampilan pesan keberhasilan: `form - feedback - success`
- Fungsi penanganan keluaran: `bersihkan()`
**Hasil pemeriksaan aktual:**
- Pesan kesalahan: [Tersedia]
- Pesan keberhasilan: [Tersedia]
- Posisi pesan: [Sebelum formulir]
**Status:** [Selesai]

## I.1 Penyimpanan Nilai Masukan ke Session

**Hasil pemeriksaan kode:**
- Validasi gagal: Tersedia
- Record tidak ditemukan: Tersedia
- Kueri UPDATE gagal disiapkan: Tersedia
- Eksekusi UPDATE gagal: Tersedia
**Catatan hasil pemeriksaan:**
Pada `index.php`, `$_SESSION["old_input"] = $oldInput;` ditemukan pada keempat kondisi kegagalan di cabang pemrosesan POST: validasi gagal (`count($errors) > 0`), record tidak ditemukan (`!$recordAda`), kegagalan `mysqli_prepare()` untuk UPDATE, dan kegagalan `mysqli_stmt_execute()` untuk UPDATE. Penyimpanan tidak ditambahkan di luar kondisi kegagalan. Pada kondisi aksi tidak valid dan ID tidak valid, proses langsung dihentikan dengan `exit` sehingga `$oldInput` tidak disimpan (untuk ID tidak valid, `old_input` dikosongkan).

**Status pemeriksaan:** Sesuai
**Catatan kendala:**
Tidak ada.

## I.2 Pengambilan Nilai Masukan dari Session
**Hasil pemeriksaan kode:**
- Pengambilan `$oldInput`: Sesuai
- Deklarasi `$hasOldInput`: Sesuai
- Penghapusan `$_SESSION["old_input"]`: Sesuai
- Urutan penempatan kode: Sesuai
**Catatan hasil pemeriksaan:**
`$hasOldInput = isset($_SESSION["old_input"]);` ditambahkan tepat setelah pengambilan `$oldInput` dan sebelum `unset($_SESSION["old_input"])`. Ketiganya berada sebelum penentuan `$nilaiForm` dan `$minatForm`.
**Status pemeriksaan:** Sesuai
**Catatan kendala:**
Tidak ada.

## I.3 Penentuan Sumber Nilai Formulir
**Hasil pemeriksaan kode:**
- `$nilaiForm` menggunakan `$dataEdit` ketika record ditemukan dan tidak terdapat old input: Sesuai
- `$nilaiForm` menggunakan `$oldInput` ketika old input tersedia: Sesuai
- `$minatForm` menggunakan sumber nilai yang sesuai: Sesuai
**Catatan hasil pemeriksaan:**
Deklarasi `$nilaiForm` diubah menjadi `($recordDitemukan && !$hasOldInput) ? $dataEdit : $oldInput`, dan deklarasi `$minatForm` diubah dengan kondisi yang sama. Dengan perubahan ini formulir edit menampilkan data dari basis data ketika belum ada masukan sebelumnya, dan menampilkan masukan terakhir pengguna ketika proses validasi atau UPDATE gagal. Kedua deklarasi berada setelah pengambilan nilai session dan deklarasi `$hasOldInput`.
**Status pemeriksaan:** Sesuai
**Catatan kendala:**
Tidak ada.

## I.4 Pengujian Pemertahanan Nilai Formulir

**Data record yang diuji:**

- ID record: [isi ID record yang Anda uji]
- Nama: [isi nama record yang Anda uji]

**Hasil pengujian:**

| Elemen formulir      | Hasil tampilan |
| -------------------- | -------------- |
| Nama                 | Sesuai         |
| Email                | Sesuai         |
| Semester             | Sesuai         |
| Tanggal              | Sesuai         |
| Radio jenis pesan    | Sesuai         |
| Checkbox minat       | Sesuai         |
| Select program studi | Sesuai         |
| Pesan                | Sesuai         |

**Catatan hasil pengujian:**
Record dibuka melalui tautan Edit dan seluruh elemen formulir menampilkan data awal sesuai record. Kemudian nilai semester diubah menjadi `0` dan perubahan dikirim. Aplikasi menampilkan pesan "Semester harus berupa angka 1 sampai 14." dan kembali ke formulir edit record yang sama. Nilai masukan yang dikirim sebelumnya, termasuk semester `0`, ditampilkan kembali, dan pilihan radio, checkbox, serta select tetap sesuai.
**Status pengujian:** Berhasil
**Catatan kendala:**
Tidak ada.

## I.5 Pengujian Primary Key dan Record Tidak Ditemukan
**Hasil pengujian primary key tidak valid:**
- ID yang diuji: [isi nilai ID, misalnya 0 atau -90]
- Pesan kesalahan: Ditampilkan
- Formulir: Tidak diblokir
**Hasil pengujian record tidak ditemukan:**
- ID yang diuji: [isi ID positif yang tidak memiliki record]
- Pesan kesalahan: Ditampilkan
- Formulir edit: Ditampilkan
- Tombol Simpan Perubahan: Tidak ditampilkan
**Catatan hasil pengujian:**
Halaman dibuka dengan parameter ID yang tidak valid dan aplikasi menampilkan pesan "ID data tidak valid.". Pada permintaan GET formulir tetap tampil karena pemblokiran formulir (`$blokirForm`) hanya diaktifkan ketika permintaan POST membawa primary key yang tidak valid. Halaman juga dibuka dengan ID positif yang tidak memiliki record, dan aplikasi menampilkan pesan "Data dengan ID tersebut tidak ditemukan.". Pada kondisi ini formulir tidak mengirimkan aksi maupun primary key, dan tombol Simpan Perubahan tidak ditampilkan.
**Status pengujian:** Berhasil
**Catatan kendala:**
Tidak ada.

## J.1 Memastikan Pemisahan Aksi Formulir

**Hasil pemeriksaan formulir tambah:**

- Nilai `aksi`: tambah
- Primary key: Tidak dikirimkan

**Hasil pemeriksaan formulir edit:**

- Nilai `aksi`: update
- Primary key: [isi ID record yang diperiksa, misalnya 1]

**Hasil pemeriksaan record tidak ditemukan:**

- Aksi UPDATE: Tidak dikirimkan
- Primary key UPDATE: Tidak dikirimkan

**Catatan hasil pemeriksaan:**

Pemeriksaan dilakukan melalui Developer Tools pada elemen `#contactForm`. Pada mode tambah terdapat input tersembunyi `aksi` bernilai `tambah` tanpa input `id`. Pada mode edit dengan record yang ditemukan terdapat input `aksi` bernilai `update` dan input `id` yang sesuai dengan record yang dipilih. Pada mode edit dengan record yang tidak ditemukan, kedua input tersebut tidak ditampilkan.

**Status:** Selesai

## J.2 Memastikan Formulir Edit Berdasarkan Record

**Hasil pemeriksaan record ditemukan:**

- Data awal formulir: Ditampilkan
- Tombol Simpan Perubahan: Ditampilkan
- Tautan Batal: Ditampilkan

**Hasil pemeriksaan record tidak ditemukan:**

- Pesan data tidak ditemukan: Ditampilkan
- Tombol pengiriman formulir: Tidak ditampilkan

**Hasil pemeriksaan mode tambah:**

- Tombol Kirim: Ditampilkan
- Tombol Batal: Ditampilkan

**Catatan hasil pengujian:**

Pada record yang ditemukan, formulir menampilkan data awal, tombol Simpan Perubahan, dan tautan Batal yang mengarah ke `index.php#contact`. Pada ID positif yang tidak memiliki record, aplikasi menampilkan pesan "Data dengan ID tersebut tidak ditemukan." dan tidak menampilkan tombol pengiriman maupun input tersembunyi `aksi` dan `id`. Pada mode tambah, tombol Kirim dan Batal tetap ditampilkan.

**Status:** Selesai
- Kondisi penampilan: `if (!$blokirForm)`
- Pengujian kondisi normal: Formulir ditampilkan
- Pengujian sementara `$blokirForm = true`: [Formulir disembunyikan/Tidak]
- Setelah perintah sementara dihapus: [Formulir ditampilkan/Tidak]
- Perintah pengujian sementara: Sudah dihapus

**Catatan hasil pengujian:**

Kondisi `<?php if (!$blokirForm): ?>` ditambahkan tepat sebelum elemen `<form id="contactForm">` dan `<?php endif; ?>` tepat setelah `</form>`. Pada kondisi normal formulir tambah ditampilkan. Ketika perintah sementara `$blokirForm = true;` ditambahkan setelah pengambilan nilai session, formulir tidak ditampilkan sedangkan daftar data kontak tetap tampil. Setelah perintah sementara dihapus, formulir ditampilkan kembali.
**Status:** Selesai

## J.4 Memverifikasi Hasil UPDATE melalui READ

**Data record yang diuji:**

- ID record: [1]
- Nama sebelum UPDATE: [Joevrell cleonaldo liong]
- Nama setelah UPDATE: [Liong]

**Hasil pengujian:**

- Proses UPDATE: Berhasil
- Pesan keberhasilan: Ditampilkan
- Data terbaru pada READ: Ditampilkan
- Kesesuaian data hasil READ: Sesuai

**Catatan hasil pengujian:**
Daftar data kontak menampilkan nilai terbaru pada record tersebut, record lain tidak berubah, dan data tetap ada setelah halaman dimuat ulang.Record dengan ID [isi ID] dibuka melalui tautan Edit, lalu atribut [sebutkan atribut yang diubah, misalnya nama dan pesan] diubah dan dikirim melalui tombol Simpan Perubahan. Setelah redirect, aplikasi menampilkan pesan "Perubahan data berhasil disimpan.". contoh pesan : mantap jadi gk mantap, berhasil
**Status:** Berhasil
**Catatan kendala:**
Tidak ada.
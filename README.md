# Panduan Penggunaan Sistem Sosio-Nobull

Panduan ini menjelaskan penggunaan Sosio-Nobull untuk Guru Bimbingan dan Konseling (Guru BK) dan Siswa, mulai dari pendaftaran/akses akun sampai penggunaan fitur utama. Nama atau letak menu dapat berubah jika aplikasi diperbarui.

<!-- Screenshot: gunakan akun demo dan data fiktif; jangan tampilkan kata sandi, NISN asli, kronologi nyata, atau data pribadi siswa. -->

## Daftar isi

1. [Persiapan dan akses akun](#1-persiapan-dan-akses-akun)
2. [Panduan Guru BK](#2-panduan-guru-bk)
3. [Panduan Siswa](#3-panduan-siswa)
4. [Kendala umum](#4-kendala-umum)

## 1. Persiapan dan akses akun

### Peran pengguna

- **Guru BK** mendaftarkan akun Guru BK, melengkapi profil sekolah, menyiapkan data guru/kelas/siswa, membuka periode asesmen, dan menindaklanjuti hasil serta pengaduan.
- **Siswa** tidak mendaftar sendiri. Akun Siswa dibuat oleh Guru BK melalui menu **Data Siswa**. Siswa masuk menggunakan NISN dan mengisi kuesioner atau mengirim laporan.

### Mendaftar sebagai Guru BK

1. Buka alamat Sosio-Nobull yang diberikan sekolah/pengelola aplikasi.
2. Pada halaman masuk, pilih **Daftar Akun Baru**.
3. Isi nama lengkap, email aktif, kata sandi, dan konfirmasi kata sandi. Gunakan petunjuk aturan kata sandi yang tampil pada formulir.
4. Pilih **Daftar Akun Guru BK**. Email yang didaftarkan menjadi username untuk masuk.
5. Setelah pendaftaran berhasil, masuk dengan email dan kata sandi tadi.
6. Lengkapi **Profil Sekolah** seperti dijelaskan pada bagian [Profil Sekolah](#21-melengkapi-profil-sekolah).

Pendaftaran dari halaman publik ini menghasilkan akun Guru BK. Akun Siswa dibuat oleh Guru BK. Jika email sudah terdaftar atau ada kolom yang tidak valid, perbaiki sesuai pesan validasi pada formulir.

<!-- Screenshot: halaman Daftar Akun Guru BK dan halaman Masuk. Samarkan alamat email jika menggunakan data nyata. -->

### Masuk, navigasi, dan keluar

1. Buka halaman masuk.
2. Masukkan username dan kata sandi:
   - Guru BK: email yang digunakan saat mendaftar.
   - Siswa: NISN yang diberikan Guru BK.
3. Pilih **Masuk Sekarang**. Sistem membuka dashboard berdasarkan peran akun.
4. Gunakan menu navigasi di sisi halaman untuk berpindah fitur. Dashboard juga menyediakan ringkasan dan pintasan ke fitur utama.
5. Untuk mengakhiri sesi, buka menu akun pengguna lalu pilih **Keluar/Log out**.

Guru BK yang belum mengaitkan akun dengan profil sekolah akan diarahkan untuk menyiapkan **Profil Sekolah** sebelum mengakses fitur pengelolaan sekolah.

### Kredensial awal Siswa

- Username akun Siswa adalah **NISN**.
- Jika Siswa ditambahkan melalui formulir, tanggal lahir wajib diisi dan kata sandi awalnya adalah tanggal lahir dalam format **DDMMYYYY**. Contoh: 14 Mei 2007 menjadi `14052007`.
- Jika ditambahkan melalui impor, tanggal lahir yang tersedia menghasilkan kata sandi dengan format yang sama. Jika tanggal lahir kosong, kata sandi awal memakai NISN.
- Impor ulang dengan NISN yang sama memperbarui kata sandi akun mengikuti data pada file impor. Pastikan tanggal lahir pada file benar sebelum mengimpor ulang.

Berikan kredensial secara pribadi, bukan melalui grup umum. Karena kata sandi awal berasal dari data yang dapat diketahui orang lain, anjurkan siswa untuk tidak membagikannya. Jika siswa kehilangan akses, arahkan ke Guru BK/pengelola aplikasi untuk pemeriksaan atau bantuan reset.

## 2. Panduan Guru BK

### 2.1 Melengkapi Profil Sekolah

1. Buka menu **Profil Sekolah**.
2. Isi **NPSN** dan **Nama Sekolah**; keduanya wajib. NPSN harus berupa angka.
3. Lengkapi informasi lain bila tersedia, seperti instansi/jenjang, wilayah, alamat, kode pos, telepon, email, dan situs web.
4. Unggah logo sekolah bila diperlukan. Format yang diterima: JPEG, PNG, JPG, atau WEBP; ukuran maksimal 2 MB.
5. Tinjau kembali isian lalu simpan.

Profil ini dipakai untuk identitas dan personalisasi dokumen/laporan BK. Pastikan sekolah yang tertera benar sebelum memasukkan data lainnya.

<!-- Screenshot: menu Profil Sekolah dan formulir profil dengan data contoh yang fiktif. -->

### 2.2 Menyiapkan Data Guru

1. Buka **Data Guru**.
2. Tambahkan nama guru. NIP dan mata pelajaran dapat diisi bila tersedia.
3. Simpan, lalu pastikan nama guru muncul di daftar.
4. Gunakan tombol edit untuk memperbaiki data dan hapus hanya jika data memang tidak lagi diperlukan.

Data guru digunakan sebagai pilihan pada nominasi guru di kuesioner Siswa. Sebaiknya data guru sudah tersedia sebelum asesmen dibuka.

### 2.3 Menyiapkan Data Kelas

1. Buka **Data Kelas**.
2. Masukkan nama kelas, misalnya `X IPA 1`.
3. Pilih wali kelas jika data guru sudah tersedia. Wali kelas bersifat opsional.
4. Simpan dan periksa daftar kelas.
5. Untuk mengubah nama kelas atau wali kelas, gunakan tombol edit pada baris kelas terkait.

Nama kelas pada file impor Siswa harus sama persis dengan nama kelas yang telah dibuat. Jika tidak cocok, siswa dapat terimpor tanpa terhubung ke kelas yang dimaksud.

### 2.4 Menambahkan Siswa satu per satu

1. Buka **Data Siswa**.
2. Isi formulir **Tambah Siswa Baru**:
   - Nama lengkap.
   - NISN (wajib dan harus unik).
   - NIS (opsional).
   - Jenis kelamin (`L` atau `P`).
   - Tanggal lahir (wajib).
   - Kelas (opsional, pilih dari kelas yang sudah dibuat).
3. Periksa kembali NISN dan tanggal lahir karena keduanya terkait akses akun.
4. Pilih tombol simpan/tambah dan pastikan siswa muncul pada daftar.
5. Berikan username NISN dan kata sandi awal secara pribadi kepada Siswa. Format kata sandi dijelaskan pada bagian [Kredensial awal Siswa](#kredensial-awal-siswa).

Jika NISN sudah terdaftar, sistem menolak pembuatan data baru dengan NISN yang sama. Periksa daftar siswa terlebih dahulu.

### 2.5 Mengimpor banyak Siswa

1. Dari halaman **Data Siswa**, pilih unduh template impor.
2. Buka template dan pertahankan nama kolom. Kolom yang digunakan:
   - `nama`
   - `nisn`
   - `nis`
   - `jenis_kelamin`
   - `tanggal_lahir`
   - `nama_kelas`
3. Isi satu baris untuk setiap siswa. Kolom `nama` dan `nisn` harus tersedia agar baris diproses. Untuk `jenis_kelamin`, gunakan `L` atau `P`; jika kosong, sistem mengisinya sebagai `L`. Format tanggal yang disarankan `YYYY-MM-DD`. Nama kelas harus sama dengan nama di Data Kelas.
4. Simpan sebagai `.xlsx`, `.xls`, atau `.csv`. Ukuran berkas maksimal 10 MB.
5. Pilih **Import Excel**, pilih berkas, lalu mulai impor.
6. Impor berjalan di latar belakang. Tunggu indikator/status impor selesai, lalu tinjau daftar Siswa dan kelasnya.

Jika file tidak sesuai format atau tidak memiliki baris data yang dapat diproses, aplikasi menampilkan pesan kesalahan. Jangan mengunggah ulang sebelum mengecek hasil impor: NISN yang sama akan memperbarui data dan kata sandi akun tersebut.

<!-- Screenshot: tombol unduh template, contoh pengisian baris fiktif, dialog unggah, serta indikator proses impor. Pastikan NISN pada gambar adalah data dummy. -->

### 2.6 Membuat dan membuka Periode Asesmen

1. Buka menu **Periode Asesmen**.
2. Pilih **Tambah Periode**.
3. Isi judul periode, tanggal mulai, dan tanggal selesai. Tanggal selesai harus sama atau sesudah tanggal mulai.
4. Aktifkan periode jika ingin membuka kuesioner kepada Siswa.
5. Simpan dan periksa status serta tanggal periode pada daftar.
6. Untuk mengubah judul, tanggal, atau status, pilih edit. Untuk menghapus, pastikan dahulu bahwa periode tersebut memang tidak diperlukan.

Siswa dapat mengisi hanya jika periodenya aktif **dan** tanggal hari ini berada di antara tanggal mulai dan tanggal selesai. Dalam satu sekolah hanya satu periode dapat aktif; ketika periode lain diaktifkan, periode aktif sebelumnya dinonaktifkan. Pastikan jadwal sudah benar sebelum memberi tahu Siswa.

<!-- Screenshot: formulir Tambah Periode dan contoh daftar yang menampilkan periode aktif beserta tanggalnya. -->

### 2.7 Melihat hasil asesmen

1. Buka menu **Asesmen** setelah Siswa mulai mengirim kuesioner.
2. Gunakan daftar hasil untuk meninjau kategori indikasi, status risiko, periode, dan data terkait yang tersedia.
3. Pilih laporan individu untuk membuka informasi seorang siswa.
4. Pilih laporan kelas/sosiogram untuk meninjau pola pada tingkat kelas.
5. Gunakan halaman cetak laporan individu atau kelas bila perlu membuat salinan untuk keperluan sekolah.

Gunakan hasil sebagai bahan peninjauan dan tindak lanjut BK, bukan sebagai keputusan otomatis atau pengganti klarifikasi. Batasi akses dan penyebaran hasil karena memuat informasi sensitif.

<!-- Screenshot: daftar hasil asesmen, contoh laporan individu dan kelas menggunakan data dummy, serta tampilan cetak. -->

### 2.8 Meninjau dan menindaklanjuti pengaduan

1. Buka menu **Pelaporan Bullying** untuk melihat laporan yang masuk.
2. Baca tanggal kejadian, lokasi, kronologi, informasi pihak terkait, status, dan lampiran bila tersedia.
3. Buka detail laporan untuk mencatat tindak lanjut.
4. Ubah status sesuai kondisi:
   - **Menunggu Tinjauan**: belum ditinjau atau belum mulai ditangani.
   - **Dalam Proses BK**: sedang diverifikasi atau ditindaklanjuti.
   - **Selesai Penanganan**: tindak lanjut sudah diselesaikan.
5. Masukkan catatan penanganan/konseling yang relevan, lalu pilih simpan.
6. Tinjau kembali status dan catatan setelah perubahan tersimpan.

Siswa dapat menandai laporan sebagai anonim. Aplikasi menandainya sebagai laporan anonim, tetapi laporan tetap terkait dengan akun pengirim untuk ditampilkan di riwayat akun. Jaga kerahasiaan laporan dan catatan; bagikan hanya kepada pihak sekolah yang berwenang.

<!-- Screenshot: daftar pengaduan, detail laporan yang sudah disamarkan, dan bagian ubah status/catatan. Jangan gunakan kronologi atau nama nyata. -->

### 2.9 Dashboard dan Kasus Bullying

- **Dashboard** merangkum jumlah Siswa, kelas, dan laporan serta menampilkan pengaduan terbaru dan pintasan ke daftar laporan.
- **Kasus Bullying** menampilkan data kasus yang tersedia untuk ditinjau. Gunakan bersama hasil asesmen dan proses verifikasi BK; jangan menganggap indikator aplikasi sebagai penetapan final tanpa penanganan yang sesuai.
- **Data Guru, Data Siswa, Data Kelas, dan Periode Asesmen** menyediakan pencarian serta tindakan tambah, edit, atau hapus sesuai halaman. Periksa data dan konfirmasi sebelum menghapus.

## 3. Panduan Siswa

### 3.1 Masuk ke Portal Siswa

1. Buka alamat aplikasi yang diberikan sekolah.
2. Masukkan NISN pada kolom **NISN / Username / Email**.
3. Masukkan kata sandi awal yang diberikan Guru BK.
4. Pilih **Masuk Sekarang**. Jika login berhasil, dashboard Siswa terbuka.

Jika gagal masuk, periksa kembali NISN dan kata sandi. Pastikan tidak ada spasi yang ikut tersalin. Bila masih gagal, hubungi Guru BK dan minta pemeriksaan data akun; jangan mengirim kata sandi ke grup kelas.

<!-- Screenshot: formulir Masuk dengan NISN dan kata sandi contoh yang sepenuhnya fiktif. -->

### 3.2 Mengenali kondisi Dashboard Siswa

Dashboard menampilkan salah satu kondisi berikut:

- **Kuesioner tersedia**: periode sekolah sedang aktif dan masih dalam tanggal pengisian; formulir asesmen muncul.
- **Kuesioner selesai**: Siswa sudah mengirim kuesioner untuk periode tersebut. Dashboard menampilkan ucapan terima kasih serta akses ke fitur pengaduan dan edukasi.
- **Belum ada kuesioner aktif**: periode belum dibuka, belum memasuki tanggal mulai, atau sudah melewati tanggal selesai. Siswa dapat memeriksa kembali nanti atau bertanya kepada Guru BK.

<!-- Screenshot: contoh dashboard dengan kuesioner tersedia, selesai, dan belum aktif (gunakan data dummy). -->

### 3.3 Mengisi kuesioner

Isi berdasarkan pengalaman atau pengamatan yang benar. Jika tidak yakin, gunakan pilihan yang paling sesuai pada formulir; jangan menebak atau mengisi berdasarkan rumor.

1. **Baca pernyataan awal.** Tinjau keterangan tentang kerahasiaan dan penjelasan mengenai perundungan. Pilih **Lanjut** untuk berpindah tahap.
2. **Jawab pertanyaan penyaring.** Pertanyaan menanyakan pengalaman dalam tiga bulan terakhir. Pilih jawaban yang paling sesuai: tidak pernah, pernah satu atau dua kali, pernah berulang kali, atau tidak yakin.
3. **Lanjutkan sesuai jawaban.**
   - Jika memilih **Tidak pernah**, formulir melewati pertanyaan kategori dan langsung menuju nominasi.
   - Untuk jawaban lainnya, formulir menampilkan kategori pengalaman.
4. **Isi kategori yang relevan.** Kategori yang ditampilkan mencakup verbal, fisik, sosial/relasional, siber, ancaman/pemaksaan/perusakan, serta seksual/diskriminatif. Untuk kategori yang relevan, pilih teman sekelas bila memang diketahui; setelah itu jawab pertanyaan konfirmasi mengenai apakah tindakan tidak diinginkan, frekuensi, kesulitan membela diri, kemungkinan berulang, dampak, dan kondisi keselamatan.
5. **Gunakan pilihan kembali/berikutnya** untuk meninjau kategori. Jika tidak ada kategori yang relevan, lanjutkan tanpa memilih nama.
6. **Isi nominasi bila ada informasi yang ingin disampaikan.** Formulir dapat menanyakan teman yang menurut pengamatan membutuhkan bantuan, teman yang diduga melakukan tindakan, serta nominasi guru. Pilihan guru dapat disertai konteks kejadian. Isi sesuai pengetahuan sendiri dan jangan menggunakannya untuk bercanda atau membalas teman.
7. **Tinjau jawaban**, lalu pilih **Kirim Jawaban Kuesioner**. Tunggu sampai dashboard/halaman menyatakan kuesioner selesai.

Kuesioner hanya dapat dikirim satu kali untuk setiap periode. Setelah terkirim, jawaban tidak dapat dikirim ulang untuk periode yang sama. Bila ada kondisi yang membuat Siswa merasa tidak aman, segera cari bantuan orang dewasa tepercaya atau Guru BK; jangan menunggu sampai kuesioner selesai.

<!-- Screenshot: pernyataan awal, pertanyaan penyaring, contoh kategori dan nominasi, serta tombol kirim. Gunakan data fiktif dan jangan tampilkan jawaban siswa sebenarnya. -->

### 3.4 Membuat laporan pengaduan

1. Dari dashboard, pilih **Buat Laporan Pengaduan**. Tombol tersedia setelah kuesioner untuk periode aktif selesai. Jika tidak terlihat, hubungi Guru BK.
2. Isi **Tanggal Kejadian**, **Lokasi Kejadian**, dan **Kronologi Kejadian**. Tiga bagian tersebut wajib diisi.
3. Pilih **Terduga Pelaku** jika diketahui; bagian ini opsional.
4. Jika ingin, lampirkan foto atau PDF. Format yang diterima JPG, PNG, atau PDF; ukuran maksimal 2 MB.
5. Aktifkan **Kirim sebagai Laporan Anonim** bila ingin laporan ditandai anonim. Laporan tetap dapat dilihat pada riwayat akun pengirim.
6. Pilih **Kirim Laporan Pengaduan** dan tunggu konfirmasi berhasil.
7. Buka **Riwayat Laporanku** untuk memeriksa tanggal/lokasi laporan dan status penanganan:
   - **Menunggu Tinjauan**
   - **Dalam Proses BK**
   - **Selesai Penanganan**

Tuliskan fakta yang diketahui secara jelas, hindari menambahkan informasi yang belum dipastikan, dan jangan melampirkan konten yang tidak berkaitan. Jika ada bahaya langsung atau seseorang terancam, segera hubungi orang dewasa tepercaya/pihak sekolah secara langsung.

<!-- Screenshot: formulir pengaduan, opsi anonim, tombol kirim, dan contoh riwayat dengan data palsu. -->

### 3.5 Menggunakan Pusat Edukasi

1. Buka **Pusat Edukasi** dari dashboard.
2. Pilih atau baca informasi yang tersedia tentang jenis perundungan dan langkah mencari bantuan.
3. Gunakan informasi kontak/konseling yang ditampilkan pada halaman untuk mengetahui cara menghubungi pihak sekolah.

<!-- Screenshot: halaman Pusat Edukasi dan informasi bantuan. Pastikan nomor/kontak yang terlihat memang boleh dipublikasikan. -->

## 4. Kendala umum

| Kendala | Yang dapat dilakukan |
|---|---|
| Email Guru BK sudah digunakan saat daftar | Masuk dengan akun tersebut atau gunakan alamat email lain yang valid. |
| Tidak bisa masuk sebagai Guru BK | Pastikan menggunakan email pendaftaran. Jika lupa kata sandi, pilih **Lupa kata sandi?** dan ikuti instruksi email. |
| Tidak bisa masuk sebagai Siswa | Periksa NISN dan kata sandi awal. Hubungi Guru BK untuk memeriksa data akun dan tanggal lahir; jangan menebak berulang kali. |
| Profil sekolah belum dapat disimpan | Pastikan NPSN berisi angka dan nama sekolah diisi. Periksa format/ukuran logo jika mengunggahnya. |
| Kelas tidak muncul untuk Siswa | Pastikan kelas sudah dibuat dan siswa dipasangkan ke kelas tersebut. |
| Kuesioner tidak muncul | Minta Guru BK memeriksa status aktif dan rentang tanggal periode; pastikan Siswa belum mengirim pada periode yang sama. |
| Nama guru/teman tidak muncul di pilihan | Minta Guru BK memeriksa data Guru, data Siswa, NISN, dan penempatan kelas. |
| Impor tidak sesuai harapan | Periksa nama kolom, nilai `L`/`P`, format tanggal, kecocokan nama kelas, dan status proses. Periksa daftar sebelum mengimpor ulang karena NISN sama akan memperbarui akun/kata sandi. |
| Laporan belum terlihat di riwayat | Pastikan pengiriman menampilkan konfirmasi berhasil. Jika belum, laporkan kendala kepada Guru BK. |

Jika kendala berlanjut, hubungi Guru BK atau pengelola aplikasi sekolah dan sertakan nama menu serta pesan kesalahan yang terlihat. Jangan mengirim kata sandi atau isi laporan sensitif melalui grup.

<!--
## 5. Checklist screenshot

Untuk melengkapi panduan, screenshot berikut paling membantu:

- Pendaftaran Guru BK dan halaman masuk.
- Profil Sekolah.
- Data Guru, Data Kelas, tambah Siswa, serta impor/template.
- Tambah dan edit Periode Asesmen.
- Dashboard Siswa dalam setiap kondisi (tersedia, selesai, belum aktif).
- Tahapan utama kuesioner dan nominasi.
- Pengiriman pengaduan dan riwayat laporan.
- Daftar/detail pengaduan Guru BK dan pembaruan status.
- Hasil asesmen individu, kelas/sosiogram, dan tampilan cetak.
- Pusat Edukasi.

Gunakan resolusi yang cukup agar teks menu terbaca. Potong bagian yang tidak relevan, beri nomor/caption sesuai langkah, dan samarkan seluruh data pribadi. Jangan sertakan kata sandi, email pribadi, NISN asli, wajah siswa, isi pengaduan nyata, atau informasi sensitif lain tanpa izin yang sesuai.
-->

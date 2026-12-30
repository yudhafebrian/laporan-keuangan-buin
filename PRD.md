# PRD: Aplikasi Pencatatan & Pelaporan Pengeluaran Kantor

| | |
|---|---|
| **Klien** | Ibu Indri, Wakil Dekan 2 Fakultas Psikologi Unisba |
| **Pengguna utama** | Ibu Maya (asisten, penginput), Ibu Indri (pengelola dan pembaca laporan) |
| **Status dokumen** | Draf 1, berdasarkan prototipe HTML yang sudah diuji klien secara visual |
| **Bahasa antarmuka** | Indonesia (sehari-hari, tanpa istilah teknis) |

---

## 1. Latar belakang

Keuangan kantor dikelola dengan Excel manual. Alur sekarang:

1. Bu Maya mencatat **semua** pengeluaran di satu file Excel bulanan. Kolomnya hanya Tanggal, Uraian, Jumlah, dan Keterangan bebas (misalnya "ipf", "Siaran no 39,40", "rutin"). Belum ada Jenis dan Kategori, dan penulisannya belum rapi.
2. Bu Indri memindahkan **setiap baris** itu ke beberapa laporan rapi yang berbeda (IPF, Siaran), sambil menentukan jenis, kategori, atau kegiatannya.
3. Laporan tiap sumber dana dihitung manual: total anggaran, alokasi, terpakai, sisa.

Akibatnya waktu banyak terbuang, rawan salah klasifikasi, dan angka sisa anggaran tidak langsung terlihat.

## 2. Tujuan

1. **Satu pintu input.** Bu Maya memilih sumber dana, jenis, kategori, atau kegiatan saat mencatat. Tidak ada pemindahan manual lagi.
2. **Laporan otomatis.** Laporan Bu Indri langsung terhitung dari data yang masuk.
3. **Cross-check dua orang.** Bu Maya menginput, Bu Indri memeriksa dan memutuskan yang ragu.
4. **Sangat mudah dipakai oleh pengguna awam** (gaptek), terutama dari HP.

### Indikator keberhasilan
- Bu Indri tidak lagi memindahkan baris secara manual (0 baris dipindah).
- Mencatat satu pengeluaran selesai kurang dari 30 detik oleh Bu Maya setelah pelatihan singkat.
- Laporan akhir bulan bisa dilihat kapan saja tanpa menunggu rekap.
- Persentase catatan "belum yakin" yang menunggu keputusan Bu Indri menurun dari waktu ke waktu.

## 3. Pengguna dan peran

| Peran | Siapa | Hak akses |
|---|---|---|
| `staff` | Bu Maya | Catat, lihat, ubah riwayat tahun berjalan |
| `admin` | Bu Indri | Semua akses staff, plus: atur anggaran dan alokasi, kelola master data, putuskan catatan "belum yakin", tutup buku |

Login memakai akun Google, tanpa password baru. Hanya dua peran.

## 4. Aturan domain

### 4.1 Tiga sumber dana

| Sumber | Cara mengklasifikasi pengeluaran | Anggaran |
|---|---|---|
| **Yayasan IPF** | Jenis, lalu Kategori (dropdown bertingkat) | Total anggaran, dibagi ke 4 alokasi (persentase atau nominal) |
| **Siaran** (Universitas) | Nama Kegiatan | Total anggaran, plus alokasi per kegiatan (nominal, diisi manual) |
| **Praktikum** (Mahasiswa) | Jenis, lalu Kegiatan | **Belum ada referensi.** Daftar jenis dari klien, laporan menyusul |

### 4.2 IPF: alokasi, jenis, dan kategori

Empat alokasi anggaran (warna sesuai Excel klien). Persentase awal di Excel: 25 / 30 / 30 / 15.

| Warna | Alokasi | Jenis yang masuk |
|---|---|---|
| Oranye | Inventaris | Inventaris |
| Hijau | Tridarma | Tridarma |
| Biru | Tambahan Tunjangan Jabatan, Insentif, dan Kesejahteraan | Tunjangan Jabatan, Insentif, Kesejahteraan |
| Ungu | Operasional Pimpinan | Operasional Pimpinan |
| Abu-abu | *(di luar alokasi)* | Dana Talang |

Kategori per jenis:
- **Inventaris:** Inventaris
- **Tridarma:** Pendidikan dan Pengajaran, Penelitian, Pengabdian kepada Masyarakat, Seminar/Workshop, Akreditasi, Kemahasiswaan, Pengembangan SDM, Kerjasama Akademik, Promosi, Penunjang (ATK,etc), Penunjang (Konsumsi)
- **Tunjangan Jabatan / Insentif / Kesejahteraan** (daftar kategori yang sama, pemetaan pastinya belum diputuskan klien): Tambahan Tunjangan Struktural, Insentif, dan Kesejahteraan; Insentif; Tunjangan Penghasilan Tambahan (TPT); Tunjangan Hari Raya
- **Operasional Pimpinan:** Konsumsi dan Jamuan, Transportasi/BBM/Perawatan Kendaraan, Cinderamata, Sumbangan-sumbangan, Ta'ziyah dan Ta'niyah, Komunikasi, Operasional Lainnya
- **Dana Talang:** Dana Talang

> Klien sendiri belum memutuskan kategorisasi biru. Keputusan produk: **beri ruang mengisi bebas dulu**. Semua master data bisa ditambah dan diedit sendiri oleh Bu Indri.

### 4.3 Siaran
Anggaran terdiri dari **total anggaran** (satu angka) dan **alokasi per kegiatan** (satu angka per kegiatan, diisi manual). Contoh kegiatan di Excel: "Mengirimkan mahasiswa dalam berbagai kegiatan kreativitas…", "Program stadium general…", "Peningkatan publikasi hasil penelitian dan PkM…". Satu tahun bisa memuat **45 kegiatan atau lebih**.

### 4.4 Praktikum
Dari klien baru ada daftar **jenis**: Honorarium pembimbing, Honorarium panitia, Biaya bantuan penelitian, Konsumsi, Honor ujian, Panitia ujian. Daftar kegiatan di prototipe adalah **contoh karangan**. Struktur laporan menunggu referensi dari klien.

### 4.5 Dana Talang
Dana talangan untuk mahasiswa yang belum bisa membayar SPP. Secara prinsip bersifat pinjaman, **tidak mengurangi sisa anggaran**, dan sering diberi catatan "masuk ke kesejahteraan". Dicatat sebagai jenis tersendiri, dengan kolom catatan.

## 5. Aturan bisnis (wajib dipatuhi di kode)

| ID | Aturan |
|---|---|
| BR-01 | Catatan dengan status "belum yakin" **tidak ikut dihitung** di laporan dan masuk antrean Bu Indri. Laporan menampilkan banner jumlah dan nominalnya. |
| BR-02 | Dana Talang **tidak mengurangi** sisa anggaran. Ditampilkan sebagai catatan terpisah di laporan IPF. |
| BR-03 | Anggaran yang terlampaui **memberi peringatan, tidak memblokir** input (realitanya pengeluaran tetap terjadi). Bar progres dan angka sisa menjadi merah. |
| BR-04 | Alokasi IPF: **persentase adalah acuan**. Mengubah persentase membuat nominal mengikuti, mengubah nominal membuat persentase mengikuti. Kalau total anggaran berubah, nominal mengikuti persentase. Laporan memperingatkan kalau total persentase belum 100%. |
| BR-05 | Siaran: Anggaran tersedia = total anggaran − total terpakai. Alokasi per kegiatan tidak dipaksa berjumlah sama dengan total anggaran. |
| BR-06 | Pengeluaran masuk ke tahun anggaran berdasarkan **tanggalnya**. Setiap tahun mulai di tanggal tertentu dan berlaku sampai tahun berikutnya dimulai. Label tahun satu angka (contoh: 2026). |
| BR-07 | **Tutup buku**: tahun lama terkunci (tidak bisa tambah atau ubah pengeluaran dan anggaran). Tahun baru menyalin persentase alokasi IPF dan alokasi kegiatan Siaran dari tahun lama, dengan total anggaran baru diisi saat tutup buku. |
| BR-08 | Tutup buku boleh dibatalkan **hanya jika** tahun barunya belum punya pengeluaran. |
| BR-09 | Halaman laporan membuka **tahun berjalan** secara default. Tahun sebelumnya dilihat lewat pemilih tahun (hanya baca). |
| BR-10 | Satu pengeluaran bisa dibagi ke beberapa kegiatan (contoh di Excel: "Siaran no 20-21-24-27"). Total pembagian harus sama dengan total pengeluaran. |
| BR-11 | Data master (jenis, kategori, kegiatan) **dinonaktifkan, tidak dihapus**, supaya data lama tetap utuh. |
| BR-12 | Nota fisik tetap menjadi dokumen resmi. Foto nota hanya arsip dan pengingat, bersifat opsional. |
| BR-13 | Format: nominal `Rp1.234.567` (titik ribuan), tanggal `dd/mm/yyyy`, tanpa desimal. |

## 6. Ruang lingkup

### 6.1 Masuk MVP
- Login Google, dua peran
- Catat pengeluaran (3 sumber dana, "belum yakin", foto nota opsional, catatan)
- Riwayat (tabel, saringan, pencarian, ubah)
- Laporan IPF dan Siaran (anggaran dapat diedit), pemilih tahun, tutup buku
- Master data yang bisa ditambah dan diedit
- Import Excel Bu Maya yang sudah ada
- Jejak perubahan (audit log)

### 6.2 Setelah MVP
- Laporan Praktikum (menunggu referensi)
- Pembagian satu pengeluaran ke beberapa kegiatan (UI)
- Ekspor Excel dan PDF
- Saran klasifikasi otomatis dari riwayat (aturan sederhana), lalu opsional AI
- Pencatatan penerimaan dan arus kas Bu Maya (saat ini hanya catatan internal)

### 6.3 Di luar lingkup
- Sistem akuntansi penuh, pajak, dan integrasi bank
- Laporan pertanggungjawaban final untuk presentasi. Bu Indri tetap membuatnya sendiri dengan format berbeda
- Digitalisasi nota sebagai dokumen resmi

## 7. Kebutuhan fungsional

### FR-01 Catat pengeluaran *(Bu Maya)*
Satu layar, urutan isian: **Untuk apa**, **Berapa rupiah**, **Tanggal** (otomatis hari ini), **Dari dana mana** (tiga tombol besar), lalu klasifikasi sesuai sumber, foto nota (opsional), catatan (opsional).

Kriteria penerimaan:
- Nominal otomatis berformat titik ribuan saat diketik.
- IPF: dropdown Jenis, lalu Kategori yang menyesuaikan jenis. Siaran: dropdown Nama kegiatan. Praktikum: dropdown Jenis, lalu Kegiatan.
- Setiap dropdown punya opsi **"+ Tambah baru…"** yang menambah master data langsung dari form.
- Kotak **"Saya belum yakin masuk yang mana"** menyembunyikan dropdown klasifikasi dan menyimpan catatan sebagai "perlu dicek".
- Validasi dengan pesan ramah di bawah kolom yang salah. Layar menggulir ke kolom bermasalah.
- Tanggal di tahun yang sudah ditutup ditolak dengan pesan jelas.
- Foto bisa dari kamera atau galeri.

### FR-02 Riwayat *(Bu Maya dan Bu Indri)*
Tabel dengan baris diawali tanggal, terbaru di atas.

Kriteria penerimaan:
- Kolom menyesuaikan saringan sumber dana:
  - IPF: Tanggal, Jenis, Kategori, Keterangan, Nominal
  - Siaran: Tanggal, Nama kegiatan, Keterangan, Nominal
  - Praktikum: Tanggal, Jenis, Kegiatan, Keterangan, Nominal
  - Semua / Perlu dicek: Tanggal, Sumber dan klasifikasi, Keterangan, Nominal
- Saringan: bulan, sumber dana, "Perlu dicek Bu Indri". Pencarian mencakup keterangan, jenis, kategori, kegiatan, dan catatan.
- Ringkasan di atas: total yang tampil, jumlah catatan, jumlah yang perlu dicek.
- Di HP, tiap pengeluaran **maksimal sekitar 3 baris**: tanggal dan nominal, keterangan, lalu label klasifikasi. Seluruh baris bisa diketuk untuk mengubah.
- Catatan di tahun yang sudah ditutup tidak bisa diubah.

### FR-03 Laporan IPF *(Bu Indri)*
Kriteria penerimaan:
- Tiga kartu statistik: Total anggaran (bisa diubah), Terpakai (dan persentase), Sisa (dan persentase). Angka disingkat (misalnya "Rp1,39 M"). Angka lengkap tampil di layar lebar.
- Empat blok alokasi, masing-masing berisi: persentase terpakai, bar progres, Anggaran (dan persentasenya), Terpakai, Sisa, tombol **Ubah**.
- Panel "Ubah" alokasi punya dua kolom terhubung (Persentase dan Nominal) sesuai BR-04.
- Banner untuk catatan "belum yakin" (BR-01) dengan tombol menuju Riwayat yang sudah tersaring.
- Dana Talang tampil terpisah (BR-02).

### FR-04 Laporan Siaran *(Bu Indri)*
Kriteria penerimaan:
- Tiga kartu statistik: Total anggaran (bisa diubah), Terpakai, Tersedia.
- Tabel kegiatan **turun ke bawah** (bukan grid): Nama kegiatan, Alokasi, Terpakai, Sisa, persentase, Ubah, dengan bar progres tipis di bawah nama kegiatan. Baris **Total** di akhir.
- Alokasi per kegiatan diisi manual lewat panel Ubah. Kegiatan tanpa alokasi menampilkan "Belum diisi".
- Mobile: tiap kegiatan **dua baris** (nama dan tombol Ubah, lalu tiga angka berdampingan).
- Tidak ada teks keterangan tambahan di atas tabel.

### FR-05 Tahun anggaran dan tutup buku *(Bu Indri)*
Kriteria penerimaan:
- Pemilih tahun di atas laporan, default tahun berjalan, tahun lain berlabel "(ditutup)".
- Tombol **Tutup buku** (hanya di tahun berjalan) meminta: nama tahun baru (tebakan otomatis tahun +1), tanggal mulai, total anggaran IPF baru, total anggaran Siaran baru.
- Tautan "Batalkan tutup buku" sesuai BR-08.
- Tahun yang ditutup bersifat baca saja di Riwayat dan Laporan.

### FR-06 Master data *(Bu Indri)*
Kelola jenis, kategori, kegiatan, dan alokasi: tambah, edit, nonaktifkan (BR-11). Tampilan khusus belum ada di prototipe (sementara lewat "+ Tambah baru…").

### FR-07 Antrean "belum yakin" *(Bu Indri)*
Bu Indri membuka catatan "perlu dicek", memilih klasifikasi yang benar, dan catatan keluar dari antrean serta masuk hitungan laporan. Dicatat siapa dan kapan memutuskan.

### FR-08 Foto nota
Unggah dari kamera atau galeri, bisa lebih dari satu per pengeluaran, tampil sebagai penanda di Riwayat. Disimpan di storage.

### FR-09 Import data Excel
Unggah file Excel bulanan Bu Maya, sistem membuat draf catatan (status "belum yakin" bila klasifikasi tidak terdeteksi) untuk ditinjau sebelum disimpan.

### FR-10 Jejak perubahan
Setiap ubah atau hapus tercatat (siapa, kapan, sebelum, sesudah). Hapus bersifat lunak.

## 8. Kebutuhan non-fungsional

| Area | Kebutuhan |
|---|---|
| **Kemudahan** | Pengguna sangat awam. Bahasa sehari-hari, tombol besar (minimal 52px), huruf dasar 18px, layar konfirmasi, tidak ada istilah teknis. |
| **Responsif** | Mobile-first. Sidebar kiri yang bisa dilipat di desktop (breakpoint 900px), hamburger di mobile. Tabel menjadi kartu padat di bawah 700px. |
| **Tampilan** | Terang bernuansa sepia (nyaman di mata), mode gelap tersedia. Font Inter. Warna jenis konsisten dengan Excel klien. |
| **Aksesibilitas** | Fokus terlihat jelas, kontras memadai, label untuk semua input, aman untuk pembaca layar, hormati `prefers-reduced-motion`. |
| **Keamanan** | Login Google, akses per peran (RLS atau setara), data tidak publik, HTTPS, foto nota privat (URL bertanda tangan). |
| **Integritas data** | Nominal bilangan bulat (bigint, rupiah). Relasi dan CHECK constraint di database. Kunci tahun ditegakkan di database, bukan hanya UI. |
| **Kinerja** | Riwayat dan laporan terbuka kurang dari 2 detik untuk ±5.000 catatan per tahun. |
| **Pencadangan** | Backup harian otomatis dan ekspor data bisa dilakukan Bu Indri. |
| **Skala** | Ditujukan untuk 2 pengguna utama. Desain tetap memungkinkan menambah sumber dana, pengguna, dan tahun tanpa mengubah struktur tabel. |

## 9. Model data (ringkas)

Skema lengkap ada di `docs/schema.sql` (PostgreSQL). Prinsipnya: **tiga sumber dana memakai satu pola data**, sehingga sumber baru cukup ditambah sebagai baris data.

- `users`, `fiscal_years`, `funding_sources` (flag `uses_expense_type`, `uses_expense_category`, `uses_activity` menentukan dropdown yang tampil)
- Master: `budget_groups`, `expense_types` (`affects_budget` = false untuk Dana Talang), `expense_categories`, `activities`
- Anggaran: `budgets` (total per sumber dan tahun), `budget_allocations` (per kelompok atau per kegiatan; persentase atau nominal)
- Transaksi: `expenses` (header), `expense_lines` (klasifikasi, mendukung pembagian), `expense_attachments`, `audit_logs`
- View untuk layar: `v_expense_history` (Riwayat), `v_budget_summary` dan `v_budget_usage` (Laporan)

## 10. Status prototipe

Prototipe: **satu file HTML** (`docs/prototype/catat-pengeluaran-kantor.html`) dengan data di `localStorage` browser.

| Sudah ada | Belum ada |
|---|---|
| Catat 3 sumber dana, "belum yakin", tambah master data dari form | Login dan peran |
| Riwayat tabel (saringan, cari, ubah, hapus) | Database sungguhan |
| Laporan IPF dan Siaran, anggaran bisa diubah | Foto nota tersimpan permanen (sekarang hanya di memori) |
| Pemilih tahun, tutup buku, batal tutup buku | Antrean keputusan "belum yakin" untuk Bu Indri |
| Sidebar yang bisa dilipat, hamburger, mode gelap | Pembagian pengeluaran ke beberapa kegiatan |
| | Laporan Praktikum, ekspor Excel dan PDF, import Excel |
| | Halaman kelola master data |

## 11. Rekomendasi teknologi

| Lapisan | Pilihan | Alasan |
|---|---|---|
| Framework | **Next.js (App Router) + TypeScript** | Satu codebase untuk UI dan API, nyaman untuk vibecoding |
| Styling | **Tailwind CSS** + komponen sendiri | Token warna dari prototipe mudah dipindahkan |
| Database dan Auth | **Supabase (PostgreSQL)** | Cocok dengan skema yang sudah dirancang, login Google bawaan, RLS, storage untuk foto nota |
| Hosting | **Vercel** | Deploy otomatis dari Git |
| Validasi | **Zod** | Satu aturan validasi untuk form dan server |
| Pengujian | **Vitest** (logika hitung) dan **Playwright** (alur utama) | Perhitungan anggaran adalah inti kepercayaan |

Ini rekomendasi, bukan keputusan final. Alternatif yang masuk akal: Laravel atau Rails bila developer lebih familiar.

## 12. Roadmap

| Fase | Isi | Hasil |
|---|---|---|
| 0 | Validasi prototipe dengan Bu Maya dan Bu Indri, jawab pertanyaan terbuka | Daftar revisi |
| 1 | Fondasi: scaffold, skema DB, login Google, seed master data | Aplikasi kosong yang bisa login |
| 2 | Catat dan Riwayat sungguhan | Bu Maya bisa mulai mencatat |
| 3 | Laporan, anggaran, tahun anggaran, tutup buku | Bu Indri bisa melihat laporan otomatis |
| 4 | Foto nota, antrean "belum yakin", audit log, import Excel | Alur cross-check dua orang lengkap |
| 5 | Ekspor Excel/PDF, laporan Praktikum, pembagian pengeluaran, kelola master data | Fitur lengkap |

## 13. Risiko

| Risiko | Penanganan |
|---|---|
| Klien belum memutuskan kategorisasi (biru) dan struktur Praktikum | Master data fleksibel, bisa diubah sendiri. Jangan hardcode daftar di kode |
| Pengguna gaptek menolak sistem baru | Tampilan mengikuti kebiasaan Excel (warna, istilah), pelatihan singkat, mulai paralel dengan Excel |
| Data Excel lama berantakan | Fitur import dengan tinjauan, opsi "belum yakin" |
| Angka laporan dipertanyakan | Aturan hitung eksplisit (BR-01 sampai BR-10), uji otomatis, jejak audit |
| Kehilangan data | Backup otomatis, hapus lunak, ekspor |

## 14. Pertanyaan terbuka untuk klien

1. **Kapan tanggal mulai tahun anggaran?** (kalender, tahun ajaran, atau lainnya). Menentukan tanggal default saat tutup buku.
2. **Pemetaan kategori biru:** kategori mana masuk Tunjangan Jabatan, Insentif, atau Kesejahteraan? (Saat ini dibuka bebas.)
3. **Praktikum:** apa struktur anggarannya dan seperti apa format laporan yang diinginkan?
4. Apakah ada **pihak luar** (auditor, yayasan) yang meminta format laporan tertentu?
5. Perlu **mencatat penerimaan** (termin) di sistem, atau tetap catatan internal Bu Maya?
6. Arti label lama di Excel (*rutin, Senat, Seminar, Prolog, LP3U, non dpp*) dan tab "Mata Kuliah Non DPP": apakah perlu masuk sistem? (Sementara diabaikan.)
7. Berapa **jumlah transaksi per bulan**, dan siapa saja yang kelak ikut memakai?
8. Siapa pemilik **hosting dan data**, dan bagaimana kebijakan backup yang diinginkan?

## Lampiran A. Contoh data dari Excel

- IPF: `6/11/2026 | Dana Talang | Dana Talang | Pinjaman Robi | Rp2.500.000`, `5/25/2026 | Tridarma | Akreditasi | Rapat Monitoring BPMF | Rp900.000`
- Siaran: kegiatan "Mengirimkan perwakilan untuk lomba PKM, Ormawa dan kewirausahaan sesuai program Dikti" dengan alokasi Rp15.000.000, terpakai Rp15.641.050, sisa **−Rp641.050**
- Catatan bulanan Bu Maya: `8/1/2026 | Honor Panitia Seminar Tem 2 | Rp5.876.500 | Seminar`

## Lampiran B. Angka referensi dari Excel klien

| Sumber | Total anggaran | Catatan |
|---|---|---|
| IPF | Rp1.385.887.500 | Alokasi 25% / 30% / 30% / 15%. Tridarma terpakai 105,90%, Operasional Pimpinan 104,56% |
| Siaran | Rp1.298.500.000 | Tersedia Rp877.220.316, terpakai Rp421.279.684 |

Angka ini dipakai sebagai data awal di prototipe dan cocok untuk pengujian hasil perhitungan.

===

Update fitur praktikum 30-12-2026
Brief PRDnya:
Tambahkan menu praktikum di html terakhir yang sudah kamu buat, di dalam menu praktikum itu ada submenu dalam bentuk tab yaitu daftar mahasiswa, list praktikum, dan tagihan, tab daftar mahasiswa berisi list nama siswa dan tahun angkatan, tab list praktikum berisi nama praktikum, biaya, dan tahun angkatan yang di assign, bisa single bisa multiple, lalu tab tagihan berisi invoice tagihan praktikum per mahasiswa sesuai praktikum dia yang terkait, defaultnya kosong, tapi ada tombol 'terbitkan invoice' yang kalau di klik akan ter generate tagihan invoice seluruh mahasiswa sesuai praktikum tapi dengan nominal biaya praktikum yang sudah dikurangi kode unik 1-999 secara random agar setiap siswa nominalnya acak untuk kemudahan cek mutasi masuk. Ketika klik terbitkan tagihan, bisa memilih praktikum mana yang akan di terbitkan sesuai angkatannya, ada halaman konfirmasi list siswa nya, bisa mengeluarkan atau menambahkan siswa dari angkatan lain juga misal kasus remedial, saya sempat konsultasi ke AI dan dia memberikan PRD ini:

# PRD: Modul Tagihan Praktikum (Web App)

## Tujuan
Admin dapat mengelola peserta praktikum, menerbitkan invoice, dan mencocokkan
pembayaran dari mutasi bank lewat nominal unik.
Pengguna adalah admin yang awam teknologi: UI harus sederhana, berbahasa
Indonesia, dengan label jelas dan konfirmasi sebelum aksi penting.

## Navigasi
Menu "Praktikum" dengan 3 tab: Daftar Mahasiswa, List Praktikum, Tagihan.

## Tab 1: Daftar Mahasiswa
- Tabel: NIM (unik), Nama, Tahun Angkatan
- Tambah, edit, nonaktifkan, cari, filter angkatan

## Tab 2: List Praktikum
- Field: Nama, Biaya, Periode (mis. Ganjil 2026/2027),
  Angkatan (bisa lebih dari satu)
- Bisa diinput sejak awal tahun atau mendekati jadwal
- Tombol "Peserta (n)" membuka panel samping:
  - Mahasiswa aktif dari angkatan terpilih otomatis masuk
  - Admin bisa mengeluarkan mahasiswa
  - Admin bisa menambah mahasiswa angkatan lain (remedial/perbaikan),
    diberi label "Tambahan"

## Tab 3: Tagihan
- Default kosong, ada penjelasan singkat dan tombol "Terbitkan Tagihan"
- Tabel: No. Invoice, NIM, Nama, Praktikum, Total Biaya, Kode Unik,
  Nominal Transfer, Status (Belum Bayar/Lunas/Dibatalkan), Tanggal Terbit
- Cari berdasarkan nama atau nominal transfer; filter periode dan status
- Aksi: Lihat Detail, Tandai Lunas (dengan opsi urungkan), Batalkan

## Flow Terbitkan Tagihan
Langkah 1: pilih Periode, lalu centang praktikum (tidak ada yang tercentang
otomatis). Tampilkan jumlah peserta terpilih.
Langkah 2: periksa daftar mahasiswa yang belum ditagih. Admin bisa hilangkan
centang (dilewati kali ini), atau tambah mahasiswa.
Tampilkan jumlah invoice dan total, lalu konfirmasi "Terbitkan".

## Aturan Bisnis
1. Satu invoice per mahasiswa per penerbitan, gabungan praktikum yang dipilih.
2. Nominal Transfer = Total Biaya - Kode Unik (acak 1-999).
3. Nominal Transfer harus unik di antara semua invoice Belum Bayar.
4. Mahasiswa tidak boleh ditagih dua kali untuk praktikum yang sama pada
   periode yang sama.
5. Susulan memakai flow yang sama; hanya yang belum ditagih yang muncul.
6. Invoice terbit tidak berubah walau biaya atau peserta diedit.
7. Invoice tidak dihapus, hanya Dibatalkan. Setelah batal, mahasiswa bisa
   ditagih lagi. Invoice Lunas tidak bisa dibatalkan.

## Kriteria Selesai
- Susulan tidak menghasilkan invoice dobel
- Tidak ada nominal transfer kembar pada invoice Belum Bayar
- Peserta remedial bisa ditagih bersama angkatan lain
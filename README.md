# Catat Pengeluaran Kantor

Aplikasi web untuk mencatat dan melaporkan pengeluaran kantor **Wakil Dekan 2 Fakultas Psikologi Unisba**. Menggantikan Excel manual dengan satu pintu input, laporan otomatis, dan pemeriksaan dua orang.

- **Bu Maya** (asisten) memasukkan pengeluaran lewat satu form.
- **Bu Indri** (Wadek 2) melihat laporan anggaran yang terhitung otomatis dan memutuskan catatan yang meragukan.

> **Status:** prototipe UI (satu file HTML, data di `localStorage`). Backend belum ada. Lihat [`docs/PRD.md`](docs/PRD.md) untuk kebutuhan lengkap.

---

## Daftar isi
1. [Gambaran singkat](#gambaran-singkat)
2. [Struktur repo](#struktur-repo)
3. [Menjalankan prototipe](#menjalankan-prototipe)
4. [Memulai versi sungguhan](#memulai-versi-sungguhan)
5. [Aturan domain yang tidak boleh dilanggar](#aturan-domain-yang-tidak-boleh-dilanggar)
6. [Glosarium Indonesia ke Inggris](#glosarium-indonesia-ke-inggris)
7. [Panduan UI dan desain](#panduan-ui-dan-desain)
8. [Peta prototipe ke database](#peta-prototipe-ke-database)
9. [Panduan vibecoding](#panduan-vibecoding)
10. [Konvensi kode](#konvensi-kode)
11. [Roadmap](#roadmap)

---

## Gambaran singkat

Tiga sumber dana dengan format catatan berbeda, tetapi memakai **satu pola data**:

| Sumber | Klasifikasi saat input | Anggaran |
|---|---|---|
| **Yayasan IPF** | Jenis, lalu Kategori | Total dibagi ke 4 alokasi (persen atau nominal) |
| **Siaran** (Universitas) | Nama kegiatan | Total, plus alokasi per kegiatan (nominal) |
| **Praktikum** (Mahasiswa) | Jenis, lalu Kegiatan | Menunggu referensi dari klien |

Tiga halaman utama (menu sidebar): **Catat baru**, **Riwayat**, **Laporan**.

Fitur penting yang sudah ada di prototipe:
- Opsi **"Saya belum yakin"**: catatan masuk antrean Bu Indri dan belum dihitung di laporan.
- **Tahun anggaran** satu angka (2026, 2027, …) dengan **tutup buku** yang mengunci tahun lama.
- Dropdown bisa **"+ Tambah baru…"** langsung dari form.
- Laporan peringatan, bukan pemblokiran, saat anggaran terlampaui.

## Struktur repo

Susunan yang disarankan:

```
.
├─ README.md
├─ docs/
│  ├─ PRD.md                          # kebutuhan produk (sumber kebenaran)
│  ├─ schema.sql                      # skema PostgreSQL (simpan dari desain database)
│  └─ prototype/
│     └─ catat-pengeluaran-kantor.html   # prototipe UI (acuan tampilan dan perilaku)
├─ supabase/
│  ├─ migrations/                     # migrasi SQL berurutan
│  └─ seed.sql                        # data awal (sumber dana, jenis, kategori)
├─ src/
│  ├─ app/                            # halaman: catat, riwayat, laporan
│  ├─ components/                     # komponen UI
│  ├─ lib/                            # format rupiah, hitung anggaran, tahun anggaran
│  └─ server/                         # query dan aksi ke database
└─ tests/                             # uji hitung anggaran dan alur utama
```

## Menjalankan prototipe

Prototipe adalah satu file HTML mandiri.

1. Buka `docs/prototype/catat-pengeluaran-kantor.html` di browser (klik dua kali, atau ekstensi *Live Server* di VS Code).
2. Data contoh dari Excel klien sudah terisi. Semua perubahan tersimpan di `localStorage` browser (kunci `catat-pengeluaran-v1`).
3. Untuk mengembalikan data awal: DevTools, Application, Local Storage, hapus kunci tersebut, lalu muat ulang.

Catatan perilaku prototipe:
- Foto nota hanya ada di memori, hilang saat halaman ditutup.
- Prototipe mendeteksi tampilan sesuai lebar layar: sidebar dilipat di ≥900px, hamburger di bawahnya, tabel menjadi kartu padat di bawah 700px.
- Tombol "Mode gelap" ada di dasar sidebar.

## Memulai versi sungguhan

Rekomendasi tumpukan teknologi (alasan lengkap di PRD bagian 11):
**Next.js (App Router) + TypeScript + Tailwind + Supabase (PostgreSQL, Auth Google, Storage) + Vercel.**

```bash
# 1. Buat proyek
npx create-next-app@latest catat-pengeluaran --typescript --tailwind --app --src-dir
cd catat-pengeluaran

# 2. Dependensi
npm i @supabase/supabase-js @supabase/ssr zod
npm i -D vitest @playwright/test

# 3. Supabase lokal (butuh Docker)
npx supabase init
npx supabase start
# salin docs/schema.sql ke supabase/migrations/<timestamp>_init.sql, lalu:
npx supabase db reset
```

Variabel lingkungan (`.env.local`, **jangan di-commit**):

```
NEXT_PUBLIC_SUPABASE_URL=...
NEXT_PUBLIC_SUPABASE_ANON_KEY=...
SUPABASE_SERVICE_ROLE_KEY=...      # hanya di server
```

Login Google diaktifkan di dashboard Supabase (Authentication, Providers). Batasi hanya email yang terdaftar di tabel `users`.

## Aturan domain yang tidak boleh dilanggar

Ringkasan dari PRD bagian 5. **Jangan ubah tanpa persetujuan klien.**

1. Catatan "belum yakin" **tidak dihitung** di laporan. Tampilkan banner jumlah dan nominalnya.
2. **Dana Talang** tidak mengurangi sisa anggaran. Tampil terpisah di laporan IPF.
3. Anggaran terlampaui = **peringatan (merah)**, bukan blokir input.
4. Alokasi IPF: **persentase adalah acuan**. Ubah persen, nominal ikut. Ubah nominal, persen ikut. Total anggaran berubah, nominal mengikuti persen.
5. Siaran: Tersedia = Total anggaran − Terpakai. Alokasi per kegiatan diisi manual dan tidak dipaksa berjumlah sama dengan total.
6. Pengeluaran masuk ke tahun berdasarkan **tanggal**. Tahun berlaku sampai tahun berikutnya dimulai.
7. **Tutup buku** mengunci tahun lama (pengeluaran dan anggaran), menyalin persen alokasi dan alokasi kegiatan ke tahun baru. Boleh dibatalkan hanya jika tahun baru belum punya pengeluaran. Penguncian ditegakkan **di database** (trigger), bukan hanya di UI.
8. Data master **dinonaktifkan, tidak dihapus**.
9. Nominal = bilangan bulat rupiah (`bigint`). Tampil `Rp1.234.567`. Tanggal `dd/mm/yyyy`.
10. Jangan **hardcode** daftar jenis, kategori, atau kegiatan di kode. Semua dari master data (klien masih akan mengubahnya).

## Glosarium Indonesia ke Inggris

Teks antarmuka berbahasa Indonesia. **Nama di kode dan database berbahasa Inggris.**

| Istilah UI | Nama di kode / database |
|---|---|
| Sumber dana | `funding_source` (kode `ipf`, `siaran`, `praktikum`) |
| Alokasi anggaran (kelompok IPF) | `budget_group` |
| Jenis | `expense_type` |
| Kategori | `expense_category` |
| Kegiatan | `activity` |
| Pengeluaran / Catatan | `expense` (header), `expense_line` (rincian klasifikasi) |
| Keterangan | `description` |
| Catatan | `notes` |
| Total anggaran | `budgets.total_amount` |
| Alokasi | `budget_allocation` |
| Terpakai / Sisa / Tersedia | `used_amount` / `remaining_amount` |
| Tahun anggaran | `fiscal_year` |
| Tutup buku | `fiscal_years.closed_at` |
| Belum yakin / Perlu dicek | `expense_lines.needs_review` |
| Foto nota | `expense_attachment` |
| Dana Talang | `expense_types.affects_budget = false` |

## Panduan UI dan desain

Acuan visual ada di prototipe HTML. Prinsip utama: **pengguna sangat awam**, jadi sederhana, besar, dan ramah.

- Tombol dan kolom isian minimal **52px**, huruf dasar **18px**, font **Inter**.
- Bahasa sehari-hari. Pesan galat ramah, di bawah kolom yang salah.
- Tema terang bernuansa **sepia** (tidak silau), mode gelap tersedia.
- Navigasi: sidebar kiri yang bisa dilipat (desktop), hamburger (mobile). Judul halaman di bar atas.
- Riwayat: tabel di desktop, **kartu padat 3 baris** di mobile. Laporan Siaran: tabel turun ke bawah (tidak boleh grid).

### Token warna (dari prototipe)

| Token | Terang | Gelap |
|---|---|---|
| `--bg` | `#EFE5CF` | `#0F1420` |
| `--surface` | `#F8F1E0` | `#181F2E` |
| `--ink` | `#3A3125` | `#EEF1F7` |
| `--muted` | `#6B5E4C` | `#A3ADC2` |
| `--line` | `#D3C5A6` | `#364160` |
| `--brand` | `#2D6A5C` | `#7AA0FF` |
| `--danger` | `#A33A2B` | `#FF8F85` |
| `--warn` (bg / teks) | `#F3DFA8` / `#654000` | `#4A3510` / `#FFD58A` |

Warna label jenis (mengikuti Excel klien): **oranye** Inventaris, **hijau** Tridarma, **biru** Tunjangan/Insentif/Kesejahteraan, **ungu** Operasional Pimpinan, **abu-abu** Dana Talang.

## Peta prototipe ke database

Struktur data di prototipe (`localStorage`) dan padanannya:

| Prototipe | Database |
|---|---|
| `S.entries[]` (`date`, `desc`, `amount`, `sumber`, `jenis`, `kat`, `keg`, `pjenis`, `unsure`, `note`) | `expenses` + `expense_lines` |
| `S.years[]` (`label`, `start`, `total`, `v`, `sia`, `sa`) | `fiscal_years` + `budgets` + `budget_allocations` |
| `years[].v` (persen 4 alokasi IPF) | `budget_allocations.percentage` per `budget_group` |
| `years[].sa` (nominal per kegiatan Siaran) | `budget_allocations.amount` per `activity` |
| `JENIS`, `KEG0`, `PRAK0`, `PRAKJ` (daftar bawaan) | tabel master + `seed.sql` |
| `S.katX`, `S.kegX`, `S.prakX`, `S.pjX` (tambahan pengguna) | baris baru di tabel master |
| `unsure: true` | `expense_lines.needs_review = true` |
| `fyOf(date)` | fungsi `fiscal_year_of(date)` di database |
| Tampilan Riwayat | view `v_expense_history` |
| Kartu dan tabel Laporan | view `v_budget_summary`, `v_budget_usage` |

Logika hitung di prototipe (`renderReport`, `stats`, `siaTable`) adalah **referensi perilaku** untuk dipindahkan ke query SQL dan fungsi di `src/lib`.

## Panduan vibecoding

Cara kerja yang disarankan saat memakai asisten AI (Claude Code, Cursor, Copilot) di VS Code.

### Prinsip
1. **Kerja kecil, satu fitur per sesi.** Satu fitur = satu cabang Git = satu permintaan jelas.
2. **Selalu beri konteks:** lampirkan `docs/PRD.md`, `docs/schema.sql`, dan bagian prototipe yang relevan. Jangan biarkan AI menebak aturan domain.
3. **Prototipe adalah spesifikasi visual dan perilaku.** Minta AI *meniru* tampilan dan alurnya, bukan merancang ulang.
4. **Aturan hitung diuji dulu.** Tulis uji Vitest untuk logika anggaran sebelum membuat layarnya.
5. **Commit sering.** Tinjau diff sebelum menerima.
6. **Jangan biarkan AI mengubah aturan domain** (bagian di atas) atau skema tanpa kamu setujui.

### Isi `CLAUDE.md` / `AGENTS.md` yang disarankan

Simpan di akar repo supaya asisten AI otomatis membacanya:

```md
# Konteks proyek
Aplikasi pencatatan pengeluaran kantor Wadek 2 Fakultas Psikologi Unisba.
Baca docs/PRD.md dan docs/schema.sql sebelum mengubah apa pun.

# Aturan
- UI berbahasa Indonesia sehari-hari. Kode dan nama tabel berbahasa Inggris.
- Pengguna sangat awam: tombol besar (min 52px), huruf 18px, pesan galat ramah.
- Jangan hardcode jenis/kategori/kegiatan. Ambil dari master data.
- Nominal = bigint rupiah. Format Rp1.234.567. Tanggal dd/mm/yyyy.
- Jangan ubah aturan bisnis BR-01..BR-13 di PRD tanpa konfirmasi.
- Penguncian tahun ditegakkan di database (trigger), bukan hanya UI.
- Acuan tampilan: docs/prototype/catat-pengeluaran-kantor.html
- Tulis uji untuk logika hitung anggaran di src/lib.
```

### Urutan pengerjaan yang disarankan

| # | Tugas | Hasil yang bisa dicek |
|---|---|---|
| 1 | Scaffold proyek, pasang Supabase, jalankan skema dan seed | Tabel dan data master ada |
| 2 | Login Google dan peran `admin`/`staff` | Hanya email terdaftar yang masuk |
| 3 | Layout: sidebar bisa dilipat, hamburger, mode gelap | Mirip prototipe |
| 4 | **Catat baru** (tanpa foto) | Data tersimpan di database |
| 5 | **Riwayat** (tabel, saringan, ubah) | Sama dengan prototipe |
| 6 | Logika hitung anggaran + **uji Vitest** | Uji lulus untuk kasus di PRD Lampiran B |
| 7 | **Laporan** IPF dan Siaran, pemilih tahun | Angka cocok dengan Excel klien |
| 8 | Ubah anggaran dan alokasi (panel) | Persen dan nominal sinkron |
| 9 | Tutup buku + trigger penguncian | Tahun lama tidak bisa diubah |
| 10 | Foto nota (Storage) | Tampil di Riwayat |
| 11 | Antrean "belum yakin" untuk Bu Indri | Catatan masuk hitungan setelah diputuskan |
| 12 | Import Excel, audit log, ekspor | Fase 4 sampai 5 PRD |

### Contoh prompt

**Fitur baru**
```
Baca docs/PRD.md (FR-01) dan docs/schema.sql. Buat halaman "Catat baru" di
src/app/catat/page.tsx. Tiru tampilan dan perilaku prototipe di
docs/prototype/catat-pengeluaran-kantor.html (bagian #vCatat). Dropdown Jenis,
Kategori, dan Kegiatan harus diambil dari database (bukan hardcode). Simpan ke
tabel expenses dan expense_lines. Validasi dengan Zod. Pesan galat dalam bahasa
Indonesia. Jangan ubah skema.
```

**Logika hitung**
```
Tulis fungsi di src/lib/budget.ts yang menghitung terpakai dan sisa per alokasi
IPF sesuai aturan BR-01, BR-02, BR-04 di PRD. Buat uji Vitest dengan data:
total Rp1.385.887.500, alokasi 25/30/30/15, Tridarma terpakai Rp440.279.502
(harus 105,90%). Jalankan uji sampai lulus.
```

**Perbaikan UI**
```
Di Riwayat versi mobile, satu pengeluaran harus maksimal 3 baris: (1) tanggal
dan nominal, (2) keterangan, (3) label klasifikasi. Seluruh baris bisa diketuk
untuk mengubah. Samakan dengan prototipe. Jangan menambah tombol baru.
```

### Definisi selesai (per fitur)
- Berjalan di desktop **dan** layar HP (±375px).
- Tidak ada teks teknis yang terlihat pengguna.
- Aturan domain terkait lolos uji.
- Aksesibel dasar: bisa dioperasikan dengan keyboard, label terisi, fokus terlihat.
- Tidak ada rahasia di Git.

## Konvensi kode

- **TypeScript** ketat. Validasi masukan dengan **Zod**.
- Komponen kecil dan satu tanggung jawab. Logika hitung ada di `src/lib`, bukan di komponen.
- Tanggal disimpan sebagai `date` (tanpa jam). Hati-hati zona waktu. Jangan memakai `toISOString()` untuk tanggal lokal.
- Format rupiah dan tanggal lewat satu fungsi bersama (`formatRupiah`, `formatDate`).
- Query tampilan lewat **view** database, hindari menghitung total di sisi klien.
- Pesan commit singkat dan jelas (misalnya `feat: halaman riwayat berbentuk tabel`).

## Roadmap

| Fase | Isi |
|---|---|
| 0 | Validasi prototipe dengan Bu Maya dan Bu Indri, jawab pertanyaan terbuka |
| 1 | Fondasi: scaffold, skema DB, login Google, seed master |
| 2 | Catat dan Riwayat sungguhan |
| 3 | Laporan, anggaran, tahun anggaran, tutup buku |
| 4 | Foto nota, antrean "belum yakin", audit log, import Excel |
| 5 | Ekspor Excel/PDF, laporan Praktikum, pembagian pengeluaran, kelola master data |

Pertanyaan yang masih terbuka untuk klien ada di [`docs/PRD.md`](docs/PRD.md) bagian 14. Yang paling memengaruhi kode: **tanggal mulai tahun anggaran**, **pemetaan kategori biru**, dan **struktur laporan Praktikum**.

## Lisensi dan data

Proyek privat untuk klien. Data keuangan bersifat rahasia, jangan unggah data asli ke repositori publik.

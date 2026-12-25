
```sql
-- ============================================================
-- SKEMA DATABASE: Pencatatan & Pelaporan Pengeluaran Kantor (PostgreSQL)
-- Nama tabel pakai Inggris snake_case, padanan istilah Indonesia ada di komentar.
-- Nominal rupiah disimpan sebagai bigint (tanpa desimal).
-- Ide utama: 3 sumber dana berbeda format, tapi memakai SATU pola data.
-- Sumber baru cukup ditambah sebagai baris data, tanpa ubah struktur tabel.
-- ============================================================

-- ---------- PENGGUNA ----------
create table users (
  id          bigint generated always as identity primary key,
  name        text not null,
  email       text not null unique,                       -- login Google
  role        text not null check (role in ('admin','staff')),  -- admin = Bu Indri, staff = Bu Maya
  is_active   boolean not null default true,
  created_at  timestamptz not null default now()
);

-- ---------- TAHUN ANGGARAN ----------
create table fiscal_years (
  id          bigint generated always as identity primary key,
  label       text not null unique,                       -- '2026'
  start_date  date not null unique,                       -- berlaku sampai start_date tahun berikutnya (tahun pertama pakai tanggal sangat awal)
  closed_at   timestamptz,                                -- null = tahun berjalan, terisi = tutup buku (terkunci)
  closed_by   bigint references users(id)
);

-- ---------- SUMBER DANA (IPF, Siaran, Praktikum, dst) ----------
create table funding_sources (
  id                     bigint generated always as identity primary key,
  code                   text not null unique,            -- 'ipf' | 'siaran' | 'praktikum'
  name                   text not null,
  uses_expense_type      boolean not null default false,  -- form menampilkan dropdown Jenis?
  uses_expense_category  boolean not null default false,  -- form menampilkan dropdown Kategori?
  uses_activity          boolean not null default false,  -- form menampilkan dropdown Kegiatan?
  sort_order             int not null default 0,
  is_active              boolean not null default true
);

-- ---------- MASTER KLASIFIKASI (diatur Bu Indri, bisa tambah/edit/nonaktifkan) ----------
-- Alokasi anggaran IPF: Inventaris, Tridarma, Tunjangan/Insentif/Kesejahteraan, Operasional Pimpinan
create table budget_groups (
  id                 bigint generated always as identity primary key,
  funding_source_id  bigint not null references funding_sources(id),
  name               text not null,
  sort_order         int not null default 0,
  is_active          boolean not null default true,
  unique (funding_source_id, name)
);

-- Jenis. Beberapa jenis bisa masuk satu alokasi (Tunjangan Jabatan, Insentif, Kesejahteraan -> 1 alokasi biru)
create table expense_types (
  id                 bigint generated always as identity primary key,
  funding_source_id  bigint not null references funding_sources(id),
  budget_group_id    bigint references budget_groups(id), -- null = tidak masuk alokasi apa pun
  name               text not null,
  affects_budget     boolean not null default true,       -- false untuk Dana Talang (tidak mengurangi sisa anggaran)
  sort_order         int not null default 0,
  is_active          boolean not null default true,
  unique (funding_source_id, name),
  unique (id, funding_source_id)                          -- untuk FK gabungan di expense_lines
);

-- Kategori = anak dari Jenis. Kategori yang dipakai bersama beberapa jenis disalin per jenis.
create table expense_categories (
  id               bigint generated always as identity primary key,
  expense_type_id  bigint not null references expense_types(id),
  name             text not null,
  sort_order       int not null default 0,
  is_active        boolean not null default true,
  unique (expense_type_id, name)
);

-- Kegiatan (Siaran dan Praktikum). Bisa 45+ per tahun.
create table activities (
  id                 bigint generated always as identity primary key,
  funding_source_id  bigint not null references funding_sources(id),
  fiscal_year_id     bigint references fiscal_years(id),  -- null = berlaku semua tahun
  code               text,                                -- nomor kegiatan, mis. 'Siaran no 39'
  name               text not null,
  sort_order         int not null default 0,
  is_active          boolean not null default true,
  unique (funding_source_id, fiscal_year_id, name),
  unique (id, funding_source_id)
);

-- ---------- ANGGARAN (diisi Bu Indri, per tahun) ----------
-- Total anggaran per sumber dana per tahun
create table budgets (
  id                 bigint generated always as identity primary key,
  fiscal_year_id     bigint not null references fiscal_years(id),
  funding_source_id  bigint not null references funding_sources(id),
  total_amount       bigint not null default 0 check (total_amount >= 0),
  unique (fiscal_year_id, funding_source_id)
);

-- Alokasi: IPF -> per budget_group (pakai percentage), Siaran/Praktikum -> per activity (pakai amount)
-- Persentase jadi acuan, jadi saat total anggaran berubah nominal ikut menyesuaikan.
create table budget_allocations (
  id               bigint generated always as identity primary key,
  fiscal_year_id   bigint not null references fiscal_years(id),
  budget_group_id  bigint references budget_groups(id),
  activity_id      bigint references activities(id),
  percentage       numeric(7,4) check (percentage between 0 and 100),
  amount           bigint check (amount >= 0),
  check (num_nonnulls(budget_group_id, activity_id) = 1),  -- tepat satu target
  check (num_nonnulls(percentage, amount) = 1)             -- tepat satu isian
);
create unique index ux_alloc_group    on budget_allocations (fiscal_year_id, budget_group_id) where budget_group_id is not null;
create unique index ux_alloc_activity on budget_allocations (fiscal_year_id, activity_id)     where activity_id is not null;

-- ---------- PENGELUARAN (diinput Bu Maya) ----------
-- Header: apa yang dibayar. id dipakai sebagai nomor transaksi di nota fisik.
create table expenses (
  id              bigint generated always as identity primary key,
  fiscal_year_id  bigint not null references fiscal_years(id),   -- diisi otomatis dari spent_on
  spent_on        date not null,
  description     text not null,                                  -- Keterangan
  total_amount    bigint not null check (total_amount > 0),
  notes           text,                                           -- mis. 'dana talang, masuk kesejahteraan'
  created_by      bigint references users(id),
  updated_by      bigint references users(id),
  created_at      timestamptz not null default now(),
  updated_at      timestamptz not null default now(),
  deleted_at      timestamptz                                     -- hapus lunak, data tidak hilang
);
create index ix_expenses_year_date on expenses (fiscal_year_id, spent_on desc) where deleted_at is null;

-- Rincian klasifikasi. Kasus biasa = 1 baris per pengeluaran.
-- Kalau satu nota dibagi ke beberapa kegiatan ('Siaran no 20-21-24-27'), tinggal tambah baris.
-- Aturan app: SUM(amount) semua line = expenses.total_amount.
create table expense_lines (
  id                   bigint generated always as identity primary key,
  expense_id           bigint not null references expenses(id) on delete cascade,
  funding_source_id    bigint references funding_sources(id),     -- null hanya jika needs_review
  expense_type_id      bigint,
  expense_category_id  bigint references expense_categories(id),  -- app memvalidasi kategori milik jenis tsb
  activity_id          bigint,
  amount               bigint not null check (amount > 0),
  needs_review         boolean not null default false,            -- 'Saya belum yakin, tanyakan Bu Indri'
  reviewed_by          bigint references users(id),
  reviewed_at          timestamptz,
  note                 text,
  foreign key (expense_type_id, funding_source_id) references expense_types (id, funding_source_id),  -- jenis harus milik sumber dana yang sama
  foreign key (activity_id,     funding_source_id) references activities    (id, funding_source_id),  -- kegiatan harus milik sumber dana yang sama
  check (needs_review or funding_source_id is not null)
);
create index ix_lines_expense  on expense_lines (expense_id);
create index ix_lines_source   on expense_lines (funding_source_id, expense_type_id, activity_id);
create index ix_lines_review   on expense_lines (id) where needs_review;

-- Foto nota (boleh banyak per pengeluaran)
create table expense_attachments (
  id           bigint generated always as identity primary key,
  expense_id   bigint not null references expenses(id) on delete cascade,
  file_url     text not null,
  file_name    text,
  mime_type    text,
  uploaded_by  bigint references users(id),
  created_at   timestamptz not null default now()
);

-- Jejak perubahan (siapa mengubah apa), diisi trigger atau aplikasi
create table audit_logs (
  id          bigint generated always as identity primary key,
  table_name  text not null,
  record_id   bigint not null,
  action      text not null check (action in ('insert','update','delete')),
  old_data    jsonb,
  new_data    jsonb,
  changed_by  bigint references users(id),
  changed_at  timestamptz not null default now()
);
create index ix_audit_record on audit_logs (table_name, record_id);

-- ---------- ATURAN OTOMATIS: tahun anggaran & kunci tutup buku ----------
create function fiscal_year_of(d date) returns bigint language sql stable as
$$ select id from fiscal_years where start_date <= d order by start_date desc limit 1 $$;

create function expenses_before_write() returns trigger language plpgsql as $$
begin
  new.fiscal_year_id := fiscal_year_of(new.spent_on);
  if new.fiscal_year_id is null then
    raise exception 'Tanggal di luar tahun anggaran manapun';
  end if;
  if exists (select 1 from fiscal_years where id = new.fiscal_year_id and closed_at is not null) then
    raise exception 'Tahun anggaran sudah ditutup';
  end if;
  new.updated_at := now();
  return new;
end $$;
create trigger trg_expenses_before_write before insert or update on expenses
  for each row execute function expenses_before_write();

-- ---------- VIEW UNTUK MENU RIWAYAT & LAPORAN ----------
-- Dasar perhitungan: baris yang dihitung ke anggaran
-- (belum dihapus, sudah diklasifikasi, bukan Dana Talang)
create view v_counted_lines as
select e.fiscal_year_id, e.spent_on, l.funding_source_id, l.expense_type_id,
       l.activity_id, t.budget_group_id, l.amount
from expense_lines l
join expenses e on e.id = l.expense_id and e.deleted_at is null
left join expense_types t on t.id = l.expense_type_id
where not l.needs_review and coalesce(t.affects_budget, true);

-- Riwayat: 1 baris = 1 line, siap ditampilkan sebagai tabel (saring per sumber, bulan, perlu dicek)
create view v_expense_history as
select e.id as expense_id, l.id as line_id, e.fiscal_year_id, e.spent_on, e.description, e.notes,
       l.amount, l.needs_review,
       s.code as source_code, s.name as source_name,
       t.name as type_name, c.name as category_name,
       a.code as activity_code, a.name as activity_name,
       (select count(*) from expense_attachments x where x.expense_id = e.id) as attachment_count
from expense_lines l
join expenses e on e.id = l.expense_id and e.deleted_at is null
left join funding_sources   s on s.id = l.funding_source_id
left join expense_types     t on t.id = l.expense_type_id
left join expense_categories c on c.id = l.expense_category_id
left join activities        a on a.id = l.activity_id;

-- Laporan ringkasan: kartu Total anggaran / Terpakai / Sisa per sumber dana per tahun
create view v_budget_summary as
select b.fiscal_year_id, b.funding_source_id, b.total_amount,
       coalesce(sum(cl.amount), 0)                       as used_amount,
       b.total_amount - coalesce(sum(cl.amount), 0)      as remaining_amount
from budgets b
left join v_counted_lines cl
       on cl.fiscal_year_id = b.fiscal_year_id and cl.funding_source_id = b.funding_source_id
group by b.id;

-- Laporan rincian: alokasi IPF (per budget_group) dan tabel kegiatan Siaran/Praktikum (per activity)
create view v_budget_usage as
with x as (
  select ba.fiscal_year_id, s.id as funding_source_id, ba.budget_group_id, ba.activity_id,
         coalesce(g.name, act.name) as item_name,
         coalesce(ba.amount, round(b.total_amount * ba.percentage / 100)) as allocated_amount,
         coalesce(sum(cl.amount), 0) as used_amount
  from budget_allocations ba
  left join budget_groups g on g.id = ba.budget_group_id
  left join activities act  on act.id = ba.activity_id
  join funding_sources s    on s.id = coalesce(g.funding_source_id, act.funding_source_id)
  join budgets b            on b.fiscal_year_id = ba.fiscal_year_id and b.funding_source_id = s.id
  left join v_counted_lines cl
         on cl.fiscal_year_id = ba.fiscal_year_id
        and ((ba.budget_group_id is not null and cl.budget_group_id = ba.budget_group_id)
          or (ba.activity_id     is not null and cl.activity_id     = ba.activity_id))
  group by ba.id, s.id, g.name, act.name, b.total_amount
)
select x.*, allocated_amount - used_amount as remaining_amount,
       round(used_amount * 100.0 / nullif(allocated_amount, 0), 2) as used_percent
from x;

-- ---------- CONTOH DATA AWAL ----------
insert into funding_sources (code, name, uses_expense_type, uses_expense_category, uses_activity, sort_order) values
  ('ipf',       'Yayasan IPF',           true,  true,  false, 1),
  ('siaran',    'Siaran (Universitas)',  false, false, true,  2),
  ('praktikum', 'Praktikum (Mahasiswa)', true,  false, true,  3);

insert into budget_groups (funding_source_id, name, sort_order)
select fs.id, g.name, g.ord
from funding_sources fs,
     (values ('Inventaris',1), ('Tridarma',2), ('Tunjangan, Insentif, dan Kesejahteraan',3), ('Operasional Pimpinan',4)) g(name, ord)
where fs.code = 'ipf';

-- 3 jenis biru masuk 1 alokasi yang sama
insert into expense_types (funding_source_id, budget_group_id, name)
select bg.funding_source_id, bg.id, t.type_name
from budget_groups bg
join (values ('Inventaris','Inventaris'), ('Tridarma','Tridarma'),
             ('Tunjangan Jabatan','Tunjangan, Insentif, dan Kesejahteraan'),
             ('Insentif','Tunjangan, Insentif, dan Kesejahteraan'),
             ('Kesejahteraan','Tunjangan, Insentif, dan Kesejahteraan'),
             ('Operasional Pimpinan','Operasional Pimpinan')) t(type_name, group_name)
  on t.group_name = bg.name;

-- Dana Talang: di luar alokasi, tidak mengurangi sisa anggaran
insert into expense_types (funding_source_id, budget_group_id, name, affects_budget)
select id, null, 'Dana Talang', false from funding_sources where code = 'ipf';
```

Pemetaan ke prototipe:

- **Form Catat:** isi dropdown dibaca dari `funding_sources` (flag `uses_*` menentukan dropdown yang tampil), `expense_types`, `expense_categories`, dan `activities`.
- **Menu Riwayat:** satu query ke `v_expense_history`, disaring `source_code`, bulan, atau `needs_review`.
- **Menu Laporan:** kartu statistik dari `v_budget_summary`, kartu alokasi IPF dan tabel kegiatan Siaran dari `v_budget_usage`.
- **Tutup buku:** isi `fiscal_years.closed_at`. Trigger otomatis mengunci pengeluaran di tahun itu.

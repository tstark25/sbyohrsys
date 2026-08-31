# HR System

Aplikasi web HR sederhana — manajemen karyawan, absensi, cuti, dan penggajian.

> **PENTING — Baca ini kalau kamu sebelumnya sudah pernah `migrate dev` dengan versi project yang lebih lama:**
> Folder `prisma/migrations` di versi ini di-**reset total** (migrasi manual sebelumnya dihapus) karena beberapa migrasi tulisan tangan sempat tidak 100% cocok dengan konvensi penamaan constraint Prisma, menyebabkan Prisma mendeteksi "drift" dan minta bikin migrasi tambal-sulam terus-menerus.
>
> **Kalau kamu melihat prompt "We need to reset the public schema... All data will be lost" atau "Enter a name for the new migration" saat menjalankan `npx prisma migrate dev`:**
> 1. Tekan `Ctrl+C` untuk membatalkan — **jangan** isi nama migrasi baru.
> 2. Drop database development kamu (atau buat ulang database kosong).
> 3. Timpa folder `prisma/migrations` lokal kamu dengan yang ada di zip ini (sudah kosong, cuma ada `migration_lock.toml`).
> 4. Jalankan `npx prisma migrate dev --name init` — Prisma akan generate SATU migrasi baru dari nol yang dijamin cocok persis dengan `schema.prisma`, tidak ada lagi migrasi manual.
>
> Ke depannya, biarkan Prisma yang generate migrasi (`npx prisma migrate dev --name <deskripsi>`) — jangan tulis file `migration.sql` manual lagi, supaya masalah ini tidak berulang.

## Tech Stack

| Layer          | Teknologi                                  |
|----------------|---------------------------------------------|
| Framework      | Next.js 14 (App Router) + TypeScript        |
| Styling        | TailwindCSS                                 |
| Database ORM   | Prisma (PostgreSQL default)                 |
| Auth           | NextAuth.js (Credentials Provider)          |
| Form & Validasi| React Hook Form + Zod                       |
| Linting        | ESLint + Prettier (plugin Tailwind)         |

## Struktur Folder

```
hr-system/
├── prisma/
│   └── schema.prisma          # Skema database (User, Employee, Attendance, Leave, Payroll)
├── public/
│   └── images/
├── src/
│   ├── app/
│   │   ├── (auth)/
│   │   │   └── login/page.tsx
│   │   ├── (dashboard)/
│   │   │   ├── layout.tsx     # Layout dgn Sidebar + Navbar
│   │   │   ├── employees/page.tsx
│   │   │   ├── attendance/page.tsx
│   │   │   ├── payroll/page.tsx
│   │   │   └── leave/page.tsx
│   │   ├── api/
│   │   │   ├── employees/route.ts
│   │   │   ├── attendance/route.ts
│   │   │   ├── payroll/route.ts
│   │   │   ├── leave/route.ts
│   │   │   └── auth/[...nextauth]/route.ts
│   │   ├── layout.tsx         # Root layout
│   │   ├── page.tsx           # Landing page
│   │   └── globals.css
│   ├── components/
│   │   ├── layout/             # Sidebar, Navbar
│   │   ├── ui/                 # Button, dll (reusable)
│   │   └── forms/               # Form spesifik modul
│   ├── lib/
│   │   ├── db.ts                # Prisma client singleton
│   │   ├── auth.ts              # Helper hashing password
│   │   └── utils.ts             # cn(), formatCurrency(), formatDate()
│   ├── types/
│   │   └── index.ts
│   └── hooks/                   # Custom React hooks (opsional)
├── .env.example
├── .eslintrc.json
├── .prettierrc
├── .gitignore
├── next.config.mjs
├── tailwind.config.ts
├── postcss.config.mjs
├── tsconfig.json
└── package.json
```

## Cara Menjalankan

```bash
# 1. Install dependencies
npm install

# 2. Salin environment variables
cp .env.example .env
# lalu isi DATABASE_URL, NEXTAUTH_SECRET, dsb.

# 3. Setup database
npx prisma migrate dev --name init
npx prisma generate

# 4. Jalankan dev server
npm run dev
```

Buka http://localhost:3000

## Modul Utama

- **Employees** — CRUD data karyawan (kode, departemen, posisi, gaji pokok).
- **Attendance** — pencatatan absensi harian (check-in/out, status).
- **Leave** — pengajuan & approval cuti/izin.
- **Payroll** — rekap gaji per periode (base + tunjangan − potongan).
- **Auth** — login berbasis role (ADMIN, HR, MANAGER, EMPLOYEE) via NextAuth.

## Roadmap Lanjutan

- Dashboard ringkasan (grafik kehadiran, total karyawan aktif)
- Export slip gaji ke PDF
- Role-based access control per halaman/API
- Notifikasi email (SMTP sudah disiapkan di `.env.example`)

## Login & Manajemen User

### 1. Membuat akun pertama (seed)
Database baru tidak punya user sama sekali, jadi login akan selalu gagal sebelum di-seed:
```bash
npm run prisma:seed
```
Ini membuat akun admin default:
- Email: `admin@hrsystem.local`
- Password: `admin123`

**Segera ganti password ini setelah login pertama kali di produksi.**

### 2. Login
Halaman `/login` sudah terhubung ke NextAuth (Credentials Provider). Setelah submit berhasil, diarahkan ke `/employees`.

### 3. Menambah user baru (oleh Admin/HR)
Buka menu **Manajemen User** (`/users`) di sidebar → klik "+ Tambah User" → isi data. Satu form ini otomatis membuat:
- Akun login (`User`: email, password, role)
- Data karyawan terkait (`Employee`: kode, departemen, posisi, gaji pokok)

> Catatan: halaman `/users` saat ini belum dibatasi berdasarkan role (semua yang login bisa akses). Untuk produksi, tambahkan pengecekan `session.user.role === "ADMIN" || "HR"` di layout dashboard atau middleware sebelum dipakai nyata.

## Skema Database (update)

Struktur tabel final (lihat `prisma/schema.prisma` — sumber kebenaran; migrasi digenerate dari sini, bukan file manual):

| Tabel         | Kolom utama                                                                 | Relasi                                  |
|---------------|------------------------------------------------------------------------------|------------------------------------------|
| `roles`       | id, name (Admin/HR/Employee)                                                | 1 role → banyak users                    |
| `users`       | id, name, email, password, role_id                                          | many-to-one ke roles; 1-1 ke employees   |
| `employees`   | id, user_id, nip, department, position, base_salary, join_date, is_active, fingerspot_pin | 1-1 ke users; 1 employee → banyak attendances/leaves/payrolls |
| `attendances` | id, employee_id, date, clock_in, clock_out, status, source                  | many-to-one ke employees (unique per employee+date) |
| `leaves`      | id, employee_id, start_date, end_date, reason, status                       | many-to-one ke employees                 |
| `payrolls`    | id, employee_id, month, year, basic_salary, allowance, deduction, net_salary, status, paid_at | many-to-one ke employees (unique per employee+month+year) |

### Menjalankan migrasi
```bash
npx prisma migrate dev --name init
```
Prisma akan generate migrasi baru langsung dari `schema.prisma` saat ini (mencakup seluruh tabel di atas sekaligus, termasuk seed 3 role dasar `Admin`, `HR`, `Employee` — lihat `prisma/seed.ts`).

## Autentikasi & RBAC (Role-Based Access Control)

Role yang dipakai di sistem: **Admin**, **HR** (HR Manager), **Employee** (Karyawan) — sesuai data di tabel `roles`.

### Alur Autentikasi
- **Register** (`/register`, `POST /api/auth/register`) — pendaftaran mandiri, **selalu** menghasilkan role `Employee`. Role `Admin`/`HR` sengaja tidak bisa dibuat lewat form publik ini untuk mencegah eskalasi hak akses; keduanya hanya dibuat lewat seeder atau menu **Manajemen User** oleh Admin.
- **Login** (`/login`) — via NextAuth Credentials Provider, membandingkan password dengan hash bcrypt di `users.password`.
- **Logout** — tombol "Keluar" di Navbar, memanggil `signOut()` dari `next-auth/react`.

### Proteksi Berlapis
1. **Middleware** (`src/middleware.ts`) — jalan di edge sebelum halaman dirender. Mengecek token JWT (dari cookie NextAuth), redirect ke `/login` jika belum login, atau ke `/unauthorized` jika role tidak sesuai untuk rute yang diakses.
2. **Server Component check** (`(dashboard)/layout.tsx`) — lapisan kedua, cek sesi lagi di server sebelum render layout dashboard.
3. **API route guard** (`src/lib/rbac.ts` → `requireRole()`) — proteksi di level API, independen dari UI. Contoh: `/api/users` (GET & POST) hanya bisa diakses role `Admin`, `/api/payroll` hanya `Admin`/`HR`.
4. **Sidebar dinamis** — menu yang tidak diizinkan untuk role user tidak ditampilkan sama sekali (bukan cuma disembunyikan lewat CSS).

### Matriks Akses Halaman

| Halaman            | Admin | HR | Employee |
|---------------------|:-----:|:--:|:--------:|
| `/dashboard`         | ✅    | ✅ | ✅       |
| `/employees`         | ✅    | ✅ | ✅ (baca)|
| `/attendance`        | ✅    | ✅ | ✅       |
| `/leave`             | ✅    | ✅ | ✅       |
| `/payroll`           | ✅    | ✅ | ❌       |
| `/users` (Manajemen User) | ✅ | ❌ | ❌   |

> Catatan: pembatasan di atas baru di level halaman & endpoint. Pembatasan "employee hanya boleh lihat data dirinya sendiri" di `/attendance` dan `/leave` belum diimplementasikan (saat ini semua role yang lolos otentikasi bisa lihat semua baris) — perlu filter `employeeId = session.user.employeeId` di API jika ingin scoping per-user.

### Akun Default (dari seeder)
Jalankan:
```bash
npm run prisma:seed
```
Menghasilkan:

| Role  | Email                     | Password  |
|-------|---------------------------|-----------|
| Admin | admin@hrsystem.local      | admin123  |
| HR    | hr@hrsystem.local         | hr12345   |

**Wajib ganti kedua password ini sebelum dipakai di lingkungan produksi.**

### Environment Variable Penting
Middleware butuh `NEXTAUTH_SECRET` untuk memverifikasi token JWT — pastikan sudah diisi di `.env` (lihat `.env.example`), bukan hanya untuk NextAuth API route saja.

## Modul Manajemen Karyawan (CRUD)

Halaman `/employees` — **hanya bisa diakses role Admin & HR** (diblok di middleware, layout server, dan setiap endpoint API).

### Fitur
- **Create** — tombol "+ Tambah Karyawan" buka modal; mengisi data karyawan sekaligus akun login (`users`) dalam satu form (nama, email, password, role, NIP, departemen, posisi, gaji pokok, tanggal bergabung).
- **Read** — tabel dengan kolom lengkap termasuk role dan status aktif.
- **Update** — tombol pensil buka modal edit (password tidak diubah lewat form ini).
- **Delete** — tombol hapus (khusus **Admin**) menghapus permanen: employee + akun user + seluruh data terkait (attendance, leave, payroll) via cascade.
- **Nonaktifkan/Aktifkan** — tombol power, soft-toggle `isActive` tanpa menghapus data historis. Boleh dilakukan Admin maupun HR.
- **Pencarian** — berdasarkan nama, email, NIP, atau posisi (debounced, server-side).
- **Filter Departemen** — dropdown otomatis terisi dari daftar departemen yang ada.

### Efek Nonaktifkan Karyawan
Karyawan berstatus nonaktif (`isActive = false`) **tidak bisa login** — dicek langsung di `authorize()` NextAuth (`src/lib/auth-options.ts`).

### Endpoint API
| Method | Endpoint                       | Role          | Keterangan                          |
|--------|----------------------------------|---------------|--------------------------------------|
| GET    | `/api/employees?search=&department=` | Admin, HR | List + pencarian + filter            |
| POST   | `/api/employees`                 | Admin, HR     | Tambah karyawan + user               |
| GET    | `/api/employees/:id`             | Admin, HR     | Detail satu karyawan                 |
| PUT    | `/api/employees/:id`             | Admin, HR     | Update data karyawan + user          |
| DELETE | `/api/employees/:id`             | Admin only    | Hapus permanen (cascade)             |
| PATCH  | `/api/employees/:id/status`      | Admin, HR     | Toggle aktif/nonaktif                |

### Menjalankan migrasi kolom baru
Kolom `is_active` (default `true`) sudah termasuk dalam skema `Employee` — akan otomatis ikut ter-generate saat menjalankan migrasi awal di atas.

## Modul Absensi, Cuti, dan Payroll

### Absensi (`/attendance`)
- **Employee**: tombol Check-In/Check-Out, status hari ini, riwayat bulan berjalan (`/api/attendance/me`, `/api/attendance/check-in`, `/api/attendance/check-out`).
  - Status otomatis `LATE` jika check-in setelah jam 09:00 (`LATE_THRESHOLD_HOUR` di `src/lib/constants.ts`).
- **Admin/HR**: rekap seluruh karyawan dengan filter tanggal & nama (`GET /api/attendance?date=&search=`).

### Cuti (`/leave`)
- **Employee**: form pengajuan (tanggal mulai/selesai, alasan), riwayat status, dan sisa kuota tahunan (`ANNUAL_LEAVE_QUOTA = 12` hari/tahun, bisa diubah di `constants.ts`). Kuota terpakai dihitung dari cuti berstatus `APPROVED` di tahun berjalan.
- **Admin/HR**: daftar semua pengajuan dengan filter status/nama, tombol Approve/Reject (`PATCH /api/leave/:id/status`). Pengajuan yang sudah diproses tidak bisa diproses ulang.

### Payroll (`/payroll`)
- **Perhitungan otomatis** (`src/lib/payroll.ts`): 
  ```
  tarif harian = gaji pokok / hari kerja per bulan (default 22)
  potongan     = (jumlah ABSENT × tarif harian) + (jumlah LATE × 0.5 × tarif harian)
  gaji bersih  = gaji pokok + tunjangan − potongan
  ```
- **Admin/HR**: pilih bulan/tahun → klik "Generate Payroll Bulan Ini" → sistem menghitung otomatis untuk semua karyawan **aktif** berdasarkan data absensi bulan tersebut (idempotent — generate ulang akan update, bukan duplikat). Tunjangan/potongan bisa dikoreksi manual (kecuali status sudah `PAID`). Status: `DRAFT → APPROVED → PAID`.
- **Employee**: melihat daftar slip gaji miliknya sendiri.
- **Slip Gaji PDF**: tombol "PDF" di kedua sisi (Employee untuk slip sendiri, Admin/HR untuk slip siapa saja) memanggil `GET /api/payroll/:id/slip` yang men-generate PDF on-the-fly pakai `pdfkit` — tidak disimpan sebagai file, langsung didownload sebagai attachment.

Kolom `paid_at` sudah termasuk dalam skema `Payroll` — otomatis ikut ter-generate saat migrasi awal.

### Ringkasan Akses Halaman (update)
| Halaman     | Admin | HR | Employee |
|-------------|:-----:|:--:|:--------:|
| Absensi     | ✅ (rekap) | ✅ (rekap) | ✅ (diri sendiri) |
| Cuti        | ✅ (approval) | ✅ (approval) | ✅ (ajukan & lihat) |
| Penggajian  | ✅ (proses) | ✅ (proses) | ✅ (lihat & download slip sendiri) |

## Dashboard (`/dashboard`)

Sebelumnya halaman ini belum pernah dibuat (cuma jadi link kosong di sidebar) — sekarang sudah lengkap dan jadi tujuan redirect default setelah login (menggantikan `/employees`, yang sejak modul CRUD Karyawan dibuat sudah dibatasi hanya untuk Admin/HR).

### Widget Admin/HR (`AdminDashboard.tsx`)
- **Total Karyawan Aktif**
- **Hadir Hari Ini** — hitung dari absensi hari ini (present + late), plus breakdown progress bar (tepat waktu / terlambat / belum absen)
- **Pengajuan Cuti Pending** — jumlah leave berstatus `PENDING`
- **Ringkasan Payroll Bulan Ini** — total `netSalary` seluruh payroll periode berjalan + jumlah karyawan yang sudah diproses

### Widget Employee (`EmployeeDashboard.tsx`)
- **Status Absensi Hari Ini** — Belum Check-In / Hadir / Terlambat, dsb.
- **Sisa Kuota Cuti** — dari total kuota tahunan
- **Pengajuan Cuti Saya (Pending)**
- **Slip Gaji Terbaru** — nominal gaji bersih dari payroll terakhir milik sendiri

Sumber data: `GET /api/dashboard/stats` — isi respons otomatis berbeda tergantung role yang login (di-cek di server, bukan cuma disembunyikan di UI).

## Refactoring & Hardening (Toast, Validasi, Mobile, Memory Leak)

### 1. Memory Leak
Semua komponen yang fetch data di `useEffect` (10 komponen) sekarang pakai `AbortController`:
- `fetch` dibatalkan (`controller.abort()`) di cleanup function saat komponen unmount atau dependency berubah (mis. ganti filter pencarian sebelum request sebelumnya selesai).
- `setState` tidak dipanggil lagi kalau request sudah di-abort (`if (!signal?.aborted) setLoading(false)`), mencegah warning "Can't perform a React state update on an unmounted component" dan potensi memory leak dari closure yang menggantung.

### 2. Error Handling — Toast Notification
- Ditambahkan `react-hot-toast`, dipasang global di `RootLayout` via `ToastProvider`.
- Helper terpusat `src/lib/api-client.ts` (`apiFetch`) — semua pemanggilan API sekarang lewat sini, pesan error dari server otomatis konsisten formatnya.
- Semua `alert()` dan inline banner error manual (kotak merah di atas form) **diganti toast**: sukses (hijau) dan gagal (merah) muncul sebagai notifikasi mengambang, tidak mengganggu layout.
- `window.confirm()` untuk aksi destruktif (hapus, nonaktifkan, tandai dibayar) **sengaja dipertahankan** — cukup jelas untuk konfirmasi ya/tidak, mengganti dengan modal custom akan menambah kompleksitas tanpa banyak manfaat UX di kasus ini.

### 3. Validasi Input Tambahan (client-side)
- Semua form (Login, Register, Manajemen User, Karyawan, Cuti, Edit Payroll) sekarang validasi di client **sebelum** kirim ke server — pesan error muncul di bawah masing-masing field, bukan cuma satu banner umum.
- Ditemukan & diperbaiki **bug lama**: dropdown role di form Manajemen User mengirim `"EMPLOYEE"` (huruf kapital semua) padahal role di database adalah `"Employee"` — menyebabkan create user dengan role Employee selalu gagal validasi. Sudah diperbaiki.
- Validasi tanggal cuti (selesai ≥ mulai) sekarang dicek juga di client, plus atribut `min` pada input tanggal supaya tidak bisa pilih tanggal mundur.
- Field angka (gaji pokok, tunjangan, potongan, tahun) diberi `min={0}`/`min={2000}` untuk mencegah nilai negatif dari UI.

### 4. Responsive Mobile
- **Sidebar** diubah jadi drawer: tersembunyi secara default di layar < 1024px (`lg:`), dibuka lewat tombol hamburger di Navbar, ada overlay gelap yang menutup sidebar saat di-tap, dan otomatis tertutup saat memilih menu.
- Semua form dua-kolom (`grid-cols-2`) sekarang `grid-cols-1 sm:grid-cols-2` — jadi satu kolom di HP, dua kolom mulai tablet ke atas.
- Semua tabel data (karyawan, absensi, cuti, payroll) sudah dalam wrapper `overflow-x-auto` dengan `min-w-[...]` supaya bisa discroll horizontal di layar sempit tanpa merusak layout.
- Tombol aksi & filter yang tadinya sejajar horizontal (`flex-row`) sekarang `flex-col` di mobile, `sm:flex-row` di layar lebih besar.

### Bug lain yang ditemukan & diperbaiki selama audit
- Redirect setelah login tadinya ke `/employees`, padahal halaman itu sudah dibatasi Admin/HR — karyawan biasa akan langsung kena "Akses Ditolak". Sudah diarahkan ke `/dashboard` (ditemukan & diperbaiki di sesi sebelumnya, dicatat ulang di sini untuk kelengkapan histori refactor).

## Integrasi Mesin Absensi Fingerspot (Persiapan)

Status: **kerangka/skeleton sudah siap, belum bisa dipakai** — menunggu kamu mendaftar akun developer di [fingerspot.io](https://fingerspot.io) dan dapat detail API resminya.

### Yang sudah disiapkan
- Kolom `fingerspot_pin` (opsional, unik) di tabel `employees` — untuk memetakan PIN karyawan di mesin fingerprint ke data karyawan di sistem ini. Sudah ada field-nya juga di form Tambah/Edit Karyawan.
- Kolom `source` (`MANUAL` / `FINGERSPOT`) di tabel `attendances` — supaya nanti kelihatan mana absensi yang diinput manual lewat web vs disinkron otomatis dari mesin.
- `src/lib/integrations/fingerspot.ts` — service sinkronisasi. Logika pemetaan PIN → karyawan, deteksi terlambat, dan upsert ke tabel `Attendance` **sudah lengkap dan tidak perlu diubah**.
- `POST /api/integrations/fingerspot/sync` — endpoint untuk trigger sinkronisasi (Admin/HR), siap dipanggil manual atau dari cron job nanti.
- Placeholder `FINGERSPOT_API_BASE_URL` dan `FINGERSPOT_API_KEY` di `.env.example`.

### Yang BELUM bisa jalan (butuh kamu lengkapi)
Satu fungsi saja: `fetchAttendanceLogsFromFingerspot()` di `src/lib/integrations/fingerspot.ts` masih melempar error placeholder. Setelah kamu daftar ke Fingerspot.io, minta ke tim mereka (atau cek dokumentasi developer-nya):

1. Base URL API resmi
2. Metode autentikasi (API key di header? Bearer token? Perlu login dulu?)
3. Endpoint "get attlog" — path, parameter, dan contoh response JSON-nya
4. Format PIN yang dipakai mesin (perlu tahu supaya field `fingerspot_pin` di atas kompatibel)

Kirim 4 informasi itu ke saya, saya lengkapi fungsi tersebut — sisanya (mapping, hitung status, simpan ke database) sudah otomatis jalan begitu fungsi itu selesai.

Kolom `fingerspot_pin` (employees) dan `source` (attendances) sudah termasuk dalam `schema.prisma` — otomatis ikut ter-generate saat migrasi awal (`npx prisma migrate dev --name init`), tidak perlu langkah migrasi terpisah.

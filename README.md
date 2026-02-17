# 2026-ruangkampus-docs

# RuangKampus – Documentation

Repository ini berisi dokumentasi untuk project **RuangKampus (Sistem Booking/Peminjaman Ruangan Kampus)** yang dikembangkan dalam kegiatan **Product Based Learning (PBL)**.

## Tujuan
- Menyediakan dokumentasi terpusat untuk backend, frontend, dan mobile
- Memudahkan setup, pemahaman arsitektur, dan kolaborasi
- Menjadi acuan workflow (branching, PR, commit, task board)

## Repositori Terkait
- `2026-ruangkampus-backend` — ASP.NET Core Web API
- `2026-ruangkampus-frontend` — React + TypeScript
- `2026-ruangkampus-mobile` — Mobile client (mis. Flutter)
- `2026-ruangkampus-infrastructure` — Dokumentasi/perencanaan infra

## Isi Dokumen
- `api.md` — Ringkasan endpoint API dan contoh request/response
- `database.md` — Struktur data (tabel/kolom) dan relasi dasar
- `workflow.md` — Aturan branch, commit, PR, dan rilis
- `tasks-summary.md` — Ringkasan task yang dikerjakan (backend, frontend, mobile)

## Gambaran Arsitektur Singkat
- **Frontend/Mobile** mengakses **Backend API**
- **Backend** mengelola data (Rooms, RoomBookings) dan menyimpan ke **Database**
- Status booking mengacu pada proses persetujuan:
  - `Pending` → `Approved` atau `Rejected`

## Status
Saat ini project berjalan pada lingkungan pengembangan (**local**). Dokumentasi akan diperbarui seiring perkembangan fitur dan proses deployment.

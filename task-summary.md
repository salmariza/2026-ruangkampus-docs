# Tasks Summary – RuangKampus

Ringkasan task utama yang dikerjakan dalam project RuangKampus. Task detail dicatat di GitHub Project Board masing-masing repo.

## Backend (2026-ruangkampus-backend)
- Inisialisasi ASP.NET Core Web API
- Setup database & DbContext (Rooms, RoomBookings)
- Implement CRUD:
  - Rooms: create/read/update/delete (sesuai kebutuhan)
  - RoomBookings: create/read/update/delete (sesuai kebutuhan)
- Penanganan status booking:
  - `Pending`, `Approved`, `Rejected`
- Swagger API documentation untuk testing endpoint

## Frontend (2026-ruangkampus-frontend)
- Setup React + TypeScript + routing
- Halaman Rooms:
  - Tampilkan list ruangan dari API
- Halaman Bookings:
  - Tampilkan list booking
  - Format tanggal/jam dari ISO
  - Menampilkan status booking di UI
- Form booking:
  - Dropdown ruangan (menampilkan `Room.name`, value `Room.id`)
  - Submit create booking ke API
- Error handling dasar:
  - loading state
  - empty state
  - error state

## Mobile (2026-ruangkampus-mobile)
- Inisialisasi project mobile
- Struktur folder modular (config/core/data/features)
- Integrasi API untuk minimal:
  - GET Rooms
  - POST Booking
  - GET Bookings
- UI dasar untuk:
  - List rooms
  - Form booking
  - List booking + status

## Infrastructure (2026-ruangkampus-infrastructure)
- Dokumentasi/perencanaan infra:
  - arsitektur, hubungan FE/BE/DB, rencana deployment
- Template env (opsional)
- Docker/CI (opsional tahap lanjut)

## Docs (2026-ruangkampus-docs)
- Dokumentasi terpusat:
  - API, database, workflow, ringkasan task

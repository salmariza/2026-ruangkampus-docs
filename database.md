
## `database.md`
```md
# Database Documentation – RuangKampus

Dokumen ini menjelaskan struktur data utama yang digunakan sistem RuangKampus.

> Catatan:
> Implementasi database bisa berbeda (mis. SQLite saat dev, atau SQL Server sesuai kebutuhan).
> Dokumen ini fokus pada *struktur konseptual* yang dipakai oleh aplikasi.

## Tabel Utama

## 1 Rooms
Menyimpan data ruangan.

Kolom umum:
- `Id` (PK, int)
- `Name` (nvarchar) — nama ruangan
- (opsional) `Location` (nvarchar)
- (opsional) `Capacity` (int)
- (opsional) `Description` (nvarchar)

## 2 RoomBookings
Menyimpan data booking/peminjaman ruangan.

Kolom umum:
- `Id` (PK, int)
- `RoomId` (FK → Rooms.Id)
- `BookerName` (nvarchar)
- `PurposeOfBooking` (nvarchar)
- `StartTime` (datetime)
- `EndTime` (datetime)
- `Status` (nvarchar) — `Pending` / `Approved` / `Rejected`

## Relasi
- `Rooms (1) —— (N) RoomBookings`
  - 1 ruangan bisa punya banyak booking.

## Catatan Validasi Data (Rules yang umum dipakai)
- `StartTime < EndTime`
- Booking tidak overlap (opsional tergantung implementasi backend)
- Status default booking baru: `Pending`

## Seed Data (Opsional)
Boleh ditambahkan seed ruangan awal agar UI langsung ada pilihan ruangan:
- Ruang Rapat A
- Ruang Rapat B
- Lab Komputer 1
- Aula Kampus

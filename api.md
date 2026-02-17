# API Documentation – RuangKampus

Dokumen ini merangkum endpoint utama yang digunakan oleh frontend/mobile untuk mengakses backend.

> Catatan:
> - Nama route bisa sedikit berbeda tergantung controller backend kamu.
> - Gunakan Swagger di backend sebagai sumber paling akurat untuk detail parameter/response.

## Base URL
- Local (contoh): `http://localhost:5042`
- Endpoint API umumnya: `/api/...`

## Entities
### Room
Merepresentasikan ruangan yang bisa dipinjam.

Field umum:
- `id` (number)
- `name` (string) — nama ruangan yang ditampilkan di UI
- (opsional) `location`, `capacity`, `description`

### RoomBooking
Merepresentasikan peminjaman/booking ruangan.

Field umum:
- `id` (number)
- `roomId` (number)
- `bookerName` (string)
- `purposeOfBooking` (string)
- `startTime` (datetime ISO string)
- `endTime` (datetime ISO string)
- `status` (string): `Pending` | `Approved` | `Rejected`

---
# API Documentation – RuangKampus

## Base URL
`/api`

---

# Modul RoomBookings

## Base URL
`/api/RoomBookings`

## Endpoint

### GET /api/RoomBookings
Menampilkan daftar seluruh booking/peminjaman ruangan.

### POST /api/RoomBookings
Membuat booking/peminjaman ruangan baru.

### GET /api/RoomBookings/{id}
Menampilkan detail booking berdasarkan `id`.

### PATCH /api/RoomBookings/{id}/status
Mengubah status booking berdasarkan `id` (contoh: Pending → Approved/Rejected).

### DELETE /api/RoomBookings/{id}
Menghapus booking berdasarkan `id`.

### GET /api/RoomBookings/by-status
Menampilkan daftar booking berdasarkan filter **status**.

### GET /api/RoomBookings/by-room
Menampilkan daftar booking berdasarkan filter **ruangan**.

### GET /api/RoomBookings/by-date
Menampilkan daftar booking berdasarkan filter **tanggal**.

---

# Modul Rooms

## Base URL
`/api/Rooms`

## Endpoint

### GET /api/Rooms
Menampilkan daftar seluruh ruangan.

### POST /api/Rooms
Menambahkan data ruangan baru.

### GET /api/Rooms/{id}
Menampilkan detail ruangan berdasarkan `id`.

### PUT /api/Rooms/{id}
Mengubah data ruangan berdasarkan `id`.

### DELETE /api/Rooms/{id}
Menghapus data ruangan berdasarkan `id`.

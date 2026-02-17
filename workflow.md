# Workflow – RuangKampus (Branching, PR, Commit)

Dokumen ini menjelaskan aturan kerja Git yang dipakai di semua repo RuangKampus agar konsisten.

## Branch Strategy
- `main` → branch rilis/stable
- `develop` → branch integrasi (gabungan semua fitur sebelum rilis)
- `feature/<nama-fitur>` → pengerjaan fitur baru
- `fix/<nama-bug>` → perbaikan bug

Alur umum:
1. Kerja di `feature/...` atau `fix/...`
2. PR ke `develop`
3. Setelah stabil, PR dari `develop` ke `main` untuk rilis

## Naming Convention
Contoh:
- `feature/room-list-page`
- `feature/booking-form`
- `fix/booking-status-badge`

## Commit Message Convention
Gunakan prefix:
- `feat: ...` → nambah fitur
- `fix: ...` → benerin bug
- `docs: ...` → dokumentasi
- `refactor: ...` → rapihin tanpa ubah fitur
- `chore: ...` → hal kecil (deps, config, dll)

Contoh:
- `feat: add room booking form`
- `fix: handle empty bookings state`
- `docs: add api documentation`

## Pull Request Rules
- Target PR:
  - `feature/...` → `develop`
  - `fix/...` → `develop`
  - `develop` → `main` (release)
- Minimal isi PR:
  - Ringkasan perubahan
  - Cara test (step singkat)
  - Screenshot (jika ada perubahan UI)

## Project Board Rules
Semua task ditulis di GitHub Project Board sesuai standar:
- Gunakan label prefix repo:
  - `[BE] ...` untuk backend
  - `[FE] ...` untuk frontend
  - `[MOBILE] ...` untuk mobile
  - `[DOCS] ...` untuk dokumentasi
  - `[INFRA] ...` untuk infra

Checklist yang disarankan per task:
- [ ] Implementasi selesai
- [ ] Tested manual
- [ ] Dokumentasi update (jika perlu)
- [ ] PR dibuat ke `develop`

## Release
Rilis dilakukan dengan merge `develop` → `main`.
Opsional:
- tambahkan tag versi (`v1.0.0`) dan release notes.

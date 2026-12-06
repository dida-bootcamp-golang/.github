# Dida Bootcamp Golang

Repo tugas selama ikut bootcamp Go Backend Development. Satu repo untuk satu tugas, nama repo diurutkan sesuai pertemuan.

## Daftar Tugas

| No | Repo | Materi |
|----|------|--------|
| 01 | [tugas-01-simple-user-api](https://github.com/dida-bootcamp-golang/tugas-01-simple-user-api) | Fundamental Go & Backend Development |
| 02 | [tugas-02-simple-crud-product](https://github.com/dida-bootcamp-golang/tugas-02-simple-crud-product) | Membangun REST Service dengan Go |
| 04 | [tugas-04-crud-profile-gorm](https://github.com/dida-bootcamp-golang/tugas-04-crud-profile-gorm) | REST API dengan Gin & Validation, PostgreSQL & CRUD Database |

Nomor tugas mengikuti nomor pertemuan (pertemuan 3 tidak ada tugas). Tugas selanjutnya nyusul.

## Menjalankan

Tugas 01 dan 02 pakai standard library Go (minimal Go 1.22) tanpa database. Mulai tugas 04 pakai Gin, GORM, dan PostgreSQL, cara setup database ada di README masing-masing repo.

```bash
git clone https://github.com/dida-bootcamp-golang/<nama-repo>.git
cd <nama-repo>
go run main.go
```

Server jalan di `http://localhost:8080`. Untuk test API bisa pakai Bruno, collection-nya ada di folder `bruno/` tiap repo.

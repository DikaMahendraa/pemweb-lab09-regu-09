# pemweb-lab09-regu-09
Praktikum Pemrograman Web Pertemuan 09


# Portal Katalog TI

Repository ini merupakan proyek praktikum Pertemuan 09 — Git & GitHub, Regu 09, Program Studi S1 Teknologi Informasi.

Proyek ini menggunakan Node.js dan Express.js untuk membangun aplikasi sederhana yang menyediakan layanan API katalog buku dan direktori anggota.

## Anggota Kelompok

| Peran | Nama | NIM |
|---|---|---|
| Tech Lead | I Gede Dika Mahendra Putra | 42530027 |
| Developer Buku | I Gusti Agung Agatha Nanda Prayoga | 42530044 |
| Developer Anggota | I Gede Mahesa Adinata | 42530041 |

## Teknologi yang Digunakan

- Node.js
- Express.js
- Git
- GitHub

## Fitur Aplikasi

Aplikasi menyediakan beberapa endpoint API:

| Endpoint | Deskripsi |
|---|---|
| `/` | Menampilkan status server |
| `/api/buku` | Menampilkan data katalog buku |
| `/api/anggota` | Menampilkan data direktori anggota |

## Struktur Proyek

```text
pemweb-lab09-regu-09/
├── routes/
│   ├── buku.js
│   └── anggota.js
├── .gitignore
├── app.js
├── package.json
├── package-lock.json
└── README.md
```

## Cara Menjalankan Aplikasi

Pastikan Node.js sudah terpasang pada komputer.

1. Clone repository:

   ```bash
   git clone https://github.com/DikaMahendraa/pemweb-lab09-regu-09.git
   ```

2. Masuk ke folder proyek:

   ```bash
   cd pemweb-lab09-regu-09
   ```

3. Instal dependencies:

   ```bash
   npm install
   ```

4. Jalankan aplikasi:

   ```bash
   node app.js
   ```

5. Buka browser dan akses:

   ```text
   http://localhost:3000
   ```

## Pengujian Endpoint

Setelah server berjalan, endpoint dapat diuji melalui browser atau Postman:

- `http://localhost:3000/`
- `http://localhost:3000/api/buku`
- `http://localhost:3000/api/anggota`

## Implementasi Git & GitHub

Dalam praktikum ini, kelompok menerapkan beberapa konsep kolaborasi menggunakan Git dan GitHub, yaitu:

- Membuat dan menggunakan branch.
- Melakukan commit dengan pesan yang terstruktur.
- Mengirim perubahan menggunakan `git push`.
- Mengajukan Pull Request (PR).
- Melakukan proses review dan merge.
- Menangani merge conflict.
- Melakukan simulasi bug dan pemulihan menggunakan `git revert`.

## Repository

GitHub: https://github.com/DikaMahendraa/pemweb-lab09-regu-09

---

**Praktikum Pemrograman Web — Pertemuan 09**  
**Regu 09 | S1 Teknologi Informasi**

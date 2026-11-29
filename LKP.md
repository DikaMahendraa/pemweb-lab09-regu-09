
# LEMBAR KERJA PRAKTIKUM (LKP)
## PERTEMUAN 09 — GIT & GITHUB

**Nomor Regu / Kelas:** Regu 09 / S1 TI - Pagi

**Tautan Repositori Tim:**  
https://github.com/DikaMahendraa/pemweb-lab09-regu-09

**Anggota 1 (Tech Lead):** I Gede Dika Mahendra Putra (NIM: 42530027)

**Anggota 2 (Dev Buku):** I Gusti Agung Agatha Nanda Prayoga (NIM: 42530044)

**Anggota 3 (Dev Anggota):** I Gede Mahesa Adinata (NIM: 42530041)

---

## I. BUKTI OUTPUT AUDIT LOG & KONTRIBUSI TIM

### 1. Git Shortlog

Perintah:
```bash
git shortlog -sn --no-merges
```

Hasil:
PS C:\Users\Dika\pemweb-lab09-regu-09> git shortlog -sn --no-merges 
     3  I Gede Dika Mahendra Putra
     3  I Gede Mahesa Adinata
     1  I Gusti Agung Agatha Nanda Prayoga
     1  PeterParkerz

### 2. Git Log

Perintah:
```bash
git log --oneline --graph --all --decorate
```
Hasil :

PS C:\Users\Dika\pemweb-lab09-regu-09> git log --oneline --graph --all --decorate
*   912da3c (HEAD -> main, origin/main, origin/HEAD) Merge pull request #4 from DikaMahendraa/fix/revert-bug
|\  
| * 4b751ea (origin/fix/revert-bug, fix/revert-bug) Revert "test: simulasi bug pada endpoint utama"
|/  
*   39278bd Merge pull request #3 from DikaMahendraa/fix/simulasi-bug
|\  
| * 08e9ebe (origin/fix/simulasi-bug, fix/simulasi-bug) test: simulasi bug pada endpoint utama
|/  
PS C:\Users\Dika\pemweb-lab09-regu-09> git --no-pager log --oneline --graph --all --decorate
*   912da3c (HEAD -> main, origin/main, origin/HEAD) Merge pull request #4 from DikaMahendraa/fix/revert-bug
|\  
| * 4b751ea (origin/fix/revert-bug, fix/revert-bug) Revert "test: simulasi bug pada endpoint utama"
|/  
*   39278bd Merge pull request #3 from DikaMahendraa/fix/simulasi-bug
|\  
| * 08e9ebe (origin/fix/simulasi-bug, fix/simulasi-bug) test: simulasi bug pada endpoint utama
|/  
*   da4358e Merge pull request #2 from DikaMahendraa/feature/modul-anggota
|\  
| *   625bb37 fix(merge): gabungkan pendaftaran rute buku dan anggota pada app.js
| |\  
| |/  
|/|   
* | 7a3a378 test(conflict): ubah komentar route di main
* | 69bc3bd test(conflict): ubah komentar pendaftaran route
| * e1f3415 test(conflict): ubah komentar route di branch anggota
| * 535563b test(conflict): ubah komentar pendaftaran route
| * 527aba2 feat(anggota): tambah endpoint direktori anggota pada rute /api/anggota
|/  
*   20e7bdb Merge pull request #1 from DikaMahendraa/feature/modul-buku
|\  
| * bf4a7ed feat(buku): tambah endpoint katalog buku pada rute /api/buku
|/  
* 359f761 chore(init): inisialisasi kerangka server express dan higiene gitignore
* b1d05c1 Initial commit 

## II. ANALISIS PENYELESAIAN MERGE CONFLICT & TANTANGAN LAB

### 1. Fungsi Penanda Konflik

`<<<<<<< HEAD` menandai awal perubahan dari branch yang sedang aktif. `=======` merupakan pemisah antara dua versi perubahan yang mengalami konflik. Sementara itu, `>>>>>>>` menandai akhir perubahan dari branch lain yang sedang digabungkan. Penanda tersebut membantu developer menentukan perubahan yang akan dipertahankan.

### 2. Perintah Pembersihan Indeks Git

```bash
git rm --cached .env
```

Kemudian tambahkan `.env` ke dalam file `.gitignore` agar tidak ikut ter-commit kembali.

### 3. Alasan Menggunakan Git Revert

`git revert` lebih direkomendasikan karena membatalkan perubahan dengan membuat commit baru tanpa menghapus riwayat commit sebelumnya. Dengan demikian, riwayat pekerjaan tetap terjaga dan tidak mengganggu anggota tim lainnya. Sementara itu, `git reset --hard` dapat mengubah riwayat commit dan berisiko menyebabkan masalah sinkronisasi pada repository bersama.

---

## III. RUBRIK VERIFIKASI ASISTEN LABORATORIUM

1. Higiene Repositori & Conventional Commits (Bobot 25%): Skor [ 1 / 2 / 3 / 4 ]
2. Feature Branching & Pull Request Review (Bobot 30%): Skor [ 1 / 2 / 3 / 4 ]
3. Resolusi Merge Conflict & Git Revert (Bobot 30%): Skor [ 1 / 2 / 3 / 4 ]
4. Pemerataan Kontribusi Log & Oral Check-off (Bobot 15%): Skor [ 1 / 2 / 3 / 4 ]

**Nilai Akhir Praktikum:** ........ / 100

**Nama & Paraf Asisten Lab:** ....................................

**Tanggal Verifikasi:** ..... / ..... / 2026

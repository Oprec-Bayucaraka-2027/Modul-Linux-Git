# 05. GitHub & Kolaborasi

Git berjalan di komputermu (lokal), sedangkan GitHub menyimpan repository itu secara online (remote) agar bisa dibagikan, dicadangkan, dan dikerjakan bersama tim.

---

## 1. Remote: `origin` vs `upstream`

| Nama remote | Artinya |
| :--- | :--- |
| `origin` | Repo remote milikmu sendiri (hasil clone dari akunmu atau fork-mu). |
| `upstream` | Repo asli atau repo utama tim (dipakai saat kamu bekerja dari hasil fork). |

Melihat dan menambah remote:
```bash
git remote -v                                        # Lihat daftar remote
git remote add upstream <url-repo-asli>              # Tambah remote upstream
```

---

## 2. Mengambil repo dan sinkronisasi

### `clone`: mengunduh repo ke lokal
```bash
git clone git@github.com:Bayucaraka-ITS/nama-repo.git
cd nama-repo
```

### `fetch` vs `pull`
- `git fetch <remote>`: mengambil info commit terbaru dari remote tanpa mengubah file di working directory. Aman dipakai untuk melihat perubahan di tim dulu.
- `git pull <remote> <branch>`: gabungan `git fetch` lalu langsung `git merge` ke branch yang sedang aktif.

```bash
# Cek perubahan terbaru dari origin tanpa langsung merge
git fetch origin
git log HEAD..origin/main --oneline

# Ambil sekaligus gabungkan ke branch lokal
git pull origin main
```

### Mengirim perubahan (`push`)
```bash
git push origin main

# Saat pertama kali push branch baru, set tracking upstream dengan -u:
git push -u origin feat/sensor
# Setelah itu cukup:
git push
```

---

## 3. Alur kolaborasi tim (fork atau branch ke Pull Request)

1. Sinkronkan `main` lokal dengan repo terbaru:
   ```bash
   git switch main
   git pull origin main
   ```
   Jika bekerja dari fork, ambil pembaruan dari `upstream`:
   ```bash
   git fetch upstream
   git merge upstream/main
   git push origin main
   ```
2. Buat branch baru untuk tugas atau fiturmu (jangan langsung bekerja di `main`):
   ```bash
   git switch -c feat/kontrol-motor
   ```
3. Commit perubahan secara bertahap:
   ```bash
   git add .
   git commit -m "feat: tambah kontrol kecepatan motor"
   ```
4. Push branch ke GitHub:
   ```bash
   git push -u origin feat/kontrol-motor
   ```
5. Buka Pull Request (PR) di GitHub:
   - Pilih branch asal (`feat/kontrol-motor`) ke branch tujuan (`main`).
   - Tulis ringkasan perubahan dan cara mengujinya.
   - Minta review dari mentor atau rekan tim. Kalau ada revisi, cukup commit dan `git push` lagi di branch yang sama agar PR ikut diperbarui.
6. Setelah disetujui, merge PR ke `main`.

---

## Masalah yang sering muncul

| Masalah | Solusi |
| :--- | :--- |
| `Permission denied (publickey)` saat push atau clone SSH | Pastikan SSH key sudah dibuat dan ditempel di GitHub (Settings -> SSH and GPG keys). |
| `rejected - non-fast-forward` saat `git push` | Ada commit baru di remote. Jalankan `git pull origin <branch>`, selesaikan jika ada conflict, lalu `git push`. |
| Terlanjur commit di branch yang salah | Jika belum di-push, buat branch di commit itu dulu, lalu reset branch lama. Tanya mentor kalau masih ragu. |

---

[← 04. Git Dasar](./04-Git-Dasar.md) | [Beranda](./README.md) | [Selanjutnya: 06. Bash Script →](./06-Bash-Script.md)

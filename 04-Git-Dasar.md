# 04. Git (Local Version Control)

Git mencatat riwayat perubahan kode. Kamu bisa kembali ke versi lama saat muncul bug dan mengerjakan fitur di branch terpisah tanpa saling menimpa file.

---

## 1. Tiga area kerja Git

```text
Working Directory  --[ git add ]-->  Staging Area  --[ git commit ]-->  Repository (.git)
```

- Working directory: file yang sedang kamu edit.
- Staging area: daftar perubahan yang siap disimpan sebagai snapshot.
- Repository: riwayat commit permanen di folder `.git`.

---

## 2. Alur dasar (`init`, `status`, `add`, `commit`)

```bash
git init                       # Inisialisasi repo Git di folder saat ini
git status                     # Cek file yang berubah atau belum di-stage
git add file.py                # Masukkan satu file ke staging area
git add .                      # Masukkan semua perubahan ke staging area
git commit -m "feat: add pid"  # Simpan snapshot dengan pesan singkat
```

### Mengecek riwayat dan perubahan
```bash
git log --oneline --graph --all   # Riwayat commit ringkas beserta branch
git diff                          # Perubahan yang belum di-stage
```

---

## 3. `.gitignore`

Buat file bernama `.gitignore` di root repo agar file sensitif atau hasil build tidak ikut ter-commit:

```gitignore
.env
*.log
__pycache__/
node_modules/
build/
```

Jangan pernah commit `.env`, API key, password, atau private SSH key ke Git.

---

## 4. `stash` (simpan sementara)

Saat sedang mengedit di branch A dan belum siap commit, tapi harus segera pindah ke branch B:

```bash
git stash            # Simpan perubahan sementara dan bersihkan working directory
git stash list       # Lihat daftar stash yang tersimpan
git stash pop        # Kembalikan perubahan terakhir lalu hapus dari daftar stash
```

---

## 5. `branch` dan `merge`

Branch membuatmu bisa mengembangkan fitur atau memperbaiki bug tanpa menyentuh branch utama (`main`).

```bash
git branch                     # Lihat semua branch
git switch -c feat/sensor      # Buat branch baru dan langsung pindah
# (edit file, git add, git commit)
git switch main                # Kembali ke branch main
git merge feat/sensor          # Gabungkan perubahan feat/sensor ke main
```

### Jika terjadi merge conflict
Git menandai bagian yang bentrok di dalam file:
```text
<<<<<<< HEAD
kode dari main
=======
kode dari feat/sensor
>>>>>>> feat/sensor
```
Cara membereskannya:
1. Edit file, pilih atau gabungkan kode yang benar, lalu hapus penanda `<<<<<<<`, `=======`, dan `>>>>>>>`.
2. Jalankan `git add <file>`.
3. Jalankan `git commit` untuk menutup proses merge.

---

## 6. Konsep `rebase` (demo singkat)

`merge` dan `rebase` sama-sama menggabungkan perubahan dari satu branch ke branch lain, tetapi membentuk riwayat commit yang berbeda:

| Aspek | `git merge` | `git rebase` |
| :--- | :--- | :--- |
| Riwayat commit | Membuat merge commit baru (cabang tetap terlihat) | Memindahkan commit ke atas ujung branch target (riwayat lurus) |
| Keamanan | Aman untuk branch bersama | Jangan rebase branch yang dipakai bersama (seperti `main`) |

```bash
git switch feat/sensor
git rebase main
```

Pakai `rebase` hanya pada branch lokalmu sebelum digabung ke `main`. Kalau masih ragu, `git merge` lebih aman.

---

[← 03. System Admin & SSH](./03-Sysadmin-dan-SSH.md) | [Beranda](./README.md) | [Selanjutnya: 05. GitHub & Kolaborasi →](./05-GitHub-Kolaborasi.md)

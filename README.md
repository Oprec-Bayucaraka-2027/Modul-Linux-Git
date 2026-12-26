# Modul Linux & Git: Bayucaraka ITS 2027

Wiki ini berisi materi pembelajaran Linux dan Git untuk magang programming Bayucaraka ITS 2027, disusun agar peserta bisa langsung mengoperasikan komputer Linux lokal, Raspberry Pi, dan VPS, serta bekerja bareng lewat Git dan GitHub.

---

## Tujuan pembelajaran

Setelah mengikuti sesi ini, peserta bisa:

- Navigasi direktori, edit file konfigurasi, dan filter output di terminal Linux.
- Mengatur permission, menginstal package lewat `apt`, mengelola proses, dan mengecek sisa disk atau RAM.
- Masuk ke Raspberry Pi atau VPS lewat SSH, menyalin file jarak jauh, dan mengecek service serta log.
- Mencatat perubahan kode secara lokal di Git (termasuk branch, merge, stash, dan gambaran dasar rebase).
- Berkolaborasi di GitHub dengan remote, `upstream`, `fetch`, `pull`, `push`, dan Pull Request.

---

## Daftar materi

Urutan modul 2 dan 3 sengaja ditukar dari rancangan awal: peserta belajar `sudo`, permission, dan proses dulu supaya tidak kaget saat masuk ke `systemctl` dan SSH.

| No | Halaman wiki | Topik |
| :-: | :--- | :--- |
| 1 | [01. Pengenalan & Interaksi File/Folder](./01-File-dan-Folder.md) | Struktur direktori, navigasi, CRUD file, `nano`, pipe, baca log |
| 2 | [02. Manajemen File, Permission & Proses](./02-Permission-dan-Proses.md) | `sudo`, `chmod`, `chown`, `apt`, `ps`/`htop`/`kill`, `df`, `free` |
| 3 | [03. System Administration & SSH](./03-Sysadmin-dan-SSH.md) | `ip`, `ss -tulpn`, `ufw`, `ssh`, SSH key, `scp`, `systemctl`, `journalctl` |
| 4 | [04. Git (Local Version Control)](./04-Git-Dasar.md) | `init`, `add`, `commit`, `.gitignore`, `stash`, `branch`, `merge`, `rebase` |
| 5 | [05. GitHub & Kolaborasi](./05-GitHub-Kolaborasi.md) | Remote & `upstream`, `clone`, `fetch`, `pull`, `push`, Pull Request |
| 6 | [06. Bash Script](./06-Bash-Script.md) | Shebang, variabel, argumen, kondisi, loop, `set -euo pipefail` |
| - | [Cheat Sheet Linux & Git](./Cheat-Sheet.md) | Ringkasan command |

---

## Persiapan sebelum sesi dimulai

Biar waktu sesi tidak habis untuk urusan instalasi atau gagal login, siapkan ini sebelum kelas:

- [ ] Akses ke terminal Linux (Linux native, WSL2 di Windows, Terminal macOS, atau Raspberry Pi/VPS).
- [ ] `git` sudah terinstal (cek dengan `git --version`).
- [ ] Akun GitHub sudah aktif.
- [ ] Autentikasi GitHub sudah diatur, disarankan pakai SSH key (caranya ada di [03. System Administration & SSH](./03-Sysadmin-dan-SSH.md#3-ssh-key-login-tanpa-password)).
- [ ] Identitas Git sudah diisi:
  ```bash
  git config --global user.name "Nama Kamu"
  git config --global user.email "email@contoh.com"
  ```

---

## Cara pakai wiki ini

Baca berurutan dari halaman 01 sampai 05. Navigasi ke halaman sebelum dan sesudahnya ada di bagian bawah tiap file. Simpan [Cheat Sheet](./Cheat-Sheet.md) kalau butuh contekan cepat saat praktik di Raspberry Pi atau VPS.

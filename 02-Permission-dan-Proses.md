# 02. Manajemen File, Permission, Package & Proses

Sebelum mengurus service atau server, pahami dulu siapa yang boleh mengakses suatu file, cara instal software di Linux, dan cara melihat atau menghentikan program yang sedang berjalan.

---

## 1. User dan `sudo`

User biasa di Linux tidak bisa mengubah file sistem seenaknya. Hak akses penuh ada di akun administrator bernama `root`.

- `whoami`: cek user yang sedang aktif.
- `sudo <command>`: jalankan satu command dengan hak akses `root`.

```bash
whoami
sudo apt update
```

Pakai `sudo` hanya saat memang butuh, misalnya saat mengedit file di `/etc`, menginstal package, atau me-restart service sistem.

---

## 2. Permission dan ownership (`chmod`, `chown`)

Saat menjalankan `ls -la`, tiap baris file atau folder diawali 10 karakter seperti ini:

```text
-rwxr-xr-- 1 bayu bayu 4096 Dec 26 10:00 run.sh
```

Arti karakter tersebut:
- Karakter 1: `-` berarti file, `d` berarti directory.
- Karakter 2-4 (`rwx`): izin untuk owner (pemilik file).
- Karakter 5-7 (`r-x`): izin untuk group.
- Karakter 8-10 (`r--`): izin untuk others (user lain).

Angka yang dipakai `chmod`:
- `r` (read) = `4`
- `w` (write) = `2`
- `x` (execute) = `1`

| Command | Efek |
| :--- | :--- |
| `chmod +x run.sh` | Membuat file bisa dieksekusi (`./run.sh`) |
| `chmod 644 file.txt` | Owner `rw-`, group `r--`, others `r--` (umum untuk file biasa) |
| `chmod 755 script.sh` | Owner `rwx`, group `r-x`, others `r-x` (umum untuk folder atau script) |
| `chmod 600 ~/.ssh/id_ed25519` | Hanya owner yang bisa baca dan tulis (syarat wajib private key SSH) |
| `sudo chown user:group file` | Mengubah pemilik file atau folder (`-R` untuk isi di dalamnya) |

---

## 3. Manajemen package (`apt`)

Ubuntu, Debian, dan Raspberry Pi OS memakai `apt` sebagai package manager standar.

```bash
sudo apt update                # Perbarui daftar package terbaru
sudo apt upgrade -y            # Perbarui package yang sudah terinstal
sudo apt install htop curl git # Instal beberapa package sekaligus
sudo apt remove htop           # Hapus package
```

Biasakan menjalankan `sudo apt update` sebelum `sudo apt install` supaya instalasi tidak gagal karena daftar repository yang sudah lama.

---

## 4. Manajemen proses

Setiap program yang sedang jalan disebut process dan punya PID (Process ID).

| Command | Fungsi |
| :--- | :--- |
| `ps aux` | Melihat semua proses yang berjalan |
| `ps aux \| grep python` | Mencari proses tertentu |
| `htop` (atau `top`) | Memantau CPU, RAM, dan proses secara interaktif (`q` untuk keluar) |
| `kill <PID>` | Menghentikan proses secara halus (SIGTERM) |
| `kill -9 <PID>` | Memaksa proses yang macet berhenti (SIGKILL) |
| `Ctrl + C` | Menghentikan proses yang berjalan di foreground terminal |

---

## 5. Cek disk dan memori

Kalau Raspberry Pi terasa lambat atau VPS gagal deploy, cek dulu ruang penyimpanan dan penggunaan RAM.

```bash
df -h      # Sisa ruang disk (-h = format mudah dibaca, GB/MB)
free -h    # Penggunaan RAM dan swap
du -sh *   # Ukuran tiap file dan folder di direktori saat ini
```

---

[← 01. File & Folder](./01-File-dan-Folder.md) | [Beranda](./README.md) | [Selanjutnya: 03. System Admin & SSH →](./03-Sysadmin-dan-SSH.md)

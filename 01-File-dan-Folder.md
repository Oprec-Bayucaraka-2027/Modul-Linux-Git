# 01. Pengenalan & Command Interaksi File/Folder

Di laptop Linux, Raspberry Pi, maupun VPS, pekerjaan harian banyak dilakukan lewat terminal. Saat mengakses Raspi headless atau VPS lewat jaringan, tidak ada File Explorer atau GUI, jadi semua dilakukan dengan perintah teks.

---

## 1. Struktur direktori Linux

Linux tidak pakai drive `C:\` atau `D:\`. Semua folder berada di bawah root (`/`).

| Path | Fungsi |
| :--- | :--- |
| `/` | Root directory, akar dari semua file dan folder |
| `~` atau `/home/<user>` | Home directory milik user aktif (tempat proyek dan file pribadi) |
| `/etc` | File konfigurasi sistem dan service (misalnya SSH, Nginx) |
| `/var/log` | File log sistem dan aplikasi |
| `/tmp` | File sementara (umumnya terhapus saat reboot) |
| `/bin`, `/usr/bin` | Binary atau program yang bisa dijalankan |

---

## 2. Navigasi dasar

| Command | Fungsi | Contoh |
| :--- | :--- | :--- |
| `pwd` | Menampilkan lokasi direktori saat ini | `pwd` |
| `ls` | Melihat isi direktori | `ls -la` (detail + file tersembunyi berawalan `.`) |
| `cd` | Pindah direktori | `cd /etc`, `cd ..`, `cd ~`, `cd -` (balik ke folder sebelumnya) |

Tekan `Tab` untuk auto-complete nama file atau folder, dan panah atas (`↑`) untuk memanggil command sebelumnya.

---

## 3. Membuat, menyalin, memindah, dan menghapus

| Command | Fungsi | Contoh |
| :--- | :--- | :--- |
| `mkdir` | Membuat folder | `mkdir -p proyek/src` (`-p` membuat parent sekaligus) |
| `touch` | Membuat file kosong | `touch notes.txt` |
| `cp` | Menyalin file atau folder | `cp a.txt b.txt`, `cp -r folder1/ folder2/` |
| `mv` | Memindah atau ganti nama | `mv lama.txt baru.txt`, `mv file.txt folder/` |
| `rm` | Menghapus file atau folder secara permanen | `rm file.txt`, `rm -r folder/` |

Terminal Linux tidak punya Recycle Bin. Cek ulang path sebelum menjalankan `rm -rf`.

---

## 4. Edit file di terminal (`nano`)

Saat berada di Raspberry Pi atau VPS tanpa GUI, `nano` paling gampang dipakai untuk mengubah file konfigurasi atau `.env`.

```bash
nano config.txt
```

Shortcut yang paling sering dipakai (`^` artinya `Ctrl`):
- `Ctrl + O` lalu `Enter`: simpan perubahan (Write Out)
- `Ctrl + X`: keluar dari editor
- `Ctrl + W`: cari teks (Where Is)
- `Ctrl + K` / `Ctrl + U`: potong atau tempel satu baris

---

## 5. Membaca file, log, dan pipe

| Command | Fungsi | Contoh |
| :--- | :--- | :--- |
| `cat` | Cetak seluruh isi file | `cat config.txt` |
| `less` | Baca file panjang per halaman (`q` untuk keluar) | `less /var/log/syslog` |
| `head` / `tail` | Lihat baris awal atau akhir | `tail -n 50 app.log` |
| `tail -f` | Pantau log secara langsung | `tail -f app.log` (`Ctrl+C` untuk berhenti) |
| `grep` | Cari teks di file atau output | `grep -i "error" app.log` |

### Redirection dan pipe

- `>`: simpan output ke file (menimpa isi lama).
- `>>`: simpan output ke file (menambahkan di akhir).
- `|` (pipe): kirim output command kiri menjadi input command kanan.

```bash
ls -la > daftar.txt
echo "baris baru" >> daftar.txt
cat app.log | grep -i "error"
```

---

[← Beranda](./README.md) | [Selanjutnya: 02. Manajemen File, Permission & Proses →](./02-Permission-dan-Proses.md)

# 03. System Administration, Network & SSH

Bagian ini membahas cara mengakses dan mengelola Raspberry Pi (di jaringan lokal atau lapangan) dan VPS (di cloud) langsung dari laptopmu.

---

## 1. Jaringan dan port (`ip`, `ss`, `ufw`)

### Cek IP address dan koneksi
```bash
ip a                  # Cek IP address tiap interface (eth0, wlan0, dll.)
ip r                  # Cek default gateway atau routing
ping -c 4 8.8.8.8     # Tes koneksi internet (4 paket)
```

### Cek port yang sedang listening (`ss -tulpn`)
`ss` (socket statistics) menampilkan program yang sedang membuka port di mesin.

```bash
sudo ss -tulpn
```

Arti tiap flag:
- `-t`: TCP
- `-u`: UDP
- `-l`: hanya socket yang listening (menunggu koneksi masuk)
- `-p`: tampilkan program dan PID yang memakai port
- `-n`: tampilkan angka port (`:22`, `:80`) tanpa resolusi nama

Cara membaca kolom `Local Address:Port`:
- `127.0.0.1:5432`: hanya bisa diakses dari dalam mesin itu sendiri.
- `0.0.0.0:8080` atau `[::]:8080`: bisa diakses dari jaringan luar selama firewall mengizinkan.

Command ini sering dipakai untuk memastikan server sudah jalan dan mencari tahu program mana yang memicu error *Address already in use*.

### Firewall dasar di VPS (`ufw`, pengenalan singkat)
Di VPS publik, buka hanya port yang benar-benar dipakai:
```bash
sudo ufw allow OpenSSH
sudo ufw allow 80,443/tcp
sudo ufw status
# Jangan aktifkan (sudo ufw enable) sebelum port SSH diizinkan
```

---

## 2. Mengakses server dengan `ssh`

```bash
ssh <user>@<ip-atau-hostname>
# Contoh:
ssh pi@192.168.1.25
ssh ubuntu@203.0.113.10 -p 2222   # Jika port SSH bukan 22
```

Ketik `exit` atau tekan `Ctrl + D` untuk keluar dari sesi SSH.

---

## 3. SSH key (login tanpa password)

SSH key lebih aman daripada password dan juga dipakai untuk autentikasi ke GitHub.

```bash
# 1. Buat pasangan key (public + private)
ssh-keygen -t ed25519 -C "email@contoh.com"

# 2. Kirim public key ke Raspberry Pi atau VPS (cukup sekali)
ssh-copy-id user@ip-server
```

- Private key (`~/.ssh/id_ed25519`): jangan pernah dibagikan atau di-push ke Git.
- Public key (`~/.ssh/id_ed25519.pub`): aman ditempel di server (`authorized_keys`) atau GitHub.

---

## 4. Transfer file lewat SSH (`scp`)

```bash
# Kirim file dari laptop ke server
scp app.py pi@192.168.1.25:/home/pi/proyek/

# Ambil file dari server ke laptop
scp pi@192.168.1.25:/home/pi/proyek/data.csv ./

# Kirim satu folder (tambahkan -r)
scp -r ./folder pi@192.168.1.25:/home/pi/
```

---

## 5. Mengelola service (`systemctl`)

Program yang berjalan terus di background (server web, database, node robotika, SSH server) biasanya diatur systemd lewat `systemctl`.

| Command | Fungsi |
| :--- | :--- |
| `sudo systemctl status <service>` | Cek status service (running atau failed) |
| `sudo systemctl start <service>` | Nyalakan service sekarang |
| `sudo systemctl stop <service>` | Matikan service |
| `sudo systemctl restart <service>` | Restart service (biasanya setelah ubah konfigurasi) |
| `sudo systemctl enable <service>` | Jalankan otomatis saat booting |
| `sudo systemctl disable <service>` | Matikan autostart saat booting |

Contoh:
```bash
sudo systemctl status ssh
sudo systemctl enable --now nginx   # Enable sekaligus langsung start
```

---

## 6. Melihat log service (`journalctl`)

Kalau ada service yang gagal start atau error, cek lognya lewat `journalctl`:

```bash
sudo journalctl -u ssh                # Log khusus service ssh
sudo journalctl -u nginx -f           # Ikuti log nginx secara langsung
sudo journalctl -u nginx -n 50        # 50 baris terakhir saja
sudo journalctl -p err -b             # Semua error sejak boot terakhir
```

---

[← 02. Permission & Proses](./02-Permission-dan-Proses.md) | [Beranda](./README.md) | [Selanjutnya: 04. Git Dasar →](./04-Git-Dasar.md)

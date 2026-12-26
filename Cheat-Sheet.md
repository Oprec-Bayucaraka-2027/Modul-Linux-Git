# Cheat Sheet: Linux, SSH, Git & GitHub

Contekan cepat untuk mengoperasikan komputer Linux, Raspberry Pi, VPS, dan Git.

---

## File, folder, dan teks

```bash
pwd                     # lokasi sekarang
ls -la                  # daftar file + hidden + permission
cd <dir> | .. | ~ | -   # pindah folder
mkdir -p a/b            # buat folder bertingkat
touch file.txt          # buat file kosong
cp -r src dst           # salin file atau folder
mv src dst              # pindah atau rename
rm -r target            # hapus (permanen)
nano file.txt           # edit file (^O save, ^X exit, ^W cari)
cat file.txt            # cetak isi file
less file.txt           # baca per halaman (q keluar)
tail -f app.log         # pantau log secara langsung
grep -i "err" app.log   # cari teks (case-insensitive)
cmd1 | cmd2             # pipe output
cmd > out.txt           # tulis output (timpa)
cmd >> out.txt          # tulis output (tambah)
```

---

## Permission, package, dan proses

```bash
whoami                  # user aktif
sudo <cmd>              # jalankan sebagai root
chmod +x script.sh      # buat executable
chmod 600 ~/.ssh/id_*   # izin private key
chown -R user:grp dir   # ganti pemilik
sudo apt update         # perbarui daftar package
sudo apt install <pkg>  # instal package
ps aux | grep <nama>    # cari proses
htop                    # pantau CPU, RAM, dan proses
kill <PID>              # hentikan proses (halus)
kill -9 <PID>           # paksa hentikan proses
df -h                   # cek sisa disk
free -h                 # cek sisa RAM
```

---

## Network, SSH, dan service

```bash
ip a                              # cek IP address
ping -c 4 8.8.8.8                 # tes koneksi
sudo ss -tulpn                    # cek port listening dan prosesnya
sudo ufw status                   # cek status firewall
ssh user@ip                       # login SSH
ssh-keygen -t ed25519             # buat SSH key
ssh-copy-id user@ip               # kirim public key ke server
scp -r src user@ip:/path/         # kirim file atau folder ke server
scp user@ip:/path/file ./         # ambil file dari server
sudo systemctl status <svc>       # cek status service
sudo systemctl restart <svc>      # restart service
sudo systemctl enable --now <svc> # autostart sekaligus nyalakan
sudo journalctl -u <svc> -f       # log service secara langsung
```

---

## Git (lokal)

```bash
git init                          # buat repo baru
git status                        # cek status perubahan
git add .                         # stage semua perubahan
git commit -m "pesan"             # simpan snapshot
git log --oneline --graph --all   # lihat riwayat ringkas
git diff                          # lihat perubahan belum di-stage
git stash                         # simpan perubahan sementara
git stash pop                     # kembalikan stash terakhir
git switch -c feat/baru           # buat dan pindah ke branch baru
git switch main                   # pindah ke branch main
git merge feat/baru               # gabungkan branch ke branch aktif
git rebase main                   # rebase branch lokal ke atas main
```

---

## GitHub (remote)

```bash
git clone <url>                   # unduh repo
git remote -v                     # lihat daftar remote
git remote add upstream <url>     # tambah remote upstream (fork)
git fetch origin                  # ambil info terbaru tanpa merge
git pull origin main              # fetch + merge perubahan terbaru
git push -u origin <branch>       # push pertama kali branch baru
git push                          # push berikutnya
```

---

## Bash script

```bash
#!/bin/bash                       # shebang
set -euo pipefail                 # stop saat error / var kosong / pipe gagal
chmod +x script.sh && ./script.sh # beri izin eksekusi lalu jalankan
NAMA="bayu"                       # definisi variabel (tanpa spasi)
echo "$1" "$#" "$?"               # argumen ke-1, jumlah arg, exit code
if [ -f "a.txt" ]; then ... fi    # cek file (-d untuk folder)
for f in *.log; do ... done       # loop file
```

---

[← Beranda](./README.md) | [06. Bash Script](./06-Bash-Script.md)

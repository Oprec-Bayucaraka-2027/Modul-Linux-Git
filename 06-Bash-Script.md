# 06. Bash Script

Bash script adalah file teks berisi kumpulan perintah terminal yang dijalankan berurutan. Berguna saat kamu sering mengulang rangkaian command yang sama di Raspberry Pi, VPS, atau komputer lokal (misalnya deploy, backup, atau menyalakan beberapa proses sekaligus).

---

## 1. Struktur dasar dan cara menjalankan

Setiap script Bash diawali baris shebang (`#!/bin/bash`) supaya Linux tahu interpreter mana yang dipakai.

```bash
#!/bin/bash
echo "Halo, user aktif: $(whoami)"
echo "Direktori sekarang: $(pwd)"
```

Simpan sebagai `halo.sh`, beri izin eksekusi, lalu jalankan:

```bash
chmod +x halo.sh
./halo.sh
```

Script juga bisa dijalankan tanpa mengubah permission memakai `bash halo.sh`.

---

## 2. Variabel dan argumen

Di Bash, tidak boleh ada spasi di sekitar tanda `=`.

```bash
#!/bin/bash
NAMA="Bayucaraka"
TAHUN=2027

echo "Halo $NAMA $TAHUN"
```

### Argumen dari command line

| Variabel | Arti |
| :--- | :--- |
| `$0` | Nama script yang dijalankan |
| `$1`, `$2` | Argumen ke-1, ke-2 |
| `$#` | Jumlah argumen |
| `$@` | Semua argumen |
| `$?` | Exit code command sebelumnya (`0` berarti sukses) |

Contoh:
```bash
#!/bin/bash
echo "Script: $0"
echo "Target folder: $1"
echo "Total argumen: $#"
```

Jalankan dengan `./cek.sh /home/pi/proyek`.

---

## 3. Input dari user (`read`)

```bash
#!/bin/bash
read -p "Masukkan nama environment: " ENV
echo "Menyiapkan $ENV..."
```

---

## 4. Kondisi (`if`, `elif`, `else`)

Perhatikan spasi di dalam `[ ... ]`, wajib ada.

```bash
#!/bin/bash
FILE="$1"

if [ -f "$FILE" ]; then
    echo "$FILE ditemukan."
elif [ -d "$FILE" ]; then
    echo "$FILE adalah folder."
else
    echo "$FILE tidak ada."
fi
```

Operator yang sering dipakai:
- `-f path`: path adalah file biasa
- `-d path`: path adalah folder
- `-z "$VAR"`: string kosong
- `"$A" = "$B"`: string sama
- `$A -eq $B`, `-ne`, `-gt`, `-lt`: perbandingan angka

---

## 5. Perulangan (`for` dan `while`)

```bash
# Loop daftar nilai
for svc in ssh nginx; do
    echo "Cek status: $svc"
    systemctl is-active "$svc"
done

# Loop file dengan ekstensi .log
for f in *.log; do
    echo "File log: $f"
done

# Loop counter dengan while
i=1
while [ $i -le 3 ]; do
    echo "Percobaan ke-$i"
    i=$((i + 1))
done
```

---

## 6. Berhenti otomatis saat ada error (`set -euo pipefail`)

Secara default, Bash tetap lanjut ke baris berikutnya meski command di atasnya gagal. Untuk script deploy atau backup, taruh baris ini di bagian atas:

```bash
#!/bin/bash
set -euo pipefail
```

- `-e`: hentikan script begitu ada command yang gagal (exit code selain `0`).
- `-u`: anggap error jika ada variabel yang belum didefinisikan.
- `-o pipefail`: tangkap error di dalam rangkaian pipe (`cmd1 | cmd2`).

---

## 7. Contoh script untuk cek kondisi server

```bash
#!/bin/bash
set -euo pipefail

echo "=== Host ==="
hostname
ip -br a

echo "=== Disk & RAM ==="
df -h /
free -h

echo "=== Status SSH ==="
systemctl is-active ssh
```

Simpan sebagai `cek-server.sh`, jalankan `chmod +x cek-server.sh`, lalu eksekusi `./cek-server.sh` saat baru masuk ke Raspberry Pi atau VPS.

---

[← 05. GitHub & Kolaborasi](./05-GitHub-Kolaborasi.md) | [Beranda](./README.md) | [Cheat Sheet →](./Cheat-Sheet.md)

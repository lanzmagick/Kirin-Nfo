# Panduan Linux dan Terminal

Nota ini merangkumi arahan asas untuk mengurus fail, proses, permission, rangkaian dan servis Linux.

## 1. Navigasi dan fail

```bash
pwd                 # lokasi semasa
ls -lah             # senarai fail termasuk fail tersembunyi
cd /path/to/folder  # tukar direktori
mkdir -p data/logs  # cipta direktori bertingkat
cp source.txt copy.txt
mv old.txt new.txt
rm file.txt
```

Berhati-hati dengan `rm -rf`. Semak direktori semasa dan sasaran sebelum menjalankan arahan pemadaman.

## 2. Baca dan cari teks

```bash
cat file.txt
less file.txt
head -n 20 file.txt
tail -f app.log
grep -Rni "error" ./logs
find . -type f -name "*.log"
```

## 3. Permission dan pemilik

```bash
ls -l
chmod 644 config.example
chmod 755 script.sh
chown user:group file.txt
```

Permission lazim:
- `644`: pemilik boleh baca/tulis, pengguna lain baca.
- `755`: pemilik boleh baca/tulis/execute, pengguna lain baca/execute.

Jangan gunakan `chmod 777` sebagai penyelesaian umum. Tetapkan permission minimum yang diperlukan.

## 4. Proses dan servis

```bash
ps aux
top
pgrep -a process_name
kill PID
systemctl status service-name
sudo systemctl restart service-name
journalctl -u service-name -n 100 --no-pager
```

Gunakan `kill` dengan berhati-hati. Kenal pasti proses dan pemiliknya sebelum menghentikannya.

## 5. Rangkaian

```bash
ip addr
ip route
ping example.com
curl -I https://example.com
ss -tulpn
dig example.com
```

Ping yang gagal tidak semestinya bermaksud laman web tidak boleh dicapai kerana ICMP mungkin disekat.

## 6. SSH

```bash
ssh user@server.example
scp file.zip user@server.example:/tmp/
```

Lindungi private key dengan permission ketat. Jangan hantar private key kepada sesiapa. Untuk server awam, gunakan key-based authentication, kemas kini sistem dan hadkan akses.

## 7. Backup dan operasi selamat

Sebelum mengubah konfigurasi penting:
1. buat salinan fail;
2. semak syntax konfigurasi;
3. rancang cara rollback;
4. uji perubahan;
5. pantau log selepas restart.

Jangan menjalankan arahan daripada internet dengan `sudo` tanpa memahami kandungannya.

## Rujukan

- [GNU Coreutils Manual](https://www.gnu.org/software/coreutils/manual/)
- [systemd Documentation](https://www.freedesktop.org/software/systemd/man/)
- [OpenSSH Manual](https://www.openssh.com/manual.html)

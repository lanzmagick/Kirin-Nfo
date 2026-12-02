# Linux: Kit Diagnostik Terminal

Dokumen ini mengumpulkan arahan untuk mencari masalah fail, proses, servis, storage dan rangkaian. Kebanyakan arahan boleh dijalankan tanpa sudo; gunakan kuasa root hanya apabila diperlukan.

## 1. Kenal pasti sistem dan lokasi

%%%bash
pwd
uname -a
cat /etc/os-release
whoami
id
%%%

Semak direktori semasa sebelum menyalin, memindah atau memadam fail.

## 2. Cari fail dan teks

%%%bash
find . -type f -name "*.log"
find . -type f -size +100M
grep -Rni --include="*.log" "error" ./logs
%%%

- find: cari berdasarkan nama, jenis, saiz, masa atau metadata.
- grep: cari teks dan pattern.
- -n: paparkan nombor baris.
- -i: abaikan huruf besar/kecil.
- -R: cari secara rekursif.

Gunakan -- sebelum pattern yang mungkin bermula dengan tanda sengkang supaya ia tidak dianggap sebagai option.

## 3. Ruang disk dan penggunaan folder

%%%bash
df -h
df -i
du -sh ./*
du -xhd1 /
%%%

df menunjukkan penggunaan filesystem. df -i memeriksa inode. du menganggarkan penggunaan ruang oleh fail/direktori. Jangan padam fail sistem hanya kerana satu direktori nampak besar; kenal pasti pemilik dan kegunaannya dahulu.

## 4. Proses dan penggunaan resource

%%%bash
ps aux
pgrep -af nginx
top
free -h
uptime
%%%

Jika proses perlu dihentikan, cuba kaedah graceful dahulu. Pastikan PID betul sebelum menggunakan kill. Elakkan kill -9 sebagai langkah pertama kerana proses tidak sempat membersihkan resource.

## 5. systemd dan logs

%%%bash
systemctl status nama-servis
systemctl list-units --type=service --state=failed
journalctl -u nama-servis -n 100 --no-pager
journalctl -u nama-servis -f
%%%

systemctl status memberi gambaran ringkas; journalctl membantu membaca log. Semak ejaan service unit dan masa kejadian. Jangan terus restart berulang kali tanpa membaca punca kegagalan.

## 6. Sambungan rangkaian

%%%bash
ip addr
ip route
ss -tulpn
getent hosts example.com
curl -I https://example.com
%%%

- ip addr: interface dan alamat IP.
- ip route: routing table.
- ss: socket yang sedang listen atau bersambung.
- getent hosts: semak resolusi nama.
- curl -I: minta response header HTTP.

Bezakan masalah DNS, routing, firewall, TLS dan aplikasi. Satu kegagalan curl tidak semestinya bermaksud server mati.

## 7. Permission dan ownership

%%%bash
stat file.txt
ls -lah
chmod 640 config.ini
chmod 750 deploy.sh
chown user:group file.txt
%%%

Contoh permission:
- 640: pemilik baca/tulis, kumpulan baca, pengguna lain tiada akses.
- 750: pemilik baca/tulis/execute, kumpulan baca/execute.
- 755: pemilik baca/tulis/execute, yang lain baca/execute.

Gunakan permission minimum. Jangan jadikan chmod -R 777 penyelesaian umum.

## 8. Pipeline dan exit code

%%%bash
command_a | command_b
echo "$?"
%%%

Tanpa tetapan tambahan, exit code pipeline biasanya mewakili arahan terakhir. Dalam Bash, set -o pipefail membantu pipeline gagal jika salah satu arahan gagal.

%%%bash
#!/usr/bin/env bash
set -Eeuo pipefail
grep -Rni "ERROR" ./logs | head -n 20
%%%

set -e mempunyai pengecualian tingkah laku dalam beberapa konteks shell. Uji script dan kendalikan status command kritikal secara eksplisit.

## 9. Arahan berisiko

Sebelum menjalankan rm, mv, chmod -R, chown -R atau arahan wildcard:
1. Cetak path sasaran.
2. Pastikan path bukan kosong atau root yang tidak dimaksudkan.
3. Jalankan arahan senarai/dry-run jika disokong.
4. Pastikan backup tersedia untuk perubahan besar.
5. Jangan salin arahan tanpa memahami setiap option.

## Dokumentasi rujukan

- [GNU Coreutils manual](https://www.gnu.org/software/coreutils/manual/)
- [findutils manual](https://www.gnu.org/software/findutils/manual/)
- [systemd documentation](https://www.freedesktop.org/software/systemd/man/)
- [Linux man-pages](https://www.man7.org/linux/man-pages/)

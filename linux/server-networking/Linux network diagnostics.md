# Linux: Diagnosis Rangkaian dan Sambungan Server

Gunakan panduan ini untuk mengasingkan masalah rangkaian mengikut lapisan. Jalankan arahan dengan akaun biasa dahulu; gunakan `sudo` hanya apabila akses maklumat atau operasi memang memerlukannya.

## 1. Semak interface dan alamat IP

```bash
ip -brief address
ip link
ip route
```

- `ip -brief address` memaparkan interface dan alamat IP secara ringkas.
- `ip link` menunjukkan status interface.
- `ip route` menunjukkan laluan dan default gateway.

Jika interface DOWN atau tiada alamat IP yang dijangka, periksa sambungan, DHCP, konfigurasi network manager dan log sistem.

## 2. Semak DNS

```bash
getent hosts example.com
dig example.com
dig example.com A
dig example.com AAAA
```

`getent` menguji resolusi nama melalui konfigurasi sistem. `dig` memberi maklumat DNS lebih terperinci jika pakej DNS tools tersedia.

Bezakan:
- DNS gagal: hostname tidak dapat dipetakan kepada alamat.
- Routing gagal: alamat sudah diketahui tetapi rangkaian tidak dapat dicapai.
- Service gagal: host boleh dicapai tetapi port/service tidak memberi respons yang betul.

## 3. Semak port yang sedang digunakan

```bash
ss -tulpn
ss -ltnp
ss -lunp
```

- `-t`: TCP.
- `-u`: UDP.
- `-l`: listening socket.
- `-p`: proses yang memiliki socket.
- `-n`: paparkan alamat dan port dalam bentuk nombor.

Untuk melihat sama ada aplikasi mendengar pada port yang dijangka, periksa bind address seperti `127.0.0.1`, `0.0.0.0` atau alamat interface tertentu. Bind pada loopback hanya menerima sambungan dari host yang sama.

## 4. Uji sambungan HTTP/TLS

```bash
curl -I https://example.com
curl -v https://example.com
```

`-I` meminta header sahaja jika server menyokongnya. `-v` memaparkan proses sambungan, DNS, TLS dan HTTP.

Jangan kongsi output verbose tanpa menapis cookie, authorization header, token atau parameter URL yang sensitif.

## 5. Uji port TCP

```bash
nc -vz example.com 443
```

Ini menguji sama ada sambungan TCP ke port tersebut boleh diwujudkan. Kejayaan TCP tidak membuktikan aplikasi HTTP berfungsi; ia hanya mengesahkan lapisan sambungan port.

Untuk UDP, ujian generik lebih sukar kerana UDP tidak memerlukan handshake. Gunakan tool/protokol khusus dan semak firewall kedua-dua hujung.

## 6. Semak laluan rangkaian

```bash
tracepath example.com
traceroute example.com
```

Sesetengah router menyekat atau tidak menjawab probe traceroute. Baris yang tidak menjawab tidak semestinya bermaksud trafik sebenar terhenti di situ.

## 7. Semak firewall

Bergantung pada distro dan firewall yang digunakan:

```bash
sudo ufw status verbose
sudo nft list ruleset
```

Jangan mengaktifkan atau mematikan firewall secara membuta tuli pada server remote kerana tindakan itu boleh memutuskan SSH. Sebelum mengubah rules:
1. Sediakan sesi akses alternatif atau console provider.
2. Catat rules semasa.
3. Tambah rule khusus untuk port/protokol yang diperlukan.
4. Uji sambungan baru.
5. Pastikan sesi SSH sedia ada tidak menjadi satu-satunya laluan pemulihan.

## 8. Semak service dan log

```bash
systemctl status nama-service
journalctl -u nama-service --since "30 minutes ago"
journalctl -p warning..alert -b
```

Ganti `nama-service` dengan nama unit sebenar. Semak log aplikasi bersama status socket, environment dan konfigurasi reverse proxy.

## 9. Kaedah isolasi masalah

| Ujian | Jika gagal, fokus pada |
|---|---|
| Interface dan IP | NIC, Wi-Fi/Ethernet, DHCP, konfigurasi OS |
| Default route | Gateway, routing table dan network provider |
| DNS | Resolver, DNS server, domain dan konfigurasi |
| TCP port | Firewall, service listener, NAT dan security group |
| TLS | Certificate, hostname, waktu sistem, cipher/proxy |
| HTTP response | Reverse proxy, route, app log dan authorization |

Jangan terus ubah DNS apabila masalah sebenar ialah firewall atau service tidak mendengar pada port.

## 10. Maklumat yang patut dikumpul untuk laporan bug

- Distro dan versi kernel.
- Nama interface dan statusnya (padam alamat awam/peribadi sensitif jika perlu).
- Arahan yang dijalankan dan output yang telah ditapis.
- Host/port sasaran.
- Masa kegagalan dan timezone.
- Service serta log berkaitan.
- Perubahan konfigurasi terakhir.

Jangan lampirkan private key SSH, password, cookie atau access token.

## Rujukan rasmi

- [ip manual](https://man7.org/linux/man-pages/man8/ip.8.html)
- [ss manual](https://man7.org/linux/man-pages/man8/ss.8.html)
- [curl manual](https://curl.se/docs/manpage.html)
- [systemd journalctl](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html)
- [nftables wiki](https://wiki.nftables.org/)

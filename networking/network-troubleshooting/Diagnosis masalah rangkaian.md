# Diagnosis Masalah Rangkaian

Diagnosis yang sistematik mengelakkan perubahan konfigurasi secara rambang. Uji dari lapisan paling bawah dan rekod hasil setiap langkah.

## 1. Tentukan skop

Tanya:
- Satu peranti atau semua peranti terjejas?
- Semua laman atau satu domain sahaja?
- Wi-Fi dan Ethernet kedua-duanya gagal?
- Masalah berlaku sepanjang masa atau sekejap?
- Adakah perubahan router, DNS, firewall atau ISP baru dibuat?

## 2. Periksa interface dan gateway

~~~bash
ip -brief address
ip route
~~~

Pastikan interface aktif, alamat IP betul dan default route wujud. Pada Windows, arahan setara termasuk ipconfig dan route print.

## 3. Bezakan IP dengan DNS

Cuba capai alamat IP yang diketahui terlebih dahulu. Kemudian uji nama domain menggunakan nslookup atau dig. Jika IP boleh dicapai tetapi nama tidak resolve, fokus pada DNS resolver.

## 4. Uji service

~~~bash
curl -I --max-time 10 https://example.com
nc -vz example.com 443
~~~

TCP connection berjaya tidak membuktikan aplikasi memberi response yang betul. Periksa TLS handshake, HTTP status dan application logs.

## 5. Latency dan packet loss

Ping boleh membantu mengukur round-trip time dan packet loss, tetapi sesetengah network menapis ICMP. Gunakan ujian berulang dan bandingkan beberapa destinasi, jangan simpulkan berdasarkan satu packet.

## 6. Packet capture

Wireshark atau tcpdump boleh membantu melihat DNS query, TCP handshake, retransmission dan reset. Capture hanya trafik yang anda dibenarkan pantau. Data capture mungkin mengandungi maklumat peribadi atau credential; lindungi failnya.

## 7. Jangan lupa konfigurasi keselamatan

Periksa firewall host, router ACL, VPN, proxy, security group dan DNS filter. Ubah satu perkara pada satu masa dan simpan konfigurasi asal supaya boleh rollback.

## 8. Format laporan masalah

Sertakan OS, masa dan timezone, interface, destinasi, arahan yang diuji, output ditapis dan perubahan terakhir. Padam public IP atau identifier sensitif sebelum berkongsi laporan secara umum.

## Rujukan rasmi

- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/)
- [tcpdump Manual](https://www.tcpdump.org/manpages/tcpdump.1.html)
- [IETF RFC Editor](https://www.rfc-editor.org/)

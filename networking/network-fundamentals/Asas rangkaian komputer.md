# Asas Rangkaian Komputer

Rangkaian membolehkan peranti bertukar data. Untuk mendiagnosis masalah, fahami bagaimana data bergerak dari aplikasi ke medium fizikal dan ke destinasi.

## 1. Model TCP/IP

Model praktikal biasanya dihuraikan melalui lapisan link, internet, transport dan application. Model OSI pula menggunakan tujuh lapisan sebagai rangka rujukan pembelajaran. Kedua-duanya membantu mengasingkan punca masalah, bukan gambaran tepat setiap implementasi.

## 2. Alamat IP dan subnet

IPv4 menggunakan alamat 32-bit dan IPv6 menggunakan alamat 128-bit. Prefix CIDR menunjukkan berapa bit awal yang digunakan sebagai network prefix.

Contoh: 192.0.2.10/24 menggunakan prefix 24 bit. Julat host dan broadcast dikira berdasarkan subnet dan peraturan IPv4; IPv6 tidak menggunakan broadcast seperti IPv4.

## 3. Router dan switch

Switch menghubungkan peranti pada rangkaian setempat dan memajukan frame berdasarkan alamat MAC. Router memajukan paket antara rangkaian berdasarkan routing table. Access point menyediakan sambungan wireless kepada LAN.

## 4. DHCP dan DNS

DHCP boleh memberikan alamat IP, subnet, gateway dan resolver DNS kepada client. DNS menterjemah nama domain kepada rekod seperti A, AAAA, MX dan TXT.

## 5. TCP dan UDP

TCP menyediakan aliran byte yang boleh dipercayai dan berorientasikan sambungan. UDP menghantar datagram tanpa jaminan retransmission pada lapisan transport. Aplikasi memilih protokol berdasarkan keperluan.

## 6. Topologi dan segmentasi

Segmentasi memisahkan rangkaian mengikut fungsi, tahap kepercayaan atau lokasi. VLAN boleh mewujudkan broadcast domain berasingan pada infrastruktur yang menyokongnya. Routing dan firewall mengawal aliran antara segment.

## 7. Semakan asas

~~~bash
ip address
ip route
ping 1.1.1.1
nslookup example.com
~~~

Gunakan alamat ujian yang sesuai. Ping yang gagal tidak semestinya membuktikan rangkaian tiada kerana ICMP boleh disekat.

## Rujukan rasmi

- [IETF RFC Editor](https://www.rfc-editor.org/)
- [RFC 1122: Requirements for Internet Hosts](https://www.rfc-editor.org/rfc/rfc1122)
- [Cloudflare Learning Center](https://www.cloudflare.com/learning/)

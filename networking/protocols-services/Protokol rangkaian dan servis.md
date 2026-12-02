# Protokol Rangkaian dan Servis

Protokol menetapkan format mesej dan aturan komunikasi antara sistem. Memahami fungsi dan lapisan protokol membantu memilih tool diagnosis yang betul.

## 1. DNS

DNS menggunakan rekod untuk menyimpan maklumat domain. Jenis biasa:
- A: alamat IPv4.
- AAAA: alamat IPv6.
- CNAME: alias kepada nama kanonik.
- MX: mail exchanger.
- TXT: teks untuk konfigurasi dan pengesahan domain.
- NS: nameserver autoritatif.

Semak jawapan, TTL dan nameserver yang menjawab sebelum menukar rekod.

## 2. DHCP

DHCP lazimnya menggunakan proses Discover, Offer, Request dan Acknowledge. Lease mempunyai tempoh; client perlu memperbaharui sebelum tamat.

## 3. HTTP dan HTTPS

HTTP ialah protokol request-response. Method biasa termasuk GET, POST, PUT, PATCH dan DELETE. Status code dibahagikan kepada kelas 1xx hingga 5xx. HTTPS ialah HTTP melalui TLS.

Jangan meletakkan credential dalam URL query jika ia boleh bocor melalui log atau browser history. Gunakan authorization header atau cookie yang dikonfigurasi dengan selamat.

## 4. TLS

TLS melindungi confidentiality dan integrity sambungan serta mengesahkan identiti server melalui sijil. Semak hostname, certificate chain, tempoh sah, masa sistem dan konfigurasi trust apabila handshake gagal.

## 5. SSH

SSH digunakan untuk remote login, command execution dan tunneling. Gunakan key yang dilindungi passphrase, hadkan akses akaun dan matikan kaedah login yang tidak diperlukan selepas menguji kaedah alternatif.

## 6. Email protocols

SMTP menghantar email. IMAP dan POP3 digunakan untuk mendapatkan email dengan model penyegerakan yang berbeza. Authentication dan TLS perlu dikonfigurasi mengikut penyedia.

## 7. Port bukan keselamatan

Port number hanya mengenal pasti service endpoint. Menukar port default bukan pengganti authentication, firewall, patching atau encryption.

## Rujukan rasmi

- [IETF RFC Editor](https://www.rfc-editor.org/)
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [RFC 8446: TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446)
- [RFC 1034: DNS Concepts](https://www.rfc-editor.org/rfc/rfc1034)

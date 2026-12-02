# Penyunting Bermusik — Release Channel

Repo ini **hanya jalur distribusi update** untuk web tool Penyunting Bermusik.
Tidak ada source code di branch ini. Setiap rilis berisi:

- `latest.json` — manifest versi + SHA-256 tiap file
- `latest.json.sig` — tanda tangan RSA-SHA256
- `penyunting-bermusik-<versi>.tar.gz` — paket update untuk server
- `penyunting-bermusik-<versi>.zip` — paket instalasi manual

Server yang sudah memakai updater akan mengecek rilis ini secara berkala,
memverifikasi tanda tangan dengan public key yang ditanam di `updater.js`,
lalu restart sendiri. Hanya pemegang private key yang bisa menerbitkan
update yang sah.

Panduan lengkap ada di `README.md` di dalam paket aplikasi.

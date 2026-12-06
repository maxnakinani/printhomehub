# PrintHub

Print server rumah berbasis **CUPS** dengan web sendiri, supaya satu printer bisa dipakai dari **semua jaringan WiFi** di rumah.

- Upload dan cetak PDF, gambar, dan teks dari browser mana pun (port **5142**)
- Antrean cetak, tombol batal, status dan level tinta printer
- Tombol **Hubungkan perangkat**: alamat siap pakai untuk Windows, macOS, Linux, dan profil **AirPrint** untuk iPhone/iPad
- Widget iFrame dan URL ping untuk **Homarr** (`/widget.html`, `/api/health`)
- Status node dan VM **Proxmox** (opsional, token read-only)

## Port

| Port | Fungsi |
|---|---|
| 5142 | Web PrintHub (diatur Runtipi) |
| 631 | CUPS / IPP, termasuk Admin CUPS di `/admin` (user `print`) |

## Setelah dipasang

1. Buka `http://IP-SERVER:5142`.
2. Tambahkan printer lewat *Tambah printer jaringan* atau Admin CUPS (`http://IP-SERVER:631/admin`) dan pastikan statusnya **Shared**.
3. Klik **Hubungkan perangkat** pada printer untuk alamat Windows, macOS, dan profil iPhone.

Jangan membuka port 631 atau 5142 langsung ke internet. Untuk akses dari luar rumah, pakai Tailscale.

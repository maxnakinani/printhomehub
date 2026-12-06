# PrintHub — App Store Runtipi

App store kecil berisi satu aplikasi, **PrintHub** (web 5142, CUPS/IPP 631).

```
apps/printhub/
├── config.json            metadata, port 5142, form install
├── docker-compose.yml     3 service + x-runtipi (schema_version 2)
└── metadata/
    ├── description.md
    └── logo.jpg
```

Seluruh file aplikasi (server Python, UI, konfigurasi nginx dan CUPS) sudah **disematkan di dalam `docker-compose.yml`** lewat bagian `configs`, jadi tidak ada file lain yang perlu disalin ke server.

## Cara pasang

1. Buat repositori **publik** di GitHub, mis. `printhub-appstore`, lalu unggah isi folder ini (folder `apps/` ada di root repositori).
2. Di `apps/printhub/config.json`, ganti `source` dengan URL repositori Anda (opsional, hanya informasi).
3. Di Runtipi: **Settings → App Stores → Add App Store** → tempel `https://github.com/USERNAME/printhub-appstore` → simpan, lalu **Update App Stores**.
4. Buka **App Store** Runtipi → cari **PrintHub** → *Install*. Isi form:
   - **Password admin CUPS** (wajib)
   - **IP server** (disarankan, mis. `192.168.1.50`)
   - kolom lain opsional (password web, integrasi Proxmox)
5. Buka `http://IP-RUNTIPI:5142`.

## Port

| Port | Fungsi |
|---|---|
| **5142** | Web PrintHub (dipetakan otomatis oleh Runtipi ke nginx) |
| **631** | CUPS / IPP dan Admin CUPS (`/admin`, user `print`) |

Jika port 631 sudah dipakai di host (mis. CUPS lain), ubah `"631:631"` di `docker-compose.yml` dan sesuaikan `PUBLIC_IPP_PORT`.

## Homarr (status printer real time)

- Widget iFrame (online/offline, error, tinta; diperbarui tiap 5 detik): `http://IP-RUNTIPI:5142/widget.html?theme=dark`
- Tile per printer dengan ping: `http://IP-RUNTIPI:5142/api/status/NAMA_PRINTER` → hijau (200) = online tanpa error, merah (503) = offline atau error
- Tile PrintHub secara umum: ping `http://IP-RUNTIPI:5142/api/health` (hanya memeriksa CUPS)
- Semua printer sekaligus (JSON): `http://IP-RUNTIPI:5142/api/status`
- Status diperiksa langsung ke printer (IPP/TCP) tiap 10 detik. Printer `usb://` dan `dnssd://` hanya terbaca dari CUPS. Detail ada di `README.md` paket Portainer, bagian 7.

Langkah penggunaan (tambah printer, hubungkan Windows/macOS/iPhone, Tailscale, integrasi Proxmox) sama dengan `README.md` pada paket PrintHub sebelumnya; ganti port `8631` dengan `5142`.

## Catatan

- Memerlukan Runtipi versi yang mendukung `docker-compose.yml` dengan `x-runtipi` (`schema_version: 2`).
- Printer USB: lakukan USB passthrough di Proxmox, lalu aktifkan baris `/dev/bus/usb` dan `device_cgroup_rules` pada service `printhub-cups`.
- Data CUPS (daftar printer dan antrean) disimpan di volume Docker `printhub-cups-config` dan `printhub-cups-spool`.
- Format ini sudah saya periksa terhadap dokumentasi Runtipi dan divalidasi dengan `docker compose config`, tetapi belum dicoba di instalasi Runtipi sungguhan.

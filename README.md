# Stardew CloudSync – Server WebDAV di VPS

Server WebDAV (hacdias/webdav, ringan) + Caddy (HTTPS otomatis) untuk mod **CloudSync**.

## Prasyarat
- VPS Linux dengan Docker + Docker Compose plugin
- Domain/subdomain (mis. `sync.domainmu.com`) yang A record-nya mengarah ke IP VPS
- Port 80 dan 443 terbuka di firewall VPS

## Struktur folder
```
.env.example          # template variabel environment
docker-compose.yml    # definisi service
src/config.yml        # konfigurasi WebDAV
src/Caddyfile         # konfigurasi Caddy (HTTPS)
```

## Buat hash password (wajib)
Password disimpan sebagai hash bcrypt di file `.env` (variabel `WEBDAV_PASSWORD_HASH`). Generate hash dengan:

```bash
# Dengan htpasswd (paket apache2-utils di Linux, atau sudah ada di macOS)
htpasswd -nbBC 10 "" 'PASSWORD_KAMU' | cut -d: -f2
```

Hasilnya berbentuk `$2y$10$...`. Di `.env`, setiap `$` harus ditulis `$$`.

## Langkah deploy

```bash
# 1. Upload folder ini ke VPS, lalu masuk ke folder tersebut
cd stardew-cloudsync-server

# 2. Isi .env (DOMAIN, WEBDAV_USERNAME, WEBDAV_PASSWORD_HASH, WEBDAV_HOST_PORT)
cp .env.example .env
nano .env

# 3. Jalankan
docker compose up -d

# 4. Cek log
docker compose logs -f
```

Data save tersimpan di folder `./data` di VPS. Container berjalan sebagai UID 1000, jadi folder `data` harus bisa ditulis oleh UID tersebut:

```bash
mkdir -p data && sudo chown -R 1000:1000 data
```

## Pengaturan di mod (config.json / GMCM)

| Setting        | Nilai                                  |
|----------------|----------------------------------------|
| NextcloudUrl   | `https://sync.domainmu.com`            |
| Username       | sama dengan `WEBDAV_USERNAME` di `.env` |
| Password       | password asli (bukan hash)             |
| RemotePath     | `/StardewSync` (default)               |

Lalu di game jalankan `cloudsync status` untuk memastikan koneksi berhasil.

## Tes manual dari terminal

```bash
curl -u USER:PASS -X PROPFIND -H "Depth: 0" https://sync.domainmu.com/
```
Jika mengembalikan `207 Multi-Status`, server sudah siap.

## Migrasi dari rclone

Kalau sebelumnya memakai versi rclone:
1. `docker compose down`
2. Ganti `src/config.yml` dan `docker-compose.yml` dengan versi baru, lalu isi `.env` dengan hash password.
3. Perbaiki kepemilikan data: `sudo chown -R 1000:1000 data` (file dari rclone kemungkinan dimiliki root).
4. `docker compose up -d`

Isi folder `./data` tetap bisa dipakai karena formatnya file biasa.

## Perintah berguna
```bash
docker compose ps            # status container
docker compose restart       # restart
docker compose down          # stop (data di ./data tetap aman)
docker compose pull && docker compose up -d   # update image
```

## Catatan
- Jangan expose port 6065 langsung ke internet; biarkan lewat Caddy (HTTPS).
- `.env` dan `data/` sudah di-ignore git. Jangan commit `.env` yang berisi hash atau domain asli.
- Backup folder `./data` secara berkala.

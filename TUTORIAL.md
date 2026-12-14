# Panduan Lengkap Setup 9Router + Headroom di VPS Altare

Dokumentasi langkah demi langkah untuk men-*deploy* dan menjalankan **9Router** serta **Headroom Proxy** pada layanan VPS Sandbox gratis di [Altare](https://altare.gg).

---

## Daftar Isi
- [1. Prasyarat](#1-prasyarat)
- [2. Registrasi & Klaim Bonus](#2-registrasi--klaim-bonus)
- [3. Membuat & Mengakses VPS Sandbox](#3-membuat--mengakses-vps-sandbox)
- [4. Provisioning OS & Instalasi Dependensi](#4-provisioning-os--instalasi-dependensi)
- [5. Konfigurasi Port](#5-konfigurasi-port)
- [6. Menjalankan 9Router & Headroom](#6-menjalankan-9router--headroom)
- [7. Menjaga Layanan Tetap Aktif (Background)](#7-menjaga-layanan-tetap-aktif-background)
- [8. Verifikasi & Troubleshooting](#8-verifikasi--troubleshooting)

---

## 1. Prasyarat
- Akun **Google** aktif.
- Smartphone **Android** (untuk menginstal aplikasi pendamping Altare dan verifikasi QR).
- Akun **Discord** (opsional, digunakan untuk klaim bonus *bolt*).
- Klien SSH di perangkat lokal (Terminal, Windows Terminal / PowerShell, atau Termius).

---

## 2. Registrasi & Klaim Bonus
1. Buka situs [altare.gg](https://altare.gg) lalu klik **Connect with Google**.
2. Selesaikan proses autentikasi OAuth hingga diarahkan ke halaman dashboard.
3. Unduh dan instal aplikasi pendamping Altare di smartphone Android Anda.
4. Buka aplikasi tersebut, ketuk **Link this phone**, lalu pindai (*scan*) **QR code** yang tampil pada layar browser PC Anda.
5. Setelah perangkat terhubung, buka menu **Account Settings** di dashboard web.
6. Gulir (*scroll*) ke bagian paling bawah, lalu hubungkan akun **Discord** Anda untuk mendapatkan bonus *bolt*.

---

## 3. Membuat & Mengakses VPS Sandbox
1. Dari dashboard Altare, klik **Create App**.
2. Pilih kategori **Software** → **Sandboxes**.
3. Pilih sistem operasi yang diinginkan, misalnya **Ubuntu 24.04**.
4. Gulir ke bawah untuk mengatur metode autentikasi:
   - Atur **password** root/user, **atau**
   - Masukkan **SSH Public Key** (`~/.ssh/id_ed25519.pub` atau `~/.ssh/id_rsa.pub`) agar proses login SSH lebih cepat dan aman tanpa password.
5. Konfirmasi pembuatan dan tunggu hingga status *deployment* selesai (`Running`).
6. Buka tab **Overview** pada detail app untuk melihat informasi koneksi SSH (IP/Host, Port SSH, dan Username).
7. Hubungkan ke VPS melalui terminal lokal:
   ```bash
   ssh <username>@<ip-atau-host-vps> -p <port-ssh>
   ```

---

## 4. Provisioning OS & Instalasi Dependensi
Setelah berhasil masuk ke terminal VPS, jalankan perintah berikut secara berurutan:

### 4.1 Update Sistem & Paket Dasar
Pasang `libatomic1` (diperlukan oleh runtime Node.js modern di lingkungan minimal), `curl`, `ca-certificates`, dan `tmux` (opsional untuk manajemen sesi background):
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y libatomic1 curl ca-certificates python3-pip tmux
```

### 4.2 Instal NVM & Node.js LTS
1. Unduh dan jalankan skrip instalasi `nvm` (*Node Version Manager*):
   ```bash
   curl -o- [https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh](https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh) | bash
   ```
2. Muat ulang konfigurasi shell agar perintah `nvm` langsung dikenali:
   ```bash
   source ~/.bashrc
   ```
3. Pasang Node.js versi LTS beserta `npm`:
   ```bash
   nvm install --lts
   nvm use --lts
   ```
4. Pastikan Node.js dan `npm` sudah terpasang dengan benar:
   ```bash
   node -v
   npm -v
   ```

### 4.3 Instal 9Router & Headroom
1. Pasang **9Router** secara global via `npm`:
   ```bash
   npm install -g 9router
   ```
2. Pasang **Headroom Proxy** (`headroom-ai[proxy]`) via `pip`:
   ```bash
   pip install --break-system-packages "headroom-ai[proxy]"
   ```
   > **Catatan:** Flag `--break-system-packages` digunakan pada Ubuntu 24.04 agar `pip` dapat memasang paket di lingkungan Python sistem tanpa membuat *virtual environment* terpisah.

---

## 5. Konfigurasi Port
1. Kembali ke dashboard web Altare, buka menu **Team** (menu ini akan muncul setelah *app* selesai dibuat).
2. Tambahkan alokasi **port baru**.
3. Sistem akan menyediakan dua jenis port:
   - **Port SSH** (bawaan untuk akses remote terminal).
   - **Port Web** (nomor port acak/random untuk layanan aplikasi).
4. **Penting:** Jangan ubah atau hapus **Port SSH**. Catat nomor **Port Web** untuk digunakan oleh `9router`.

---

## 6. Menjalankan 9Router & Headroom
1. Jalankan `9router` menggunakan **Port Web** yang sudah dicatat pada langkah sebelumnya (ganti `<PORT_WEB>` dengan nomor port Anda):
   ```bash
   9router -p <PORT_WEB>
   ```
2. Jalankan `headroom` proxy di latar belakang (*background*):
   ```bash
   headroom proxy &
   ```

---

## 7. Menjaga Layanan Tetap Aktif (Background)
Jika Anda menjalankan `9router` langsung di sesi SSH utama, proses akan berhenti ketika koneksi SSH terputus. Gunakan `tmux` agar `9router` dan `headroom` tetap berjalan di latar belakang:

1. Buat sesi `tmux` baru:
   ```bash
   tmux new -s router
   ```
2. Jalankan `headroom` di latar belakang dan `9router` di sesi tersebut:
   ```bash
   headroom proxy &
   9router -p <PORT_WEB>
   ```
3. Keluar dari tampilan sesi tanpa mematikan proses (*detach*) dengan menekan tombol:
   - `Ctrl + B`, lalu lepas, kemudian tekan `D`.
4. Untuk kembali melihat log sesi kapan saja:
   ```bash
   tmux attach -t router
   ```

---

## 8. Verifikasi & Troubleshooting

| Cek | Perintah / Langkah | Hasil yang Diharapkan |
| :--- | :--- | :--- |
| **Status Proses** | `ps aux \| grep -E "9router\|headroom"` | Kedua proses (`9router` dan `headroom`) muncul dalam daftar aktif. |
| **Port Listening** | `ss -tulpn \| grep <PORT_WEB>` | `9router` berstatus `LISTEN` pada `<PORT_WEB>`. |
| **Akses Endpoint** | Buka `http://<IP_VPS>:<PORT_WEB>` atau domain proxy Altare | Halaman/API `9router` merespons tanpa *connection refused*. |

### Masalah Umum
- **`nvm: command not found` setelah instalasi:** Jalankan `export NVM_DIR="$HOME/.nvm" && [ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"` atau buka ulang sesi SSH.
- **Error `libatomic.so.1: cannot open shared object file`:** Pastikan paket `libatomic1` sudah terpasang melalui `sudo apt install -y libatomic1`.
- **Tidak bisa diakses dari luar:** Pastikan nomor port pada perintah `9router -p <PORT_WEB>` sama persis dengan **Port Web** yang terdaftar di menu **Team** Altare.

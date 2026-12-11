# Sikuli Agent Desktop - Public Beta (`v1.0.1-beta`)

Asisten akademik desktop Windows untuk mahasiswa **Universitas Muhammadiyah Riau (UMRI)** yang terhubung langsung ke portal `sikuli.umri.ac.id` dan `saira.umri.ac.id`.

> **Status Rilis:** Public Beta (`v1.0.1-beta`) · **Platform:** Windows 10 / 11 (64-bit)
> **Website Resmi:** [serojalabs.sbs/sikuli-agent-app](https://serojalabs.sbs/sikuli-agent-app) *(sedang dalam tahap pengembangan)*
> **Repositori ini hanya memuat informasi rilis & tautan unduhan (tanpa source code).**

---

## Unduh Sikuli Agent Desktop `v1.0.1-beta`

Pilih salah satu paket **Public Edition** pada halaman [GitHub Releases v1.0.1-beta](https://github.com/tuahafriadi/sikuli-agent-desktop/releases/tag/v1.0.1-beta):

| Paket | Format | Ukuran | Cocok Untuk | Tautan Unduhan |
| :--- | :--- | :--- | :--- | :--- |
| **Windows Installer** *(Disarankan)* | `.exe` (NSIS x64) | 22,17 MB | Pemakaian harian, install Per-User/Per-Machine, WebView2 otomatis, dan auto-update | [Unduh Installer](https://github.com/tuahafriadi/sikuli-agent-desktop/releases/download/v1.0.1-beta/Sikuli-Agent-Public-v1.0.1-setup.exe) |
| **Windows Portable** | `.exe` (Portable x64) | 30,54 MB | Jalankan langsung tanpa instalasi (bisa disimpan di folder pribadi/USB) | [Unduh Portable](https://github.com/tuahafriadi/sikuli-agent-desktop/releases/download/v1.0.1-beta/Sikuli-Agent-Public-v1.0.1-portable.exe) |
| **Checksum SHA-256** | `SHA256SUMS.txt` | < 1 KB | Verifikasi keaslian file sebelum dijalankan | [Lihat SHA256SUMS.txt](https://github.com/tuahafriadi/sikuli-agent-desktop/releases/download/v1.0.1-beta/SHA256SUMS.txt) |

---

## Fitur Utama

- **Smart Presensi:** memantau sesi presensi aktif secara berkala, notifikasi Windows + alarm suara, pengisian kode presensi 5 karakter dari salinan teks (seperti chat kelas), dan deteksi pertemuan terlewat.
- **Forum Samar Fase 1:** ruang diskusi kampus UMRI berbasis kanal dengan identitas alias pseudo-anonim (tanpa menampilkan NIM ke pengguna lain), balasan pesan, pelaporan konten, serta sinkronisasi adaptif.
- **Jadwal Kuliah & Ruang Tugas:** ringkasan jadwal mingguan, rincian pertemuan 1-16, unggah file tugas langsung dari aplikasi, serta *To Do List* dan *Calendar*.
- **Skor Kehadiran & Info Akademik:** persentase kehadiran, indikator syarat UAS (>= 75%), profil mahasiswa SAIRA, informasi *Prodi Saya* (Kurikulum OBE & RPS), serta *Berita* kampus UMRI.
- **Tampilan Modern & Ringan:** dibangun native (Tauri 2 + Rust), 3 pilihan tema (*Legacy Dark*, *Surfacer Light*, *Yumri Green*), efek kaca Windows 11 yang dapat diatur, system tray, dan layar kunci opsional.

### Perbandingan Akses FREE & PRO

| Fitur | FREE | PRO (Kode Redeem) |
| :--- | :--- | :--- |
| Sinkronisasi jadwal, tugas, skor kehadiran, kalender, berita, prodi, & Forum Samar | Termasuk | Termasuk |
| Akses pertemuan SIKULI | Minggu 1-8 | Minggu 1-16 penuh |
| Notifikasi presensi & pemantauan sesi | Termasuk | Termasuk |
| Smart Presensi penuh & latar belakang | Terbatas | Penuh |

---

## Persyaratan Sistem

- **OS:** Windows 10 (64-bit) atau Windows 11 (64-bit) dengan Microsoft Edge WebView2 Runtime (sudah terpasang bawaan di Windows 11 dan Windows 10 terbaru).
- **Koneksi:** Internet aktif untuk mengakses `sikuli.umri.ac.id` dan `saira.umri.ac.id`.

---

## Panduan Instalasi & Peringatan Windows SmartScreen

Karena rilis **`v1.0.1-beta`** masih berstatus **Public Beta** dan belum menggunakan sertifikat *Windows Authenticode Code Signing*, Windows Defender SmartScreen kemungkinan akan menampilkan peringatan *"Windows protected your PC"*.

### 1. Verifikasi Keaslian File (Disarankan)
Buka PowerShell di folder unduhan, lalu cocokkan output hash dengan [SHA256SUMS.txt](https://github.com/tuahafriadi/sikuli-agent-desktop/releases/download/v1.0.1-beta/SHA256SUMS.txt):

```powershell
Get-FileHash .\Sikuli-Agent-Public-v1.0.1-setup.exe -Algorithm SHA256
```

*(Nilai SHA-256 resmi juga dicantumkan di catatan rilis `v1.0.1-beta`.)*

### 2. Menjalankan Installer
1. Klik dua kali `Sikuli-Agent-Public-v1.0.1-setup.exe`.
2. Jika muncul jendela biru SmartScreen, klik **More info** (Info selengkapnya) -> **Run anyway** (Tetap jalankan).
3. Ikuti panduan instalasi sampai selesai, lalu masuk menggunakan akun SIKULI UMRI kamu.

---

## Keamanan & Privasi

- **Kredensial tetap di perangkat kamu:** Proses login dan pengambilan data SIKULI/SAIRA berjalan langsung dari laptop kamu (bukan lewat server pihak ketiga). Jika fitur *Ingat Sesi* diaktifkan, kredensial disimpan di **Windows Credential Manager**.
- **Tanpa bypass CAPTCHA:** Login mengikuti mekanisme resmi portal SIKULI UMRI.
- **Data minimal ke Data Center Seroja:** Aplikasi hanya mengirim informasi minimal yang diperlukan untuk pemeriksaan pembaruan, status lisensi, Forum Samar, dan laporan bug yang kamu kirim sendiri.
- **Hardening `v1.0.1-beta`:** *Content Security Policy (CSP)* aktif, tanpa rahasia hardcoded di kode sumber, dan verifikasi tanda tangan pembaruan aplikasi.

---

## Catatan Rilis `v1.0.1-beta`

- Penyeragaman istilah fitur menjadi **Smart Presensi**.
- Penambahan **1 Login - Official SIKULI & SAIRA** (webview resmi interaktif dengan opsi lewati SAIRA), isolasi sesi SAIRA per-NIM, serta tombol **FAQ** di layar login dan dashboard.
- Penambahan **Forum Samar Fase 1** dengan identitas alias pseudo-anonim dan polling adaptif.
- Dukungan installer universal Windows (mode install Per-User / Per-Machine, unduh WebView2 otomatis bila belum terpasang, serta pembersihan data & Windows Credential Manager opsional saat uninstall).
- Perbaikan sinkronisasi login WebView SIKULI resmi, tampilan biodata & tagihan semester aktif SAIRA, tabel Kurikulum OBE pada *Prodi Saya*, dan perbaikan tampilan modal/kontras light mode.
- Pengaturan transparansi efek kaca (*Custom Glass UI*) dan perbaikan *system tray*.
- Hardening keamanan (CSP aktif, penyimpanan kredensial murni Windows Credential Manager, dan pembersihan modul legacy).

---

## Laporkan Bug & Masukan

Karena ini adalah rilis **Public Beta**, masukan dari mahasiswa UMRI sangat membantu perbaikan menuju versi stabil:
- Buka tab **[Issues](https://github.com/tuahafriadi/sikuli-agent-desktop/issues)** di repositori ini, atau kirim melalui menu **Laporkan Bug** di dalam aplikasi.
- Sertakan versi aplikasi (`v1.0.1-beta`), versi Windows, langkah kejadian, dan tangkapan layar *(pastikan tidak menampilkan password atau data pribadi sensitif)*.

---

Dikembangkan oleh **Seroja Labs** · Website resmi: [serojalabs.sbs/sikuli-agent-app](https://serojalabs.sbs/sikuli-agent-app) *(sedang dalam tahap pengembangan)*.

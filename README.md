<div align="center">
  <img src="assets/sikuli-logo.png" alt="Sikuli Agent Desktop" width="144" height="144">
  <h1>Sikuli Agent — Desktop</h1>
  <p><sub><strong>🇮🇩 Bahasa Indonesia</strong> · <a href="#unduh-rilis-terbaru">Unduh</a> · <a href="#spesifikasi--persyaratan-sistem">Spesifikasi</a> · <a href="#fitur-utama">Fitur</a> · <a href="#keamanan--privasi-uu-pdp">Keamanan</a> · <a href="#troubleshooting--faq">FAQ</a></sub></p>
  <p>
    <a href="https://github.com/tuahafriadi/sikuli-agent-desktop/releases/latest"><img src="https://img.shields.io/github/v/release/tuahafriadi/sikuli-agent-desktop?label=release&color=10b981&style=flat-square" alt="Latest release"></a>
    <a href="https://github.com/tuahafriadi/sikuli-agent-desktop/releases"><img src="https://img.shields.io/github/downloads/tuahafriadi/sikuli-agent-desktop/total?label=downloads&color=0ea5e9&style=flat-square" alt="Total downloads"></a>
    <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0078d4?style=flat-square&logo=windows11&logoColor=white" alt="Windows 10/11 x64">
    <img src="https://img.shields.io/badge/Engine-Tauri%202%20%2B%20Rust-f97316?style=flat-square&logo=rust&logoColor=white" alt="Tauri 2 + Rust">
    <a href="https://serojalabs.sbs/project/sikuli-agent-app/"><img src="https://img.shields.io/badge/website-serojalabs.sbs-0f172a?style=flat-square" alt="Website Seroja Labs"></a>
  </p>
  <p>
    <a href="https://github.com/tuahafriadi/sikuli-agent-desktop/releases/latest/download/Sikuli-Agent-Public-v1.0.1-setup.exe"><img src="assets/download-windows.svg" alt="Download Installer for Windows x64" height="48"></a>
    &nbsp;
    <a href="https://github.com/tuahafriadi/sikuli-agent-desktop/releases/latest/download/Sikuli-Agent-Public-v1.0.1-portable.exe"><img src="assets/download-portable.svg" alt="Download Portable for Windows x64" height="48"></a>
  </p>
  <p><strong>Asisten akademik desktop Windows ringan (Tauri 2 + Rust) untuk mahasiswa Universitas Muhammadiyah Riau (UMRI): Smart Presensi, Ruang Tugas, Skor UAS, dan Forum Samar langsung dari laptop Anda.</strong></p>
</div>

**Sikuli Agent Desktop** menghubungkan komputer Windows Anda langsung ke portal resmi `sikuli.umri.ac.id` dan `saira.umri.ac.id` tanpa server perantara. Kredensial login disimpan aman di **Windows Credential Manager**, antarmuka berjalan ringan berbasis native Rust + WebView2, dan pembaruan aplikasi diverifikasi otomatis melalui tanda tangan kriptografi Tauri (`latest.json`).

> **Repositori Distribusi Publik (`Public Beta`):** Repositori ini hanya memuat paket **Public Edition**, manifest auto-updater `latest.json`, dan `SHA256SUMS.txt` (**0 source code**).

---

## Unduh Rilis Terbaru

Pilih paket **Public Edition** pada halaman [GitHub Releases (`v1.0.1-beta`)](https://github.com/tuahafriadi/sikuli-agent-desktop/releases/tag/v1.0.1-beta):

| Paket | Format | Ukuran | Cocok Untuk | Tautan |
| :--- | :--- | :--- | :--- | :--- |
| **Windows Installer** *(Disarankan)* | `.exe` (NSIS x64) | 22,17 MB | Pemakaian harian, install Per-User / Per-Machine, WebView2 otomatis, clean uninstall, & auto-update | [Unduh Installer](https://github.com/tuahafriadi/sikuli-agent-desktop/releases/latest/download/Sikuli-Agent-Public-v1.0.1-setup.exe) |
| **Windows Portable** | `.exe` (Portable x64) | 30,54 MB | Jalankan langsung tanpa instalasi (folder pribadi / USB) | [Unduh Portable](https://github.com/tuahafriadi/sikuli-agent-desktop/releases/latest/download/Sikuli-Agent-Public-v1.0.1-portable.exe) |
| **Checksum SHA-256** | `SHA256SUMS.txt` | < 1 KB | Verifikasi keaslian berkas sebelum dijalankan | [Lihat Checksum](https://github.com/tuahafriadi/sikuli-agent-desktop/releases/latest/download/SHA256SUMS.txt) |
| **Updater Manifest** | `latest.json` | 1,1 KB | Endpoint resmi auto-updater Tauri (bertanda tangan `.sig`) | [Lihat Manifest](https://github.com/tuahafriadi/sikuli-agent-desktop/releases/latest/download/latest.json) |

**SHA-256 Resmi (`v1.0.1-beta`):**
```text
43e01a3741158f4eed5adef60b932adc86e4705c317cf8f0e6833e1ceb1c661a  Sikuli-Agent-Public-v1.0.1-setup.exe
89fae488b54dbdd78b0a50accadffb790b4a8cec3cffb6b07d311472853eb536  Sikuli-Agent-Public-v1.0.1-portable.exe
```

---

## Spesifikasi & Persyaratan Sistem

| Komponen | Spesifikasi |
| :--- | :--- |
| **Sistem Operasi** | Windows 10 (64-bit, 1809+) atau Windows 11 (64-bit) |
| **Runtime** | Microsoft Edge WebView2 Runtime *(bawaan Windows 11; otomatis diunduh oleh installer di Windows 10)* |
| **Arsitektur & Stack** | Native **Tauri 2 + Rust** backend, React + TypeScript UI |
| **Keamanan Lokal** | **Windows Credential Manager** + Content Security Policy (CSP) ketat + pembersihan kredensial saat uninstall |
| **Auto-Updater** | Tauri Signed Updater via `releases/latest/download/latest.json` + `.sig` |
| **Jaringan** | Koneksi internet langsung ke `sikuli.umri.ac.id` & `saira.umri.ac.id` |

---

## Fitur Utama

- **Smart Presensi:** pemantauan sesi presensi aktif secara berkala, notifikasi desktop Windows + alarm audio, deteksi kode presensi 5 karakter otomatis dari clipboard, dan penanda pertemuan terlewat.
- **1 Login — Official SIKULI & SAIRA:** masuk melalui WebView portal resmi dengan opsi lewati SAIRA, isolasi sesi SAIRA per-NIM, serta panduan FAQ bawaan.
- **Jadwal Kuliah, Ruang Tugas & Kalender:** ringkasan jadwal mingguan, rincian pertemuan 1–16, unggah tugas langsung dari aplikasi, *To-Do List*, dan kalender akademik.
- **Skor Kehadiran & Info Prodi:** persentase kehadiran, indikator kelayakan syarat UAS (`>= 75%`), biodata & tagihan semester aktif SAIRA, tabel Kurikulum OBE pada *Prodi Saya*, dan berita kampus UMRI.
- **Forum Samar UMRI:** ruang diskusi kampus berbasis kanal dengan identitas alias pseudo-anonim (tanpa menampilkan NIM ke pengguna lain), balasan, pelaporan konten, dan polling adaptif.
- **3 Tema & Custom Glass UI:** *Legacy Dark*, *Surfacer Light*, dan *Yumri Green* dengan efek kaca Windows 11 yang bisa diatur, *system tray*, dan layar kunci opsional.

### Perbandingan Akses FREE & PRO

| Fitur | FREE | PRO (Kode Redeem) |
| :--- | :--- | :--- |
| Sinkronisasi jadwal, tugas, skor kehadiran, kalender, berita, prodi, & Forum Samar | Termasuk | Termasuk |
| Akses pertemuan SIKULI | Minggu 1–8 | Minggu 1–16 penuh |
| Notifikasi presensi & pemantauan sesi | Termasuk | Termasuk |
| Smart Presensi latar belakang penuh | Terbatas | Penuh |

---

## Panduan Instalasi & Verifikasi

### 1. Verifikasi Integritas Berkas (Disarankan)
Buka PowerShell di folder unduhan, lalu cocokkan output hash dengan `SHA256SUMS.txt`:
```powershell
Get-FileHash .\Sikuli-Agent-Public-v1.0.1-setup.exe -Algorithm SHA256
```

### 2. Menjalankan Installer
1. Klik dua kali **`Sikuli-Agent-Public-v1.0.1-setup.exe`**.
2. Jika muncul jendela biru Windows Defender SmartScreen (*"Windows protected your PC"*), klik **More info** → **Run anyway**.
3. Pilih mode install (**Per-User** atau **Per-Machine**), ikuti sampai selesai, lalu masuk menggunakan akun SIKULI UMRI Anda.

---

## Keamanan & Privasi (UU PDP)

- **Kredensial Tetap di Laptop Anda:** Login dan pengambilan data SIKULI/SAIRA berjalan langsung dari komputer Anda; sesi tersimpan aman di **Windows Credential Manager**.
- **Tanpa Bypass CAPTCHA:** Autentikasi mengikuti mekanisme resmi portal SIKULI UMRI.
- **Hardening Produksi:** CSP aktif, tanpa rahasia hardcoded, dan pembaruan aplikasi dilindungi tanda tangan kriptografi Tauri.
- **Kepatuhan UU PDP No. 27/2022:** Informasi lengkap hak subjek data tersedia di [Kebijakan Privasi](https://serojalabs.sbs/privacy).

---

## Troubleshooting & FAQ

| Masalah / Pertanyaan | Solusi |
| :--- | :--- |
| **Windows Defender SmartScreen menampilkan *"Windows protected your PC"*.** | Rilis `v1.0.1-beta` berstatus *Public Beta* dan belum menggunakan sertifikat *Windows Authenticode* berbayar. Verifikasi hash dengan `SHA256SUMS.txt`, lalu klik **More info → Run anyway**. |
| **Aplikasi tidak mau terbuka di Windows 10 lama.** | Pastikan **Microsoft Edge WebView2 Runtime** terpasang. Versi Installer (`.exe` Setup) otomatis mengunduh dan memasang WebView2 jika belum ada. |
| **Antivirus menandai file portabel (*false positive*).** | Binary Rust/Tauri tanpa sertifikat komersial kadang memicu heuristik antivirus. Pastikan hash SHA-256 cocok 100% dengan `SHA256SUMS.txt` resmi di halaman ini. |
| **Ingin menghapus seluruh sesi & kredensial saat uninstall.** | Jalankan uninstaller resmi Sikuli Agent dari *Apps & Features*; uninstaller menyediakan opsi pembersihan data lokal dan **Windows Credential Manager**. |
| **Menemukan bug tampilan atau sinkronisasi portal.** | Laporkan melalui tab [Issues](https://github.com/tuahafriadi/sikuli-agent-desktop/issues) atau menu **Laporkan Bug** di dalam aplikasi dengan menyertakan versi (`v1.0.1-beta`), versi Windows, dan screenshot *(tanpa password/NIM sensitif)*. |

---

## Dokumentasi & Tautan Resmi

| Tautan | Keterangan |
| :--- | :--- |
| [Releases & Changelog](https://github.com/tuahafriadi/sikuli-agent-desktop/releases) | Daftar rilis Windows Installer, Portable, `latest.json`, & `SHA256SUMS.txt` |
| [Sikuli Agent Mobile (Android)](https://github.com/tuahafriadi/sikuli-agent-mobile) | Aplikasi pendamping Android native (Signed Release APK) |
| [Kebijakan Privasi (UU PDP)](https://serojalabs.sbs/privacy) | Kebijakan pelindungan data pribadi sesuai UU PDP No. 27 Tahun 2022 |
| [Ketentuan Layanan & Etika Forum](https://serojalabs.sbs/terms) | Aturan layanan, moderasi, pelaporan, dan takedown Forum Samar |
| [Portal Resmi Seroja Labs](https://serojalabs.sbs/project/sikuli-agent-app/) | Halaman informasi & status layanan Sikuli Agent |

---

## Lisensi & Pengembang

Hak Cipta © 2026 **Seroja Labs** — Ekosistem Mahasiswa Universitas Muhammadiyah Riau (UMRI).
Aplikasi didistribusikan gratis untuk penggunaan akademik pribadi mahasiswa. Distribusi ulang biner yang dimodifikasi atau penggunaan komersial memerlukan izin tertulis dari Seroja Labs.

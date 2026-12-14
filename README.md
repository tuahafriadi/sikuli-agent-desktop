<div align="center">
  <img src="assets/sikuli-logo.png" alt="Sikuli Agent Desktop" width="144" height="144">
  <h1>Sikuli Agent | Desktop</h1>
  <p><sub><strong>🇮🇩 Bahasa Indonesia</strong> · <a href="#status-rilis--coming-soon">Status Rilis</a> · <a href="#persyaratan-sistem">Persyaratan</a> · <a href="#fitur-utama">Fitur</a> · <a href="#keamanan--privasi">Keamanan</a> · <a href="#pertanyaan-umum-faq">FAQ</a></sub></p>
  <p>
    <a href="#status-rilis--coming-soon"><img src="https://img.shields.io/badge/release-Coming%20Soon-f59e0b?style=flat-square" alt="Release: Coming Soon"></a>
    <img src="https://img.shields.io/badge/status-Preparing%20Stable%20Release-10b981?style=flat-square" alt="Status: Preparing Stable Release">
    <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0078d4?style=flat-square&logo=windows11&logoColor=white" alt="Windows 10/11 x64">
    <img src="https://img.shields.io/badge/Integrity-SHA--256%20Verified-6366f1?style=flat-square" alt="SHA-256 Verified">
    <a href="https://serojalabs.sbs/project/sikuli-agent-app/"><img src="https://img.shields.io/badge/website-serojalabs.sbs-0f172a?style=flat-square" alt="Website Seroja Labs"></a>
  </p>
  <p>
    <a href="#status-rilis--coming-soon"><img src="assets/download-windows.svg" alt="Windows Installer Coming Soon" height="48"></a>
    &nbsp;
    <a href="#status-rilis--coming-soon"><img src="assets/download-portable.svg" alt="Portable Edition Coming Soon" height="48"></a>
  </p>
  <p><strong>Asisten akademik Desktop Windows resmi dari Seroja Labs untuk mahasiswa Universitas Muhammadiyah Riau (UMRI): kelola jadwal kuliah, tugas, rekap kehadiran, Smart Presensi, dan Forum Samar langsung dari komputer Anda.</strong></p>
</div>

**Sikuli Agent Desktop** dirancang untuk membantu mahasiswa UMRI mengakses layanan portal akademik `sikuli.umri.ac.id` dan `saira.umri.ac.id` secara lebih ringkas, nyaman, dan terpusat di perangkat Windows. Kredensial sesi Anda disimpan secara lokal dan terlindungi melalui **Windows Credential Manager**.

> **Repositori Distribusi Publik:** Repositori ini hanya menyediakan informasi rilis resmi, paket instalasi Windows, dan verifikasi integritas (`SHA256SUMS.txt`).

---

## Status Rilis — Coming Soon

> **Coming Soon:** Sikuli Agent Desktop (Windows 64-bit) saat ini sedang dalam tahap penyempurnaan akhir menuju rilis publik stabil. Paket instalasi resmi dan berkas verifikasi `SHA256SUMS.txt` akan segera tersedia pada halaman [GitHub Releases](https://github.com/tuahafriadi/sikuli-agent-desktop/releases).

| Paket | Format | Status | Kegunaan |
| :--- | :--- | :--- | :--- |
| **Windows Installer** *(Disarankan)* | `.exe` (64-bit) | **Coming Soon** | Pemakaian harian dengan instalasi standar Windows dan dukungan pembaruan otomatis |
| **Windows Portable** | `.exe` (64-bit) | **Coming Soon** | Dapat dijalankan langsung tanpa proses instalasi |
| **Checksum SHA-256** | `SHA256SUMS.txt` | **Coming Soon** | Nilai verifikasi keaslian berkas sebelum dijalankan |

---

## Persyaratan Sistem

| Aspek | Persyaratan Minimum |
| :--- | :--- |
| **Sistem Operasi** | Windows 10 (64-bit) atau Windows 11 (64-bit) |
| **Koneksi Internet** | Koneksi aktif untuk sinkronisasi portal akademik UMRI |
| **Keamanan Penyimpanan** | Menggunakan **Windows Credential Manager** bawaan sistem operasi |

---

## Fitur Utama

- **Smart Presensi & Pengingat Jadwal:** membantu memantau sesi presensi aktif dengan pemberitahuan desktop, pengingat suara, serta informasi pertemuan yang terlewat.
- **Akses Terpadu SIKULI & SAIRA:** pengelolaan sesi masuk yang rapi untuk kebutuhan akademik mahasiswa UMRI.
- **Jadwal Kuliah, Ruang Tugas & Kalender:** ringkasan jadwal mingguan, rincian pertemuan 1–16, pengumpulan tugas, daftar catatan pribadi (*To-Do List*), dan kalender akademik.
- **Rekap Kehadiran & Informasi Program Studi:** persentase kehadiran, indikator pemenuhan syarat UAS (`>= 75%`), ringkasan biodata akademik, informasi kurikulum prodi, serta berita kampus UMRI.
- **Forum Samar UMRI:** ruang diskusi kampus berbasis kanal dengan identitas alias yang menjaga privasi mahasiswa.
- **Personalisasi Tampilan:** tersedia beberapa pilihan tema antarmuka, mode *system tray*, dan layar kunci opsional.

### Perbandingan Akses FREE & PRO

| Layanan | FREE | PRO |
| :--- | :--- | :--- |
| Jadwal kuliah, ruang tugas, rekap kehadiran, kalender, berita, info prodi, & Forum Samar | Termasuk | Termasuk |
| Akses riwayat pertemuan perkuliahan | Minggu 1–8 | Minggu 1–16 penuh |
| Pengingat jadwal & pemberitahuan sesi perkuliahan | Termasuk | Termasuk |
| Fitur Smart Presensi lanjutan | Terbatas | Penuh |

---

## Panduan Instalasi & Verifikasi

### 1. Verifikasi Integritas Berkas (Disarankan)
Setelah rilis tersedia, buka PowerShell di folder unduhan dan cocokkan hasil hash berkas dengan `SHA256SUMS.txt`:
```powershell
Get-FileHash .\Sikuli-Agent-Public-setup.exe -Algorithm SHA256
```

### 2. Pemasangan di Windows
1. Jalankan berkas installer resmi yang telah diunduh.
2. Apabila muncul peringatan *Windows Defender SmartScreen* (*"Windows protected your PC"*), klik **More info** → **Run anyway**.
3. Ikuti panduan instalasi hingga selesai, lalu masuk menggunakan akun portal akademik UMRI Anda.

---

## Keamanan & Privasi

- **Perlindungan Kredensial Lokal:** Kredensial sesi Anda disimpan secara lokal di perangkat menggunakan **Windows Credential Manager** dan dapat dibersihkan kembali saat pencopotan aplikasi.
- **Kepatuhan Prosedur Portal Resmi:** Proses masuk mengikuti mekanisme resmi portal UMRI tanpa melewati verifikasi keamanan portal.
- **Verifikasi Integritas Berkas:** Setiap rilis resmi dilengkapi `SHA256SUMS.txt` untuk menjamin keaslian berkas unduhan.
- **Landasan Regulasi Data Pribadi:** Pengelolaan privasi dan etika penggunaan layanan mengacu pada ketentuan perundang-undangan yang berlaku di Indonesia, termasuk [UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi (UU PDP)](https://peraturan.bpk.go.id/Details/229798/uu-no-27-tahun-2022) dan [UU No. 1 Tahun 2024 tentang Perubahan Kedua UU ITE](https://peraturan.bpk.go.id/Details/274494/uu-no-1-tahun-2024).

---

## Pertanyaan Umum (FAQ)

| Pertanyaan / Kendala | Solusi |
| :--- | :--- |
| **Windows Defender SmartScreen menampilkan *"Windows protected your PC"*.** | Peringatan ini umum muncul pada aplikasi rilis baru yang belum menggunakan sertifikat komersial berbayar. Pastikan berkas diunduh dari repositori resmi ini, cocokkan dengan `SHA256SUMS.txt`, lalu pilih **More info → Run anyway**. |
| **Ingin menghapus seluruh data sesi saat mencopot aplikasi.** | Gunakan menu pencopotan resmi (*Apps & Features* di Windows) yang menyediakan opsi pembersihan data lokal dan **Windows Credential Manager**. |
| **Menemukan kendala tampilan atau sinkronisasi portal.** | Laporkan melalui tab [Issues](https://github.com/tuahafriadi/sikuli-agent-desktop/issues) atau menu **Lapor Bug** di dalam aplikasi dengan menyertakan versi aplikasi dan versi Windows *(hindari mencantumkan kata sandi atau data pribadi sensitif)*. |

---

## Dokumentasi & Tautan Resmi

| Tautan | Keterangan |
| :--- | :--- |
| [Releases & Changelog](https://github.com/tuahafriadi/sikuli-agent-desktop/releases) | Daftar rilis resmi Windows Installer, Portable, dan `SHA256SUMS.txt` |
| [Sikuli Agent Mobile (Android)](https://github.com/tuahafriadi/sikuli-agent-mobile) | Aplikasi pendamping resmi untuk perangkat Android |
| [UU Pelindungan Data Pribadi (UU No. 27/2022)](https://peraturan.bpk.go.id/Details/229798/uu-no-27-tahun-2022) | Rujukan resmi regulasi Pelindungan Data Pribadi Republik Indonesia (JDIH BPK RI) |
| [UU Informasi & Transaksi Elektronik (UU No. 1/2024)](https://peraturan.bpk.go.id/Details/274494/uu-no-1-tahun-2024) | Rujukan resmi regulasi etika dan transaksi elektronik Republik Indonesia (JDIH BPK RI) |
| [Portal Resmi Seroja Labs](https://serojalabs.sbs/project/sikuli-agent-app/) | Halaman informasi dan layanan resmi Sikuli Agent |

---

## Lisensi & Pengembang

Hak Cipta © 2026 **Seroja Labs** | Ekosistem Mahasiswa Universitas Muhammadiyah Riau (UMRI).
Aplikasi ini disediakan gratis untuk kebutuhan akademik pribadi mahasiswa. Modifikasi, dekompilasi, atau distribusi ulang secara komersial tanpa izin tertulis dari Seroja Labs tidak diperkenankan.

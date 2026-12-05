<div align="center">

# 🤱 SiapBunda
### *Aplikasi Edukasi Persiapan Menjadi Orang Tua*

<img src="https://tenor.com/view/bersiaplah-jomok-gif-6076133005253947533" width="150" alt="Stiker SiapBunda" />
<img width="374" height="374" alt="Pi7_GIF_CMP (2)" src="https://github.com/user-attachments/assets/aae3567a-8528-48ac-9e2c-1d7a4a125bdc" />

<br />

[![Mata Kuliah](https://img.shields.io/badge/CIE516-Perancangan%20Aplikasi%20Mobile-0F4C5C?style=for-the-badge)](https://github.com/Sheehan555/SiapBunda)
[![Kelompok](https://img.shields.io/badge/Kelompok-12%20%E2%80%94%20SiapBunda-1B7A8C?style=for-the-badge)](https://github.com/Sheehan555/SiapBunda)
[![Flutter](https://img.shields.io/badge/Flutter-Cross--Platform-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev)
[![Offline First](https://img.shields.io/badge/Mode-Offline--First-1E7E5B?style=for-the-badge)](#-fitur-utama)

**Panduan saku bagi calon orang tua untuk membaca materi persiapan kehamilan dan pengasuhan awal, melacak checklist kesiapan, serta mengatur pengingat belajar — ringan di HP RAM terbatas dan tetap lancar tanpa internet.**

[🎨 Prototype Figma](https://www.figma.com/design/T2qqL9igTNevVJm0RllbfD/Kelompok_Final-Projek-3?node-id=0-1&t=WiITrE9VbHZ3UZa1-1) • [📋 Project Board](https://github.com/users/Sheehan555/projects/1) • [✨ Fitur Utama](#-fitur-utama) • [👥 Tim Kami](#-tim-kami--kelompok-12)

</div>

---

## 💡 Tentang Proyek

Calon orang tua sering kesulitan menemukan informasi persiapan keluarga yang terstruktur, mudah dipahami, dan bisa dibaca kapan saja—termasuk saat sinyal internet kurang stabil. **SiapBunda** dirancang sebagai solusi edukasi kesehatan keluarga yang praktis, ringan, dan ramah pengguna.

> [!NOTE]
> **Batasan Aplikasi:** SiapBunda bersifat edukatif **nonklinis**. Aplikasi ini tidak mengumpulkan data identitas kependudukan maupun rekam medis pasien, serta tidak menggantikan konsultasi langsung dengan dokter atau bidan.

---

## ✨ Fitur Utama

- 📚 **Materi Edukasi Terkurasi** — Panduan persiapan orang tua (nutrisi, mental, perlengkapan bayi) yang dikelompokkan dengan bahasa awam dan dilengkapi tautan sumber resmi (`sumber_url`).
- 📶 **Akses Offline (`CacheSync`)** — Materi yang sudah dimuat tersimpan di perangkat sehingga tetap bisa dibaca saat jaringan terputus, lengkap dengan banner penanda mode offline.
- ✅ **Checklist Persiapan Otomatis** — Catat item kesiapan yang sudah terpenuhi dengan penyimpanan lokal otomatis, area sentuh tombol yang nyaman (`48x48 dp`), dan ringkasan persentase di Beranda.
- ⏰ **Pengingat Belajar Anti-Bentrok** — Jadwalkan notifikasi pengingat lokal dengan pengecekan otomatis untuk mencegah jadwal ganda pada jam yang sama.
- ⚡ **Ringan di HP RAM 3 GB** — Antarmuka bersih tanpa animasi berat, pencarian cepat, dan pemuatan daftar bertahap (*pagination* 20 item).

---

## 📱 Alur Layar Aplikasi

1. **Beranda (`S01`)** — Menampilkan ringkasan progres checklist, kategori materi, dan status koneksi.
2. **Daftar & Cari Materi (`S02`)** — Filter kategori, pencarian kata kunci, dan informasi mode offline.
3. **Detail Materi (`S03`)** — Baca panduan lengkap beserta referensi resmi dan lanjut ke checklist terkait.
4. **Checklist Persiapan (`S04`)** — Centang kebutuhan yang sudah disiapkan dengan pembaruan progres secara *real-time*.
5. **Pengaturan Pengingat (`S05`)** — Tambah jadwal pengingat belajar dengan validasi waktu dan deteksi bentrok jadwal.

---

## 🛠 Teknologi & Arsitektur Singkat

- **Framework:** Flutter (Cross-Platform Android & iOS) dengan manajemen state **Provider**.
- **Struktur Lapisan:** *Presentation (UI)* → *Provider* → *Repository (`SiapBundaRepository`)* → *Local Storage / Notification Service / Proxy API*.
- **Penyimpanan Lokal:** Hive / SQLite (`CacheSync`, `ProgresChecklist`, dan jadwal pengingat) dengan cadangan JSON bawaan agar aplikasi tidak *crash* saat offline.
- **Notifikasi & Keamanan:** Penjadwalan notifikasi lokal terpisah di perangkat serta akses konten melalui Proxy API berenkripsi **HTTPS/TLS**.

---

## 👥 Tim Kami — Kelompok 12

**CIE516 — Perancangan Aplikasi Mobile (Semester Ganjil 2026/2027)**

| Peran | Nama | NIM |
| :--- | :--- | :---: |
| 🧭 **Project Manager & Documentation** | **Sheehan Islamy Nabilaziz** | `20240801140` |
| 🎨 **UI/UX Designer** | **Achmad Fachry Arrafy** | `20240801223` |
| 💻 **Frontend Developer** | **Virgi Al Farizky** | `20240801063` |
| 🔌 **Integration Developer (Backend/API)** | **Genius Wicaksono** | `20240801198` |

---

<div align="center">
  <sub>Dibuat oleh <b>Kelompok 12 — SiapBunda</b> | CIE516 Perancangan Aplikasi Mobile</sub>
</div>

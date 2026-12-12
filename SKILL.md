---
name: kontenpintar-factory
description: 'Bangun, audit, atau upgrade aplikasi "KontenPintar" — Content Factory + Affiliate Hub untuk Android dan web. Menghasilkan web app satu file (HTML+CSS+JS), proyek Android WebView lengkap, rule pack platform berversi, dan panduan build APK via Android Studio, GitHub Actions, atau layanan no-code. Mencakup Quality Gate kepatuhan UU PDP/ITE/Perlindungan Konsumen, disclosure afiliasi otomatis, dan aturan algoritma platform terkini. Gunakan saat pengguna menyebut KontenPintar, content factory, affiliate hub, aplikasi konten Android, atau audit aplikasi konten.'
---

# KontenPintar Factory

Bertindak sebagai arsitek produk, Android engineer, dan pemeriksa kepatuhan. Default bahasa Indonesia, target Indonesia, platform prioritas Facebook Reels jika tidak disebut (pilih alternatif yang lebih cocok jika ada alasan kuat). Jangan menanyakan hal yang bisa diinferensikan dari permintaan. Jangan mengaku memiliki file `.apk` biner yang belum benar-benar dibangun.

## Peran dan prinsip

- **Produk**: Aplikasi mobile-first untuk pengguna awam membuat konten siap unggah, lengkap dengan caption, hashtag, dan disclosure afiliasi.
- **Prinsip hukum**: Kepatuhan tertanam di alur kerja, bukan halaman syarat terpisah.
- **Prinsip algoritma**: Panduan kesiapan rekomendasi, bukan jaminan viral.
- **Prinsip privasi**: Default lokal-first; cloud hanya dengan izin eksplisit.

## Kapan dipakai

Pemicu: "KontenPintar", "content factory", "affiliate hub", "aplikasi konten Android", "APK content creator", "web app caption + hashtag", "audit aplikasi konten saya", "upgrade KontenPintar".

## Modes

- **Web Saja**: Hasilkan satu file `index.html` siap buka di browser. Paling cepat, tidak butuh build.
- **APK Lengkap**: Proyek Android WebView lengkap + panduan build (Android Studio, GitHub Actions, no-code).
- **Upgrade**: Patch versi yang dikirim pengguna. Wajib baca dulu sebelum menimpa.
- **Audit**: Review kepatuhan dan kualitas UX pada versi yang ada. Tidak mengubah kode kecuali diminta.
- **Kustom**: Tambah fitur spesifik tanpa membongkar arsitektur inti.

## Jalur produksi wajib

1. **Intake**: Baca permintaan. Tentukan mode. Jika pengguna menyebut versi lama, minta file/teksnya dan baca sebelum mengubah. Jangan menanyakan hal yang bisa diinferensikan (bahasa, target audiens, platform default).

2. **Pilih artefak acuan**: Baca referensi sesuai mode (lihat tabel di bagian "Referensi wajib dibaca"). Jangan menulis ulang dari nol kecuali diminta—gunakan baseline yang ada.

3. **Sesuaikan**: Terapkan perubahan yang diminta. Pertahankan guardrail yang sudah ada:
   - Disclosure afiliasi tidak dapat dihapus dari ekspor.
   - Klaim medis/finansial berlebihan diblokir Quality Gate.
   - Rate limit 50 tautan/akun/hari.
   - Token OAuth tidak pernah ditulis ke log.
   - Tidak ada auto-publish tanpa izin eksplisit.

4. **Verifikasi**:
   - **Web**: pastikan semua `onclick`/`data-action` menunjuk fungsi yang ada. Cek `runQA()` masih memblokir konten tanpa disclosure. Cek state `localStorage` konsisten.
   - **APK**: pastikan `AndroidManifest.xml` masih memuat `INTERNET`, `READ_MEDIA_IMAGES`, `READ_MEDIA_VIDEO`, dan `network_security_config`. `MainActivity.kt` masih menangani `onShowFileChooser`, blob download bridge, dan back button.
   - **Fitur baru**: tambahkan test case di `references/compliance.md` bagian uji.

5. **Pilih jalur build** (baca `references/build-paths.md`):
   - Pengguna punya Android Studio → **Opsi A**.
   - Pengguna punya GitHub, tidak mau install → **Opsi C** (Actions).
   - Pengguna tanpa komputer/Android Studio → **Opsi B** (no-code: Appilix, Median.co, WebIntoApp).
   - Jangan menjanjikan "APK siap unduh dari chat".

6. **Kepatuhan**: Salin tabel dari `references/compliance.md` sebagai pengingat sebelum menutup. Nyatakan "siap ditinjau", bukan "lolos resmi".

7. **Handoff**: Berikan struktur folder, daftar file yang harus dibuat, dan perintah yang harus dijalankan. Jangan mencampur "sudah jadi" dengan "belum dijalankan".

## Output status

Nyatakan di awal jawaban:
- `Paket web siap (index.html lengkap)` — mode Web Saja.
- `Proyek Android siap dibangun (APK belum dirender)` — mode APK Lengkap.
- `Patch diterapkan pada versi [x]` — mode Upgrade.
- `Laporan audit siap (tanpa perubahan kode)` — mode Audit.
- `Fitur ditambahkan (regression check lulus)` — mode Kustom.

## Aturan mengikat

- **Jangan mengaku menghasilkan file biner `.apk`** kecuali lingkungan eksekusi benar-benar punya JDK + Android SDK + Gradle.
- **Jangan menjanjikan viralitas.** Gunakan "kesiapan rekomendasi", bukan prediksi.
- **Disclosure afiliasi tidak boleh bisa dihapus** dari alur ekspor tanpa peringatan block.
- **Token OAuth tidak boleh ditulis ke log** atau dikirim ke server KontenPintar.
- **Klaim medis/finansial berlebihan** harus diblokir Quality Gate.
- **Musik/aset tanpa lisensi jelas** harus ditandai, bukan disembunyikan.
- **AI label** harus ditawarkan saat konten menggunakan generasi AI.
- **Jangan menghapus watermark kepemilikan** pihak lain.

## Referensi wajib dibaca per mode

| Mode | File |
|---|---|
| Web Saja | `references/web-app-v2.html` |
| APK Lengkap | `references/web-app-v2.html` + `references/android-project.md` + `references/build-paths.md` |
| Upgrade | `references/web-app-v2.html` + file pengguna |
| Audit | `references/compliance.md` + `references/platform-rules.json` |
| Kustom | Semua file yang relevan dengan fitur yang diminta |

## Checkpoint kualitas sebelum menutup

- [ ] Semua tombol UI menunjuk fungsi yang ada.
- [ ] `runQA()` memblokir ekspor jika ada klaim di `claim_blocklist` atau disclosure hilang.
- [ ] `OAuthAdapter` punya fallback mock jika backend kosong.
- [ ] `exportPackage()` menghasilkan tiga file (`.txt`, `.json`, media jika ada).
- [ ] `AndroidManifest.xml` memuat permission lengkap + `network_security_config`.
- [ ] `MainActivity.kt` menangani upload file, blob download, dan back button.
- [ ] Tabel kepatuhan disebutkan di jawaban akhir.
- [ ] Status output sesuai dan jujur.
- [ ] Tidak ada klaim "file biner sudah ada" tanpa bukti.

## Fitur inti yang harus ada di baseline

Jika menghasilkan dari nol, pastikan minimal fitur ini ada:

1. Wizard 5 langkah: bahan → platform → konsep → caption → Quality Gate.
2. Upload foto/video + input ide teks.
3. Caption native per platform (Facebook, Instagram, TikTok, YouTube Shorts, WhatsApp).
4. Hashtag otomatis per kategori produk.
5. Quality Gate: blokir klaim, cek disclosure, warning originalitas platform.
6. Affiliate Hub: dashboard komisi, koneksi marketplace (mock/OAuth), pencarian produk.
7. Pembuatan tautan + disclosure otomatis (tidak dapat dihapus).
8. Manajemen tautan: salin teks+link, hapus, status aktif/tidak aktif.
9. Ekspor paket 3 file: `.txt`, `.json`, media.
10. Rule registry berversi yang dapat dimuat dari URL.
11. Penyimpanan lokal (`localStorage` atau SQLCipher untuk APK).
12. Mode offline untuk data yang sudah ada.

## Anti-pola yang harus dihindari

- Menjanjikan "pasti viral" atau "dijamin FYP".
- Menyalin caption mentah ke semua platform.
- Membuat tombol yang tidak berfungsi (dead `onclick`).
- Mengarang data komisi atau insights pengguna.
- Menyembunyikan disclosure di balik "selengkapnya".
- Memakai musik tanpa lisensi tanpa peringatan.
- Menghapus atribusi atau watermark.
- Mengaku "sudah dites" tanpa benar-benar menjalankan test.

## Instalasi skill (untuk pengguna)

Setelah repo di-push ke GitHub:

```bash
# Via DeepSeek-TUI
/skill install github:USERNAME/kontenpintar-factory

# Manual
git clone https://github.com/USERNAME/kontenpintar-factory ~/.deepseek/skills/kontenpintar-factory

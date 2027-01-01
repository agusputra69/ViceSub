<div align="center">
  <img src="assets/vicesub-logo.png" width="96" height="96" alt="ViceSub Logo" />
  <h1>ViceSub — Subtitle Indonesia GTA VI</h1>
  <p>Installer native Windows ringan dengan 3 mode pemasangan, 3 gaya bahasa, backup SHA-256 otomatis, dan pemulihan English 1-klik.</p>
  <p>
    <img src="https://img.shields.io/badge/Version-v1.4.3-FF5286?style=flat-square" alt="Version v1.4.3" />
    <img src="https://img.shields.io/badge/Build_Target-Xbox_Series_1.0.2.1-FF9359?style=flat-square" alt="Xbox Series 1.0.2.1" />
    <img src="https://img.shields.io/badge/Platform-Windows_10%2F11_x64-FFD166?style=flat-square&logoColor=110D1A" alt="Windows x64" />
    <img src="https://img.shields.io/badge/Container-VSUB1_AES--256_+_HMAC-221C33?style=flat-square" alt="VSUB1 Encrypted" />
  </p>
  <p>
    Dibuat oleh <strong>Gustra</strong> &bull;
    <a href="https://github.com/agusputra69">github.com/agusputra69</a> &bull;
    <a href="https://saweria.co/agusputra01">Dukung via Saweria</a>
  </p>
</div>

---

## Tampilan Aplikasi

<p align="center">
  <img src="assets/vicesub-ui.png" width="820" alt="Antarmuka Utama ViceSub v1.4.3" />
</p>

<p align="center">
  <img src="assets/vicesub-support.png" width="380" alt="Popup Sukses & QR Saweria ViceSub" />
</p>

---

## Fitur Utama

- **In-Place Exact-Length Patching (`libdeflate v1.27` level 12):** Menulis langsung blok hasil terjemahan dengan panjang byte persis sama ke `data.rpf`, `shared_minigame000.rpf`, dan `story000.rpf`. Tidak merusak struktur TOC, tidak butuh folder `mods`, tidak butuh `vicerpf`, dan tidak menambah ukuran disk.
- **Suffix-Merge & Alpha-Sort PRDz Packer:** Menggabungkan akhiran C-string, menyortir string secara alfabet, serta mencoba alignment adaptif (`1`, `4`, `16`, `32` byte) untuk memaksimalkan cakupan terjemahan tanpa melampaui batas blok asli.
- **3 Mode Pemasangan:** `Clean Dialog`, `Full Translate`, dan `Custom` (pilih sendiri dari 8 kategori).
- **3 Gaya Bahasa (Tone):** `Natural / Santai`, `Kasar / Raw GTA 18+`, dan `Ramah Streamer`.
- **Backup & Restore SHA-256 1-Klik:** Backup blok English asli (`SubIndo-Original-Backup.zip`) dibuat otomatis sebelum pemasangan pertama dan dapat dipulihkan 100% identik kapan saja.
- **Watermark Gustra:** Menampilkan kredit `Sub Indo by Gustra` pada layar `Account Picker` / loading tanpa mengganggu jalannya cerita.
- **Paket Terproteksi (`VSUB1`):** File `.subpack` dienkripsi **AES-256-CBC** dan diautentikasi **HMAC-SHA256** lewat modul native C x64 (`vicesub_core.dll` berbasis Windows CNG) sehingga tidak dapat dibuka sebagai ZIP biasa dan otomatis menolak file yang rusak atau dimodifikasi.
- **Auto-Update GitHub Releases (SHA-256 Verified):** Cek pembaruan otomatis di latar belakang maupun tombol **Cek Update** di header. Mendeteksi baik update aplikasi `ViceSub-Installer.exe` (berdasarkan tag versi) maupun update paket `.subpack` (berdasarkan perubahan hash SHA-256, sehingga perbaikan QA kecil pun langsung terdeteksi). Memiliki fallback redirect otomatis jika GitHub API terkena rate limit HTTP 403.

---

## Mode Pemasangan

| Mode | Cakupan Kategori | Hasil Uji v1.4.3 | Cocok Untuk |
| :--- | :--- | :--- | :--- |
| **Clean Dialog** *(Default)* | Cerita Utama, Cerita Sampingan, NPC & Freeroam, Minigame | `1.900` tabel, `480.237` baris (`99,21%` dialog, `29` fallback English, `0` error) | Pemain yang ingin percakapan Indo tetapi Menu, HUD, Objektif Misi, dan nama item tetap English |
| **Full Translate** | Semua 8 kategori termasuk Objektif Misi, Menu & UI, Ponsel & Medsos, Item & Toko | `2.328` tabel, `532.338 / 542.321` baris (`98,16%`, `0` error) | Pemain yang ingin hampir seluruh teks game ikut Bahasa Indonesia |
| **Custom** | Bebas centang sendiri dari 8 kategori | Sesuai pilihan | Kombinasi spesifik (mis. dialog + Objektif Misi + Ponsel, tapi Menu Pause tetap English) |

### Rincian 8 Kategori pada Paket `.subpack`

| Kategori | Tabel | Baris Terjemahan | Default Clean Dialog |
| :--- | ---: | ---: | :---: |
| Cerita Utama (`story_main`) | 466 | 139.882 | Ya |
| Cerita Sampingan (`story_secondary`) | 741 | 101.172 | Ya |
| NPC & Freeroam (`npc_freeroam`) | 716 | 241.302 | Ya |
| Minigame (`minigame`) | 5 | 1.688 | Ya |
| Objektif Misi (`mission_objectives`) | 285 | 9.300 | Tidak |
| Menu & UI (`ui_menus`) | 4 | 24.600 | Tidak |
| Ponsel & Medsos (`phone_social`) | 5 | 16.140 | Tidak |
| Item & Toko (`items_shops`) | 106 | 8.237 | Tidak |
| **Total** | **2.328** | **542.321** | — |

---

## Gaya Bahasa (Style Tone)

Ketiga gaya bahasa menggunakan **basis lengkap yang sama** (seluruh dialog bersih, misi, UI, dan item sesuai mode yang dipilih). Pilihan `Kasar / Raw GTA 18+` dan `Ramah Streamer` bekerja sebagai **overlay** yang hanya mengganti baris percakapan yang memiliki unsur umpatan atau nada kasar.

| Gaya Bahasa | Overlay Baris | Penjelasan |
| :--- | ---: | :--- |
| **Natural / Santai** *(Default)* | Basis penuh | Percakapan sehari-hari santai (`gue/lo` & `aku/kamu`), anti-baku, umpatan wajar. |
| **Kasar / Raw GTA 18+** | `113.132` baris | Mengandung semua baris bersih ditambah penggantian baris kasar menjadi lebih vulgar tanpa sensor mengikuti suasana GTA. |
| **Ramah Streamer** | `119.191` baris | Dibersihkan penuh dari umpatan keras (`0` sisa kata umpatan keras Indonesia maupun Inggris di database; kata literal anjing hewan tetap dipertahankan). |

> **Pembaruan v1.4.3:** Perbaikan besar kualitas terjemahan (`3.373` basis + `6.671` overlay + `8` perbaikan grammar/label aksi seperti `Loot` -> `Jarah`, `Drop` -> `Jatuhkan`, `Heal` -> `Pulihkan`, dan frasa harfiah), pemadatan teks overflow `-122 KB` UTF-8 sehingga cakupan dialog naik ke `99,21%` (termasuk `bil_pick` & `int_priso` 100% Indo), perbaikan DPI UI pada panel **Gaya Bahasa** agar judul tidak terpotong, serta penambahan footer copyright resmi.

---

## Persyaratan & Unduhan

- **OS:** Windows 10 / Windows 11 (64-bit)
- **Runtime:** .NET Framework 4.8 (sudah terpasang bawaan di Windows 10/11 modern)
- **Target Game:** GTA VI Xbox Series build `1.0.2.1` (ramah semua launcher: VODKA, AMER, Whiskey, VictorySuspect, dll.)

Unduh file resmi dari halaman **Releases** (`v1.4.3`):

- `ViceSub-Installer.exe` — Installer native Windows x64 (`431 KB`) **(Wajib)**
- `ViceSub-GTA6-ID-v1.4.3.subpack` — Paket terjemahan terenkripsi `VSUB1` (`15,4 MB`) **(Wajib)**
- `LICENSE-libdeflate.txt` — Lisensi MIT untuk `libdeflate v1.27` *(Opsional)*
- `SHA256SUMS.txt` — Daftar checksum SHA-256 resmi *(Opsional, untuk verifikasi integritas)*

---

## Cara Memasang

1. Unduh **`ViceSub-Installer.exe`** dan **`ViceSub-GTA6-ID-v1.4.3.subpack`** lalu letakkan keduanya di **folder yang sama**.
2. **Tutup GTA VI dan launcher Anda** (VODKA, AMER, Whiskey, VictorySuspect, dll.) terlebih dahulu supaya file `.rpf` tidak terkunci.
3. Buka `ViceSub-Installer.exe` — folder game (`_game`) dan file `.subpack` akan terdeteksi otomatis (atau klik **Pilih...** jika lokasi berbeda).
4. Pilih **Mode Pemasangan** (`Clean Dialog`, `Full Translate`, atau `Custom`) dan **Gaya Bahasa** (`Natural / Santai`, `Kasar / Raw GTA 18+`, atau `Ramah Streamer`).
5. Klik **Pasang Subtitle** dan tunggu sekitar 10–20 detik hingga popup sukses muncul.
6. Buka **launcher Anda** lalu klik **Play**. Pastikan opsi **Subtitles** di menu `Settings -> Display` dalam game dalam keadaan **ON**.

> Ingin **ganti mode atau gaya bahasa**? Cukup tutup game, buka lagi `ViceSub-Installer.exe`, pilih mode/tone baru, lalu klik **Pasang Subtitle**. Installer selalu membaca ulang dari backup English asli sehingga tidak menimpa secara bertumpuk.

## Cara Mengembalikan ke English Asli

1. Tutup GTA VI dan launcher Anda.
2. Buka `ViceSub-Installer.exe`.
3. Klik **Pulihkan English**.
4. Seluruh `2.359` blok dipulihkan dan diverifikasi SHA-256 (`0` mismatch).

---

## Penggunaan CLI (Opsional)

```powershell
# Cek validitas folder game
.\ViceSub-Installer.exe --cli-check --game "F:\Grand Theft Auto VI\_game"

# Cek pembaruan di GitHub Releases
.\ViceSub-Installer.exe --cli-check-update --pack ".\ViceSub-GTA6-ID-v1.4.3.subpack"

# Pasang otomatis (clean-dialogue | full | custom)
.\ViceSub-Installer.exe --cli-install --game "F:\Grand Theft Auto VI\_game" --pack ".\ViceSub-GTA6-ID-v1.4.3.subpack" --mode clean-dialogue --tone natural

# Pulihkan ke English asli
.\ViceSub-Installer.exe --cli-restore --game "F:\Grand Theft Auto VI\_game"
```

---

## Verifikasi Integritas File (SHA-256)

Jalankan perintah ini di PowerShell pada folder tempat kamu mengunduh file rilis, lalu cocokkan hasilnya dengan `SHA256SUMS.txt`:

```powershell
Get-FileHash .\ViceSub-Installer.exe, .\ViceSub-GTA6-ID-v1.4.3.subpack -Algorithm SHA256
```

Checksum rilis **v1.4.3**:

```text
41b60f2caab6bffdd5ba360687bd23ca653c0a1235c00380ecffc939b4cd8d75  LICENSE-libdeflate.txt
9b3fbb3b92c2d32673d1d6d4d0ad276955246f72232b00ca96a82436c73b5249  ViceSub-GTA6-ID-v1.4.3.subpack
82adac3ff0cd928a9335538cf4001518e54560d7c1c4a393897d0c6ecd9139e6  ViceSub-Installer.exe
```

---

## Proteksi File & Keamanan

- File `.subpack` menggunakan kontainer **`VSUB1`** berenkripsi **AES-256-CBC** dengan autentikasi **HMAC-SHA256** (Encrypt-then-MAC) yang diverifikasi langsung di RAM oleh `vicesub_core.dll` (Windows CNG) tanpa menuliskan file plaintext ke disk.
- Binary `ViceSub-Installer.exe` dikompilasi tanpa debug symbols (`/debug-`), dengan atribut `SuppressIldasm`, serta menyertakan checksum resmi `SHA256SUMS.txt`.
- Catatan keamanan jujur: tidak ada aplikasi offline di sisi pengguna yang kebal 100% dari analisis memori oleh reverse engineer berpengalaman, tetapi skema ini mencegah pembongkaran kasual lewat WinRAR/7-Zip, Notepad, maupun dekompilasi IL biasa tanpa memicu teknik packer agresif yang rawan false positive antivirus.
- Installer hanya menghubungi `api.github.com` / `github.com/agusputra69/ViceSub/releases` saat fitur **Cek Update** berjalan (tanpa telemetri, tanpa server pihak ketiga), dan **tidak** memerlukan hak Administrator selama folder game dapat ditulis oleh user.

---

## FAQ

**Q: Kenapa perintah misi seperti "Get in the vehicle" atau kontak HP masih English?**
A: Kamu kemungkinan memilih mode `Clean Dialog`. Pilih `Full Translate` (atau `Custom` dengan mencentang `Objektif Misi` dan `Ponsel & Medsos`), lalu pasang ulang.

**Q: Apakah file game asli aman?**
A: Sebelum perubahan pertama, seluruh `2.359` blok asli disimpan ke `SubIndo-Original-Backup.zip` di dalam folder game lengkap dengan manifest SHA-256. Klik **Pulihkan English** kapan saja untuk mengembalikan semuanya byte-for-byte.

**Q: Apakah aman dari crash?**
A: Seluruh `2.359` blok terpasang lulus dekompresi `zlib` dengan panjang byte identik seperti file asli dan seluruh `2.327` tabel lulus verifikasi header `0DRPz`. Berbeda dengan metode mod loader loose-file, metode in-place tidak membebani streaming pool game.

**Q: Kenapa muncul peringatan "process cannot access file data.rpf"?**
A: Game GTA VI atau launcher Anda masih berjalan. Tutup keduanya terlebih dahulu lalu klik **Pasang Subtitle** lagi.

---

## Lisensi & Disclaimer

- Repositori dan paket `.subpack` ini **tidak mengandung file biner atau aset berhak cipta milik Rockstar Games / Take-Two Interactive**. Semua modifikasi diterapkan secara lokal pada salinan game milik pengguna sendiri.
- Grand Theft Auto VI dan seluruh merek dagang terkait adalah milik Take-Two Interactive Software, Inc.
- Menggunakan [`libdeflate v1.27`](https://github.com/ebiggers/libdeflate) di bawah lisensi MIT (lihat `LICENSE-libdeflate.txt`).
- Proyek komunitas oleh **Gustra** ([github.com/agusputra69](https://github.com/agusputra69)). Dukung pengembangan melalui [saweria.co/agusputra01](https://saweria.co/agusputra01).

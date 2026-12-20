# Changelog — ViceSub

## v1.4.1 (2026-12-20)
- **Perbaikan QA Subtitle Penuh:** Memperbaiki seluruh `26` baris `qa_failed` (`11` di basis Natural, `9` di Raw GTA 18+, `6` di Ramah Streamer) dan `5` baris mismatch tag RAGE tersembunyi sehingga tersisa `0` `qa_failed`, `0` CJK leak, `0` karakter rusak, `0` baris kosong, dan `0` mismatch tag.
- **Perbaikan Mistranslasi `"bitch" -> "bini"`:** Memperbaiki `38` baris Natural dan `99` baris Raw (baris Streamer terkait ikut dibersihkan pada tahap pembersihan overlay) serta `13` variasi akhiran (`bining`, `biniere`, `biniing`, `biniingan`, `biniwari`) menjadi padanan kontekstual (`jalang` / `orang rese`).
- **Pembersihan Total Ramah Streamer:** Membersihkan `14.385` baris overlay Ramah Streamer ditambah menambahkan `1.536` overlay baru untuk baris basis Natural yang sebelumnya lolos tanpa sensor (total `119.177` baris penempatan overlay). Hasil verifikasi E2E pada `2.359` blok RPF terpasang mencatat `0` umpatan keras, sementara `279` baris literal hewan anjing tetap dipertahankan.
- **Polish Ramah Semua Launcher:** Menambahkan deteksi proses `whiskey`, `victorysuspect`, dan `larp` pada pemeriksaan proses aktif serta mengganti pesan popup sukses menjadi netral (`Langsung klik Play di launcher Anda!`).
- **Hasil Uji v1.4.1 (`VSUB1`):**
  - `Clean Dialog`: `1.894` tabel, `469.901` baris (`34` skipped, `0` error).
  - `Full Translate (Natural)`: `2.247 / 2.327` tabel (`96,6%`), `521.456` baris (`80` skipped, `0` error).
  - `Full Translate (Ramah Streamer)`: `2.245 / 2.327` tabel, `522.807` baris (`119.177` overlay, `0` hard-swear block).
  - `Full Translate (Raw GTA 18+)`: `2.243 / 2.327` tabel, `519.965` baris (`114.743` overlay, `0` error).
  - Integritas: `2.359 / 2.359` blok lolos dekompresi `zlib` dengan ukuran byte persis sama, Restore SHA-256 `2.359 / 2.359` (`0` mismatch), `VSUB1` tamper rejection `rc=-4`, `0` kebocoran kunci atau path lokal.

## v1.4.0 (2026-12-20)
- **Auto-Update GitHub Releases:** Menambahkan tombol **Cek Update** di header, pemeriksaan otomatis di latar belakang saat aplikasi dibuka, dan perintah CLI `--cli-check-update`.
- **Deteksi Update Aplikasi & Paket:** Membandingkan versi SemVer `ViceSub-Installer.exe` serta membandingkan hash SHA-256 paket `.subpack` terhadap `SHA256SUMS.txt` di rilis terbaru, sehingga hotfix QA kecil pada subtitle langsung terdeteksi.
- **Fallback Anti Rate-Limit:** Jika `api.github.com` terkena HTTP 403, updater otomatis memakai redirect HTML `github.com/agusputra69/ViceSub/releases/latest`.
- **Keamanan Unduhan & Self-Swap:** Semua file unduhan diverifikasi SHA-256 (dan `VSUB1` AES-256-CBC + HMAC-SHA256 untuk `.subpack`) sebelum mengganti file lama; aplikasi mengganti dirinya sendiri dan restart otomatis.
- **Perbaikan Error CLI:** `RunCliInstall` kini mengembalikan JSON error rapi dengan exit code `1` ketika paket `.subpack` rusak atau dimodifikasi.

## v1.3.3 (2026-12-20)
- **Proteksi VSUB1 & Native Core:** Paket `.subpack` dienkripsi AES-256-CBC + HMAC-SHA256 melalui `vicesub_core.dll` (Windows CNG, stripped x64, 9,5 KB). Dekripsi hanya dilakukan di RAM dan menolak file rusak/termodifikasi secara otomatis.
- **Hardening Installer:** Menghapus debug symbols (`/debug-`), menambahkan `SuppressIldasm`, metadata Win32 Assembly, serta menghapus path lokal hardcoded dari binary rilis.
- **SuffixAlpha PRDz Packer:** Menggabungkan akhiran C-string + pengurutan alfabet + alignment adaptif (`1`, `4`, `16`, `32` byte) serta scan pemangkasan top-down (`98%`, `95%`, `92%`, `88%`, `82%`, `75%`) sebelum binary search untuk mencegah penurunan rasio kompresi pada campuran 50/50 EN+ID.
- **Lonjakan Cakupan:**
  - `Clean Dialog`: `1.894` tabel, `469.884` baris (`+53.417` baris dibanding v1.3.0; skipped turun dari `114` ke `34`).
  - `Full Translate (Natural)`: `2.247 / 2.327` tabel (`96,6%`), `521.437` baris (`96,2%` isi subpack; skipped turun dari `168` ke `80`).
  - `Full Translate (Raw 18+, VSUB1)`: `2.243 / 2.327` tabel, `519.942` baris (`114.734` overlay), `13,63` detik, `0` error.
  - `int_prisoau` pulih dari `1,0%` ke `94,7%`; `bil_pickau` dari `0%` ke `94,1%`; `story_357b30010` dari `0%` ke `97,9%`; `story_357d2e010` dari `0%` ke `100%`; `core_1458010` dari `0,2%` ke `98,1%`; `core_1b2e010` dari `0%` ke `100%` isi subpack.
- **Integritas:** `2.359 / 2.359` blok lolos dekompresi `zlib`, `2.327 / 2.327` tabel valid `0DRPz`, Restore SHA-256 `2.359 / 2.359` (`0` mismatch).

## v1.3.0 (2026-12-20)
- Beralih sepenuhnya dari mod loader `vicerpf_mods.dll` (yang rawan crash `0x80000003` / `0xc0000005`) ke in-place exact-length patching berbasis `libdeflate v1.27` level 12.
- Menghapus kebutuhan Folder Mods pada UI; tampilan diperingkas agar pas di layar tanpa terpotong taskbar.

## v1.2.0
- Branding ViceSub, ikon aplikasi custom, tema Dark Vice City Sunset, watermark Gustra, popup sukses & QR Saweria, serta dukungan 3 gaya bahasa (`Natural`, `Kasar / Raw GTA 18+`, `Ramah Streamer`).

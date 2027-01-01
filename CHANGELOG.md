# Changelog — ViceSub

## v1.4.3 (2027-01-01)
- **Perbaikan UI DPI & Footer Copyright (`ViceSub-Installer.exe`):** Memperbaiki posisi dan tinggi judul pada kontrol `DarkRadioOption` di panel **Gaya Bahasa** agar tidak terpotong atau tertimpa teks deskripsi pada DPI 125%–150%, serta menambahkan footer copyright resmi di bagian bawah aplikasi.
- **Perbaikan Besar Kualitas Terjemahan & Grammar:** Memperbaiki `3.373` baris basis Natural, `6.671` overlay Raw/Streamer, serta `8` perbaikan grammar dan label aksi kontekstual (`Loot` -> `Jarah`, `Drop` -> `Jatuhkan`, `Heal` -> `Pulihkan`, `Use` -> `Pakai`, `Drive` -> `Kemudikan`, frasa harfiah `kiss my ass` -> `persetan`, dan typo `Dan-la-gi pula`).
- **Pemadatan Overflow & Peningkatan Cakupan RPF:** Memangkas `-122 KB` UTF-8 pada tabel padat serta memperluas kurva scan packer (`topPcts`) di installer sehingga jumlah tabel overflow turun dari `296` ke `165` dan tabel cerita penting (`bil_pick`, `int_priso`) mencapai `100%` Bahasa Indonesia.
- **Hasil Uji v1.4.3 (`VSUB1`):**
  - `Clean Dialog (Natural)`: `1.900` tabel, `480.237` baris (`99,21%` dialog, `0` error).
  - `Full Translate (Natural)`: `532.338 / 542.321` baris (`98,16%` total, `0` error).
  - Paket `ViceSub-GTA6-ID-v1.4.3.subpack` (`16.139.784` byte, `2.328` resource, `542.321` baris, `raw=113.132` overlay, `streamer=119.191` overlay) lulus dekripsi native `vicesub_core.dll` dan uji tolak tamper (`rc=-4`).

## v1.4.2 (2026-12-27)
- **Audit Penuh 3 Tone (668.413 baris) & Perbaikan 6.677 Baris:** Memperbaiki `3.090` baris basis Natural, `3.438` baris overlay Raw/Streamer, serta menyisipkan `149` overlay Streamer baru.
- **Perbaikan 635 Baris Terskip / Kembali Bahasa Inggris:** Memperbaiki `81` baris basis Natural yang terlewat (termasuk seluruh `37` dialog `story_main` seperti dialog Lucia `"Are you fucking... kidding me.."`, `1` `story_secondary`, `5` `npc_freeroam`, `8` `phone_social`, dan `9` UI/objektif), ditambah `440` overlay Raw dan `114` overlay Streamer yang sempat kembali ke Inggris.
- **Pembersihan Typo & Kata Rusak:** Memperbaiki `16/16` kata rusak `"bangat"` secara kontekstual (`15` umpatan menjadi `bangsat`/`persetan`/`bodo amat`, `1` penguat menjadi `Bener banget, bro.`), `177` variasi typo `"bangsat"` (`bangsbat`, `bangsatt`, `bangsdat`, `bangsut`, serta Cyrillic `bangsат`), dan ratusan typo kata Indonesia lain (`idot`, `ceweh`, `buruuan`, `ngapalin`, `mulot`, `begu`, `tolon`, `astag`, `bregsek`, `bajinganan`, `anjrot`, `pengeut`, dll.).
- **Nol Kebocoran Aksara Asing & Awalan Bahasa:** Membersihkan `83` kebocoran karakter Cyrillic, Arab, Thai, Vietnam, dan Ceko (`(B.Š.)`) menjadi `0`, serta memperbaiki `4.110` awalan bahasa asing (`In Spanish:`, `In Italian:`, dll.) menjadi Bahasa Indonesia (`Bahasa Spanyol:`, `Bahasa Italia:`, dll.).
- **Penguatan Mode Ramah Streamer:** Membersihkan `964` overlay Streamer yang masih meloloskan umpatan dan menambah `149` overlay baru (`0` sisa umpatan keras Indonesia maupun Inggris; kata literal hewan anjing tetap dipertahankan).
- **Hasil QA v1.4.2 (`VSUB1`):**
  - `Clean Dialog`: `394.154 / 394.154` baris lulus QA (`100,00%`, `0` error, `0` mismatch tag RAGE).
  - `Full Translate`: `459.944 / 460.031` baris lulus QA (`99,98%`; `87` sisanya adalah judul lagu radio dan nama properti/komik asli).
  - Paket `ViceSub-GTA6-ID-v1.4.2.subpack` (`16.180.104` byte, `2.328` resource, `541.886` baris, `raw=113.668` overlay, `streamer=119.264` overlay) lulus dekripsi native `vicesub_core.dll` dan uji tolak tamper (`rc=-4`).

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

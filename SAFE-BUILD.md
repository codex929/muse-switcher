# Versi Aman — Fork codex929/muse-switcher

Fork ini adalah salinan dari [lucaisgrowing/muse-switcher](https://github.com/lucaisgrowing/muse-switcher)
versi **v1.9.11** (commit `8825314`), yang sudah diaudit kodenya pada 28 Desember 2026.
Hasil audit: tidak ditemukan pencurian cookie/token, telemetri, atau pengiriman data
diam-diam ke developer. Risiko utamanya bukan di kode, melainkan di binary rilis yang
tidak bertanda tangan dan fitur-fitur tambahan yang berisiko bila diaktifkan.

Dokumen ini menjelaskan perubahan pengamanan di fork ini, cara build sendiri, dan
aturan pakai yang aman. Aplikasi aslinya berlisensi **MIT**; atribusi ke upstream
tetap dipertahankan (lihat file `LICENSE`).

## Perubahan dibanding upstream v1.9.11

1. **Cek update otomatis mati secara default** (Windows, macOS, Android).
   Aplikasi tidak lagi menghubungi GitHub sendiri untuk mengecek versi baru.
   Pengaturan yang sudah tersimpan tidak diubah; ini hanya mengubah default
   untuk instalasi/pengaturan baru.
2. **Updater hanya percaya rilis dari fork ini** (`codex929/muse-switcher`),
   bukan lagi dari repo upstream. Jadi kalaupun cek update diaktifkan manual,
   update yang diterima hanya yang diterbitkan dari fork ini setelah direview.
   Tautan atribusi ke upstream di README dan aplikasi tidak diubah.
3. **Muse Code proxy mati secara default** (Windows, macOS). Proxy lokal di
   `127.0.0.1:18421` ini sebelumnya menyala sejak startup tanpa autentikasi,
   sehingga proses lokal lain bisa memakai API key provider yang tersimpan.
   Fiturnya tetap ada dan bisa diaktifkan manual bila memang dibutuhkan.
4. **Passphrase backup minimum 12 karakter** untuk membuat backup/sync
   terenkripsi baru (sebelumnya 4). File backup berisi cookie semua akun,
   jadi passphrase pendek terlalu mudah ditebak offline. Backup lama dengan
   passphrase pendek **tetap bisa dibuka** — aturan baru hanya untuk enkripsi.
5. **Versi Tauri CLI dikunci** ke `@tauri-apps/cli@2.13.1` (sebelumnya `@2`
   yang selalu mengambil versi 2.x terbaru saat build). Build jadi bisa
   direproduksi dan tidak berubah diam-diam mengikuti rilis baru.

Fitur berisiko lain (relay mobile, shared vault, MCP gateway, local bridge,
auto-approve) sudah mati secara default dari upstream dan tetap dibiarkan mati.

## Cara build aplikasi Windows dari fork ini

Prasyarat:

- Windows 10/11 x64
- Node.js 20 atau lebih baru
- Rust stable (via rustup) beserta Microsoft C++ Build Tools
- WebView2 Runtime (biasanya sudah ada di Windows 11)

Langkah:

```powershell
git clone https://github.com/codex929/muse-switcher.git
cd muse-switcher
npm ci
npm test
npm run typecheck
npm run build:win
```

Catatan:

- Gunakan `npm ci`, bukan `npm install`, supaya dependensi persis mengikuti
  `package-lock.json` yang sudah direview.
- `npm run build:win` menjalankan audit-gate proyek, build UI, lalu Tauri
  (versi CLI terkunci) untuk menghasilkan installer NSIS
  (`Muse-Switcher-*-Windows-x64-setup.exe`) di folder target Tauri.
- Installer hasil build sendiri tidak bertanda tangan digital, jadi SmartScreen
  mungkin tetap muncul. Itu normal untuk build sendiri — yang penting sumbernya
  adalah kode fork ini yang sudah direview, bukan binary unduhan.

## Aturan pakai yang aman

- **Pakai fungsi intinya saja**: login, switch akun, grup. Biarkan **relay
  mobile, shared vault, MCP gateway, local bridge, plugin komunitas, dan
  auto-approve tetap mati**, kecuali benar-benar paham risikonya.
- **Muse Code proxy biarkan mati** kecuali sedang memakai provider eksternal
  lewat Muse Code.
- **Update manual saja, hanya dari fork ini**, setelah perubahan upstream
  direview (lihat bagian berikutnya). Jangan mengaktifkan cek update otomatis
  ke upstream dan jangan memasang binary rilis upstream.
- **Passphrase backup panjang dan unik** (minimum 12 karakter sekarang;
  lebih panjang lebih baik). Anggap file `.musebackup` dan salinan WebDAV-nya
  setara dengan semua sesi akunmu.
- **Folder `%APPDATA%\MuseSwitcher` adalah folder kredensial.** Di dalamnya ada
  store aplikasi (API key, password WebDAV, token relay/Drive/MCP dalam bentuk
  plaintext) dan profil WebView2 tiap akun. Jangan sinkronkan folder ini ke
  cloud, jangan dibagikan, dan aktifkan BitLocker di perangkat.
- Jangan menempel ekspor cookie ke mana pun, dan aktifkan autentikasi dua
  faktor untuk akun Meta.
- Ingat: ini klien pihak ketiga untuk multi-akun. Risiko deteksi/ketentuan
  layanan dari Meta tetap ada, terutama bila fitur automasi dipakai agresif.

## Cara mereview update upstream sebelum masuk ke fork

1. Tambahkan upstream sebagai remote (sekali saja):
   `git remote add upstream https://github.com/lucaisgrowing/muse-switcher.git`
2. Ambil perubahan terbaru tanpa menggabungkannya:
   `git fetch upstream`
3. Baca diff-nya dulu, terutama file yang menyentuh jaringan, cookie,
   penyimpanan, updater, dan workflow CI:
   `git diff main..upstream/main --stat`, lalu per file yang mencurigakan.
4. Periksa hal-hal ini di diff: endpoint/host baru, pengiriman data ke server
   baru, perubahan default fitur (relay/vault/auto-approve/proxy), dependensi
   baru, dan perubahan workflow rilis.
5. Kalau bersih, gabungkan: `git merge upstream/main`, lalu pastikan lima
   perubahan pengamanan di atas tidak tertimpa (cek default auto-update,
   alamat updater, default Muse Code proxy, minimum passphrase, dan versi
   Tauri CLI).
6. Jalankan `npm ci`, `npm test`, dan `npm run typecheck` sebelum build dan
   sebelum menerbitkan rilis apa pun dari fork ini.

## Lisensi

Kode asli © para kontributor muse-switcher, berlisensi MIT (lihat `LICENSE`).
Fork ini mempertahankan lisensi dan atribusi tersebut; perubahan pengamanan di
atas adalah tambahan di fork `codex929/muse-switcher`.

# Ekstrak Pribadi

Untuk mengambil hasil langsung ke laptop Windows, ikuti [panduan WinSCP di Debian 13](docs/winscp.md).

Bot Telegram untuk mengekstrak arsip melalui chat pribadi. Kirim arsip ke bot,
lalu bot mengunduh, mengekstrak, dan mengirim kembali file hasilnya.
Akses dibatasi untuk satu akun pemilik.

**Status: implementasi awal, telah diuji lokal.** Belum ada pengujian lengkap
dengan Telegram nyata, transfer arsip 2 GB, atau pemasangan pada AlmaLinux 10.2.
Repository ini belum merupakan rilis produksi yang terverifikasi.

## Fitur

- Arsip masuk maksimal **2.000 MB** (2.000.000.000 byte, bukan 2 GiB).
- Ekstraksi ZIP, 7z, TAR, TAR.GZ, RAR, dan format yang didukung libarchive.
  ZIP, 7z, dan TAR.GZ sudah diuji dengan arsip nyata secara lokal; RAR belum diuji.
- Dialog password: minta password, coba lagi jika keliru, atau `/cancel` tanpa
  mengunggah ulang arsip. 7z AES memakai py7zr; ZIP klasik/AES sudah diuji.
- Foto dan video yang didukung dikirim dengan preview saat dikirim satu per satu.
- Jika total hasil melebihi 30 file, gambar dikemas ke ZIP. Video dan file lain
  tetap dikirim satu per satu.
- File hasil di atas 2.000 MB dibagi menjadi bagian maksimal 1.900 MB.
- Pendaftaran pemilik melalui pesan sekali pakai ke bot sendiri.
- Perintah bantuan, status proses, dan pembatalan.
- Pembatasan ukuran hasil, jumlah file, waktu ekstraksi, serta ruang disk.
- Pembersihan file sementara dan cache dokumen yang tertinggal.
- Docker Compose untuk bot dan Local Bot API, tanpa port yang dipublikasikan.

## Alur kerja

```text
Chat pribadi pemilik
        |
        v
Pemeriksaan akses dan ukuran arsip
        |
        v
Local Bot API mengunduh arsip ke volume bersama
        |
        v
Proses terpisah mengekstrak dan membatasi hasil
        |
        v
Bot mengirim file satu per satu atau mengemasnya menjadi ZIP
        |
        v
File sementara dibersihkan
```

Local Bot API digunakan karena batas unduh Bot API standar tidak mencukupi untuk
arsip 2 GB. Lihat [dokumentasi Telegram](https://core.telegram.org/bots/api#using-a-local-bot-api-server).

## Batas awal

| Pengaturan | Nilai |
| --- | --- |
| Ukuran arsip masuk | 2.000.000.000 byte |
| Total hasil ekstraksi | 20.000.000.000 byte |
| Jumlah file biasa | 10.000 per arsip |
| Jumlah entri, termasuk folder | 30.000 per arsip |
| Kemasan ZIP gambar otomatis | Lebih dari 30 file hasil, dihitung dari semua jenis file |
| Ukuran satu paket ZIP hasil | 1.900.000.000 byte |
| Pekerjaan bersamaan | 1, tanpa antrean |
| Waktu ekstraksi | Maksimal 1 jam |
| Waktu tunggu password | 10 menit setiap permintaan |
| Cadangan disk saat menulis hasil, paket, atau bagian | 10.000.000.000 byte |
| Ukuran bagian file besar | 1.900.000.000 byte |
| Pembersihan cache dokumen tertinggal | Saat idle, umur lebih dari 4 jam |

Batas ditetapkan di `bot.py` dan `extractor.py`; belum bisa diubah melalui Telegram
atau `.env`. Cadangan disk diperiksa program, bukan kuota filesystem yang membatasi
seluruh penggunaan disk server.

## Persyaratan

- Bot khusus dari [@BotFather](https://t.me/BotFather).
- `api_id` dan `api_hash` sendiri dari [my.telegram.org](https://my.telegram.org),
  sesuai [panduan aplikasi Telegram](https://core.telegram.org/api/obtaining_api_id).
- Docker Engine dan plugin Docker Compose.
- Koneksi keluar ke Telegram dan registry paket/image.
- Minimal **35 GB ruang kosong** untuk lolos pemeriksaan pemasang otomatis.
- RAM 16 GB direkomendasikan untuk host. Batas memori bot dan API masing-masing
  6 GB dan 4 GB; kebutuhan aktual bergantung arsip dan penggunaan server lainnya.

`bootstrap.sh` khusus **AlmaLinux 10** dan memerlukan root. Image bot memakai
Linux/Python 3.13. Pengujian lokal menggunakan Docker Desktop Linux; paket dan
SELinux pada AlmaLinux masih perlu diverifikasi.

## Pengujian lokal

Tes tidak memerlukan token, `.env`, pendaftaran pemilik, atau VPS. Jalankan dari
folder repository:

```bash
docker build -t ekstrak-pribadi:local .
docker run --rm --network none ekstrak-pribadi:local python -m unittest discover -s tests -v
```

**Pemeriksaan terakhir: 65 tes lulus.** Cakupan meliputi ekstraksi ZIP/TAR.GZ/7z,
penolakan traversal/link, batas byte aktual, pemecahan file, pengemasan ZIP, akses pemilik,
pembatalan, pembersihan, dialog password, dekripsi nyata, pemilihan media/fallback,
HTTP simulasi, dan wizard. Lihat bukti serta batas
verifikasi di [docs/verification.md](docs/verification.md).

Pemeriksaan sintaks pemasang:

```bash
docker run --rm --network none ekstrak-pribadi:local bash -n /app/bootstrap.sh
```

## Pemasangan pada AlmaLinux 10

Bagian ini dipakai saat sudah siap memasang. Tidak perlu dijalankan untuk membaca
kode, mengunggah repository, atau menjalankan tes lokal.

1. Clone repository ke server:

   ```bash
   git clone https://github.com/qulDev/Ekstak-Pribadi-BOT.git ekstrak-pribadi
   cd ekstrak-pribadi
   ```

   Jika Git belum tersedia, salin source melalui SCP atau gunakan arsip source
   layanan Git. Pemasang tidak menginstal Git.

2. Dari sesi root AlmaLinux, jalankan:

   ```bash
   bash bootstrap.sh
   ```

   Skrip memeriksa OS, ruang disk, dan konflik `podman-docker`; memasang Docker CE
   dari repositori RHEL; membangun image; menjalankan tes; membuka wizard; kemudian
   menjalankan layanan. Skrip tidak mematikan SELinux/firewall atau menghapus paket
   konflik otomatis. Kompatibilitas repo Docker harus diperiksa saat pemasangan.

3. Masukkan token BotFather, App `api_id`, dan App `api_hash` langsung di terminal.
   Token/hash tidak terlihat saat diketik. Buka tautan bot dari wizard, lalu kirim
   pesan `/setup ...` persis seperti instruksi melalui chat pribadi akun pemilik.

4. Wizard menyimpan `.env` dengan izin `600` dan penanda `.setup-complete`, lalu
   memindahkan bot dari cloud Bot API ke Local Bot API menggunakan `logOut`.
   Gunakan bot khusus karena setup juga menghapus webhook yang sudah ada.

5. Tunggu pesan **Bot siap**. Uji ZIP kecil terlebih dahulu, periksa hasilnya,
   kemudian naikkan ukuran pengujian secara bertahap.

Tidak perlu domain atau membuka port 8081 ke internet.

### Konfigurasi

[.env.example](.env.example) hanya menjelaskan nama variabel. Gunakan wizard;
mengisi `.env` manual saja tidak mendaftarkan pemilik atau memindahkan Bot API.

| Variabel | Kegunaan |
| --- | --- |
| `BOT_TOKEN` | Token bot dari BotFather |
| `TELEGRAM_API_ID` | ID aplikasi untuk Local Bot API |
| `TELEGRAM_API_HASH` | Hash aplikasi untuk Local Bot API |
| `OWNER_ID` | ID numerik pemilik yang didaftarkan wizard |
| `DEFAULT_ARCHIVE_PASSWORD` | Password bawaan arsip, opsional |

## Penggunaan

| Perintah / tindakan | Hasil |
| --- | --- |
| `/start` atau `/help` | Petunjuk penggunaan |
| Kirim arsip sebagai dokumen | Unduh, ekstrak, dan kirim hasil |
| `/status` | Tahap proses dan waktu berjalan |
| `/cancel` | Meminta pembatalan pekerjaan |

### Foto dan video dengan preview

Bot memilih cara kirim berdasarkan ekstensi, tanpa mengonversi file terlebih dahulu:

| File hasil | Cara kirim |
| --- | --- |
| `.jpg`, `.jpeg`, `.png`, `.webp` sampai 10.000.000 byte | Foto (`sendPhoto`) |
| `.mp4`, `.m4v`, `.mov` | Video (`sendVideo`) |
| Foto di atas batas tersebut, format lain, atau bagian `.part001` | Dokumen (`sendDocument`) |

Ekstensi tidak menjamin isinya valid. Telegram memeriksa isi, dimensi foto, dan
dukungan format video. Jika percobaan media ditolak dengan respons API `400` atau
`413`, bot mencoba sekali lagi sebagai dokumen, dengan caption yang sama.
Error koneksi, akses, rate limit, atau server tidak memicu fallback ini. Khusus
koneksi yang terputus, bot tidak tahu apakah media sudah diterima, sehingga tidak
langsung mengulang pengiriman sebagai dokumen.

Foto yang dikirim sebagai media dapat diproses ulang oleh Telegram; hasil yang
diterima tidak dijamin identik byte demi byte dengan gambar dalam arsip. Video
tidak dikonversi atau diberi thumbnail buatan bot. Preview/thumbnail dan kemampuan
pemutaran akhirnya bergantung Telegram, format, dan aplikasi penerima. Video yang
terpecah karena terlalu besar tetap perlu digabungkan dahulu.

### Password arsip dan percobaan ulang

Untuk arsip yang sering memakai password yang sama, tambahkan satu baris di
`.env` pada VPS dan pakai tanda kutip tunggal agar karakter seperti `$` tetap literal:

```dotenv
DEFAULT_ARCHIVE_PASSWORD='gantikan dengan password kamu'
```

Terapkan perubahan dengan `docker compose up -d --no-deps --force-recreate bot`
saat bot sedang kosong. Kosongkan nilai untuk menonaktifkan password bawaan.

Bot mencoba password bawaan sekali saat mendeteksi arsip terkunci. Password yang
diberikan lewat caption berlaku untuk arsip itu dan mengesampingkan password
bawaan. Jika password tidak cocok atau belum tersedia, bot meminta password di
chat pribadi. Arsip yang sudah diunduh dipakai untuk percobaan berikutnya.

- Kirim `/cancel` kapan saja untuk membatalkan dan membersihkan file sementara.
- `/status` tetap bisa digunakan ketika bot menunggu password.
- Tidak ada jawaban selama 10 menit: pekerjaan dibatalkan dan file dibersihkan.
- Arsip lain ditolak selama pekerjaan masih aktif. Hasil parsial dari percobaan
  gagal dibersihkan dan tidak dikirim ke Telegram.
- Setelah restart, kirim ulang arsip jika pekerjaan belum selesai.
- Password melalui chat dipakai persis seperti teks yang dikirim, termasuk spasi.
  `/start`, `/help`, `/status`, dan `/cancel` tetap merupakan perintah bot.

Caption password lama masih didukung, jika Anda ingin memberikannya sejak awal:

```text
password: KATA_SANDI_ARSIP
```

7z AES, termasuk nama file yang dienkripsi, memakai py7zr. ZIP klasik/ZipCrypto
dan ZIP AES memakai libarchive dan telah diuji dengan fixture nyata. Metode
kompresi/enkripsi lain, terutama varian RAR, tetap bergantung dukungan pustaka.
Arsip terenkripsi yang rusak dapat menghasilkan error seperti password salah;
gunakan `/cancel` jika beberapa password yang benar tetap ditolak.

Password bawaan disimpan di `.env` pribadi VPS. Password dari chat atau caption
dipakai sementara di memori bot. Bot tidak menulis password ke log atau state
pekerjaan. Pesan password dan caption tetap berada dalam riwayat chat Telegram.

### ZIP hasil otomatis

Jika total hasil ekstraksi melebihi 30 file, bot mengemas gambar ke
`hasil-001.zip`, `hasil-002.zip`, dan seterusnya sesuai ukuran gambar.
Format gambar untuk ZIP meliputi JPG, JPEG, PNG, WEBP, GIF, BMP, TIF, TIFF, HEIC,
HEIF, dan AVIF. Setelah ZIP gambar, bot mengirim video dan file lain satu per satu.
Jika arsip hanya berisi video, bot langsung mengirim video. Buka setiap ZIP secara terpisah
dan ekstrak ke folder tujuan yang sama untuk menyatukan hasil. Bot membuat dan
menghapus setiap paket secara bergiliran. ZIP menyimpan isi file tanpa kompresi ulang.
File yang terlalu besar untuk masuk paket dikirim terpisah. Jika ukurannya melebihi
2.000 MB, bot membaginya menjadi potongan biner.

Untuk kiriman satu per satu, jalur folder dicantumkan pada caption. Folder kosong
tidak dikirim. Arsip di dalam arsip tidak diekstrak secara rekursif.

### Menggabungkan file besar

Bagian `.part001`, `.part002`, dan seterusnya adalah potongan biner. Simpan semua
bagian dari pekerjaan yang sama dalam satu folder, lalu gabungkan sesuai urutan.

Linux:

```bash
cat -- video.mkv.part* > video.mkv
```

Command Prompt Windows, contoh dua bagian:

```bat
copy /b video.mkv.part001+video.mkv.part002 video.mkv
```

Tambahkan nama bagian lain jika ada.

## Mengelola layanan

Jalankan dari folder repository yang memiliki konfigurasi `.env`:

```bash
docker compose ps
docker compose logs --tail 50 bot
docker compose restart bot
docker compose stop
```

`stop` mempertahankan volume. Pekerjaan yang terhenti tidak dilanjutkan otomatis;
kirim ulang arsip setelah bot aktif. Jika gagal di tengah pengiriman, pengiriman
ulang dapat menghasilkan dokumen duplikat untuk hasil yang sebelumnya sudah masuk.

## Keamanan dan privasi

- Hanya ID pemilik di chat pribadi yang bisa memakai bot. Pengguna lain/grup diabaikan.
- Ekstraksi menerima file biasa/folder; menolak link, perangkat, jalur absolut,
  traversal `..`, dan nama file bertabrakan. Byte hasil dibatasi saat ditulis.
- Proses ekstraksi memiliki batas memori/waktu. Password arsip diteruskan melalui
  stdin, bukan argumen proses, environment, log, atau berkas state pekerjaan.
- Bot/API berjalan sebagai UID `101`, filesystem utama read-only, tanpa Docker
  socket/capabilities. Layanan `init` sesaat memakai root untuk kepemilikan volume.
- Bot/API berbagi UID dan volume. Ekstraksi bukan sandbox container tersendiri;
  ini tidak menjamin isolasi terhadap celah pustaka pembaca arsip.
- File sementara dibersihkan setelah sukses/gagal/pembatalan. Pesan asli dan hasil
  yang sudah terkirim tetap berada di Telegram.
- Tidak ada pemindaian antivirus. Jangan menjalankan file hasil yang tidak dikenal.
- `.env`, `.setup-complete`, log, dan arsip paket dikecualikan dari Git/build.
  Output `docker compose config` tanpa `--quiet` mengandung rahasia; jangan bagikan.

## Kekurangan dan pekerjaan berikutnya

1. Belum ada pengujian dari Telegram asli sampai hasil diterima, termasuk transfer 2 GB.
2. Pemasangan Docker dan SELinux AlmaLinux 10.2 belum diuji di VPS nyata.
3. Pengiriman mengulang permintaan saat Telegram memberi `retry_after`, maksimal
   tiga kali per permintaan. Antrean dan kelanjutan setelah restart belum tersedia.
4. Pembatalan menunggu permintaan Telegram yang sudah berjalan. Timeout unduh/unggah
   masing-masing 30/60 menit; retry dapat menambah waktu tunggu.
5. Status belum menampilkan persentase, kecepatan transfer, atau estimasi selesai.
6. RAR dan skema enkripsi selain fixture ZIP/7z yang diuji belum terverifikasi;
   tidak semua metode didukung. Arsip pengguna yang memicu laporan belum diuji langsung.
7. Batas operasi belum bisa dikonfigurasi. Pemulihan setup setelah `logOut`, rotasi
   token, dan penggantian pemilik belum diotomatisasi.
8. Cadangan disk dan pembersihan cache belum diverifikasi pada server nyata.
9. Lisensi belum ditentukan; berkas `LICENSE` belum tersedia.
10. Preview media belum diuji langsung di Telegram; tidak semua format video/foto
    dapat ditampilkan. Belum ada konversi video, thumbnail khusus, atau pilihan
    mengirim foto sebagai file asli tanpa pemrosesan Telegram.

## Struktur repository

```text
bot.py                    Telegram dan pengelolaan pekerjaan
extractor.py              Ekstraksi bertahap dan pemecahan hasil
setup.py                  Wizard kredensial dan pendaftaran pemilik
bootstrap.sh              Pemasang AlmaLinux 10
compose.yaml              Layanan, volume, dan batas sumber daya
Dockerfile                Image Python + libarchive + py7zr
requirements.txt          Dependensi Python
.env.example              Nama konfigurasi tanpa kredensial
tests/                    Pengujian otomatis
docs/verification.md      Bukti dan batas pengujian
docs/design.md            Rancangan awal
docs/plan.md              Catatan implementasi awal
docs/media-preview.md     Rancangan dan pengujian pengiriman media
docs/password-dialog.md   Rancangan dialog dan dekripsi arsip berpassword
```

Image Local Bot API memakai kemasan pihak ketiga aiogram, dikunci ke digest;
versi yang diperiksa adalah Bot API 10.3. Image Python mengikuti tag
`python:3.13-slim-trixie`, sehingga hasil build dapat berubah mengikuti pembaruan
tag/paket sistem. Dependensi langsung dikunci ke `libarchive-c==5.3` dan
`py7zr==1.1.4`; dependensi transitif py7zr mengikuti batas versi paket tersebut.

## Mengunggah ke Git

Unggah source dan dokumentasi. `.env.example` boleh disertakan karena kosong.
`ekstrak-pribadi.tar.gz` adalah hasil pengemasan lokal dan tidak perlu masuk Git.
Penanda `.setup-complete` harus dibuat kembali di setiap pemasangan.

Sebelum commit, periksa daftar dan isi perubahan:

```bash
git status --short
git diff --cached
```

Alamat remote, visibilitas repository, dan lisensi ditentukan pemilik proyek.

## Referensi

- [Telegram Local Bot API](https://core.telegram.org/bots/api#using-a-local-bot-api-server)
- [Source Telegram Bot API](https://github.com/tdlib/telegram-bot-api)
- [Docker Engine untuk RHEL](https://docs.docker.com/engine/install/rhel/)
- [Image aiogram/telegram-bot-api](https://github.com/aiogram/telegram-bot-api)
- [libarchive-c](https://github.com/Changaco/python-libarchive-c)
- [py7zr](https://py7zr.readthedocs.io/en/latest/api.html)

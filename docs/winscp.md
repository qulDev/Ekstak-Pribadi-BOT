# Unduh hasil ekstraksi melalui WinSCP (Debian 13)

Siapkan VPS dengan bot yang sudah berjalan, akses administrator SSH, dan WinSCP
di laptop ([pemasang resmi](https://winscp.net/eng/download.php)). Gunakan IP
dan port SSH VPS. Buka dua sesi administrator dan biarkan satu tetap terbuka
sampai login WinSCP berhasil. Langkah berikut dijalankan sebagai root pada VPS.

## Siapkan akun dan folder

Perintah ini untuk pemasangan pertama. Pilih password khusus akun unduhan saat
diminta. Catat sendiri password itu untuk login WinSCP.

```bash
adduser --disabled-password --gecos '' --no-create-home --home /hasil --shell /usr/sbin/nologin ekstrak-download &&
passwd ekstrak-download
```

```bash
install -d -m 0755 -o root -g root /srv/ekstrak-pribadi /srv/ekstrak-pribadi/public &&
install -d -m 0700 -o 101 -g 101 /srv/ekstrak-pribadi/staging &&
install -d -m 0750 -o 101 -g ekstrak-download /srv/ekstrak-pribadi/public/hasil &&
df -h /srv/ekstrak-pribadi
```

UID 101 adalah pengguna bot di container. Direktori staging dan hasil harus ada di
filesystem yang sama. Sediakan ruang untuk hasil (maks. 20 GB per arsip) serta
cadangan 10 GB. Hasil beberapa pekerjaan dapat tersimpan bersamaan.

## Batasi akun ke unduhan

Buat salinan konfigurasi lalu tambahkan blok ini **sekali** di akhir konfigurasi
SSH. Periksa sintaks sebelum memuat ulang.

```bash
cp -p /etc/ssh/sshd_config /etc/ssh/sshd_config.before-ekstrak &&
cat >> /etc/ssh/sshd_config <<'EOF'

Match User ekstrak-download
    ChrootDirectory /srv/ekstrak-pribadi/public
    ForceCommand internal-sftp -R -d /hasil
    PasswordAuthentication yes
    DisableForwarding yes
    PermitTTY no
EOF
/usr/sbin/sshd -t && systemctl reload ssh
```

Jika validasi atau login bermasalah, gunakan sesi administrator yang masih
terbuka. Untuk memulihkan konfigurasi awal segera setelah pemasangan:

```bash
cp -p /etc/ssh/sshd_config.before-ekstrak /etc/ssh/sshd_config &&
/usr/sbin/sshd -t && systemctl reload ssh
```

Di WinSCP pilih **SFTP**, isi IP VPS, port SSH, pengguna `ekstrak-download`,
dan password akun tadi. Cocokkan sidik jari kunci saat koneksi pertama dengan
jenis kunci yang sama di VPS (`ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub`
untuk ED25519). Login akan membuka `/hasil`. Pastikan membuat file atau folder di sana ditolak.

## Aktifkan bot

Saat bot sedang kosong, buka folder instalasi yang berisi `compose.yaml`
dan `.env`, lalu perbarui kode.

```bash
git pull --ff-only
```

Pada pemasangan pertama, jalankan `cp -n compose.laptop.yaml compose.override.yaml`
agar Compose otomatis memasang direktori hasil. Jika sudah memakai override
untuk pengaturan sendiri, gabungkan isi kedua file secara manual. Setelah itu:

```bash
docker compose config --quiet &&
docker build -t ekstrak-pribadi:local . &&
docker compose up -d --no-deps --force-recreate bot
```

Kirim `/mode laptop` dan unggah ZIP kecil. Setelah notifikasi siap, segarkan
panel kanan WinSCP dan tarik folder hasil ke panel laptop. Cocokkan isi file
serta ukurannya. Gunakan `/hasil` untuk melihat folder yang masih tersedia,
dan `/mode telegram` untuk mengirim hasil pekerjaan berikutnya ke chat.
Pilihan tersimpan setelah restart. Mode awal adalah Telegram.

Setiap arsip mendapat folder unik. File tetap berupa hasil ekstraksi asli,
termasuk saat jumlahnya lebih dari 30. Unduh sebelum waktu kedaluwarsa WITA
yang tercantum (24 jam setelah selesai). Bot membersihkan folder kedaluwarsa
saat mulai dan setiap sekitar 15 menit selama berjalan. Untuk membandingkan
kecepatan, coba unduh file yang sama melalui kedua mode.

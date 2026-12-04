# MedicOS

Distro Linux kustom untuk **diagnostik dan rescue**, berbasis **Ubuntu 22.04.5 LTS (Jammy Jellyfish)**, dibuat dengan **Cubic**, desktop **XFCE** + LightDM.

> Proyek Mata Kuliah Sistem Operasi, Tahap 1. Kelompok 3.
> Dosen: Jeffry, S.Kom., M.T.

## Daftar Isi

1. [Identitas Kelompok](#1-identitas-kelompok)
2. [Ringkasan Distro](#2-ringkasan-distro)
3. [Spesifikasi Bahan dan Lingkungan](#3-spesifikasi-bahan-dan-lingkungan)
4. [Paket yang Dipasang](#4-paket-yang-dipasang)
5. [Cara Build (Konfigurasi dari Awal)](#5-cara-build-konfigurasi-dari-awal)
6. [Pengujian](#6-pengujian)
7. [Troubleshooting](#7-troubleshooting)
8. [Struktur Repositori](#8-struktur-repositori)
9. [Kontribusi Anggota](#9-kontribusi-anggota)

## 1. Identitas Kelompok

> Ditulis oleh: **Fharhan Sumardi Saputra**

| Nama | NIM |
|---|---|
| Fharhan Sumardi Saputra | 251011132 |
| Nur Hadelya Mustari | 251011107 |
| Meilda Dwi Indriyanti | 251011100 |
| Farid Wadipraja | 251011141 |
| Mutmainnah | 251011099 |
| Anugrah Aprilia | 251011027 |
| Titin Safitri | 251011011 |
| Marliza Binti Mingkas | 251011094 |
| Muhammad Ali R | 251011119 |
| Salman Alfarizy Syahrir | 251011149 |

## 2. Ringkasan Distro

> Ditulis oleh: **Fharhan Sumardi Saputra**

| Item | Nilai |
|---|---|
| Nama distro | MedicOS |
| Distro induk | Ubuntu 22.04.5 LTS Desktop amd64 |
| Alat remaster | Cubic |
| Desktop | XFCE + LightDM |
| Tema | Diagnostik dan rescue |
| Zona waktu | Asia/Makassar |
| Locale | en_US.UTF-8 dan id_ID.UTF-8 |

## 3. Spesifikasi Bahan dan Lingkungan

> Ditulis oleh: **Nur Hadelya Mustari**

| Komponen | Spesifikasi |
|---|---|
| OS host build | Ubuntu 22.04 / 24.04 LTS (native atau VM) |
| RAM dan disk | RAM minimal 8 GB, disk kosong minimal 50 GB |
| ISO induk | `ubuntu-22.04.5-desktop-amd64.iso` |
| Alat remaster | Cubic dari PPA `ppa:cubic-wizard/release` |
| Alat uji | Oracle VirtualBox |

Aset gambar (taruh di `tahap1/assets/`):

| Aset | File | Ukuran |
|---|---|---|
| Wallpaper desktop dan login | `wallpaper-distro.png` | 1920 x 1080 px |
| Logo boot splash | `logo-distro.png` | 256 x 256 px, PNG transparan |

## 4. Paket yang Dipasang

> Ditulis oleh: **Salman Alfarizy Syahrir**

| No | Paket | Fungsi dan alasan |
|---|---|---|
| 1 | htop | Memantau CPU, RAM, dan proses secara real-time |
| 2 | smartmontools | Memeriksa kesehatan HDD/SSD lewat data S.M.A.R.T. |
| 3 | testdisk | Memulihkan partisi yang hilang dan berkas yang terhapus |
| 4 | gparted | Mengatur partisi disk lewat tampilan grafis |
| 5 | memtester | Menguji RAM untuk mendeteksi memori rusak |
| 6 | iotop | Memantau aktivitas baca/tulis disk per proses |
| 7 | nmap | Mendiagnosis jaringan dan memeriksa port |
| 8 | ncdu | Memeriksa penggunaan ruang disk |
| 9 | lshw | Menampilkan detail hardware |
| 10 | gddrescue | Menyalin data dari disk yang mulai rusak |

Paket yang dihapus: `ubuntu-desktop`, `gnome-shell`, `gdm3`, `libreoffice*`, `rhythmbox*`, `thunderbird*`, `aisleriot`, `gnome-mahjongg`, `gnome-mines`, `gnome-sudoku`. Alasannya: diganti XFCE yang lebih ringan dan tidak relevan dengan tema diagnostik.

## 5. Cara Build (Konfigurasi dari Awal)

Semua perintah pada langkah 2 sampai 7 diketik di **terminal virtual Cubic** (prompt `root@cubic:~#`), bukan di terminal host. Jalankan satu blok, tunggu prompt kembali, lalu lanjut.

### Langkah 1. Pasang Cubic dan buat project

> Ditulis oleh: **Fharhan Sumardi Saputra**

Di terminal host:

```bash
sudo apt-add-repository universe
sudo apt-add-repository ppa:cubic-wizard/release
sudo apt update
sudo apt install -y cubic
mkdir -p ~/Proyek_SO
cubic
```

Di Cubic:

1. Pilih folder project (`~/Proyek_SO`), klik **Next**.
2. Pilih ISO induk `ubuntu-22.04.5-desktop-amd64.iso`.
3. Isi **Filename**, **Volume ID**, dan **Disk Name** dengan `MedicOS`.
4. **Hilangkan centang** "Update the release description", supaya `PRETTY_NAME` tidak ditimpa Cubic.
5. Klik **Next** sampai halaman snap. Biarkan semua snap (tidak ada yang dihapus), klik **Customize** sampai muncul terminal `root@cubic:~#`.

### Langkah 2. Update repositori

> Ditulis oleh: **Meilda Dwi Indriyanti**

```bash
apt update
apt-add-repository universe
apt-add-repository multiverse
```

### Langkah 3. Ganti desktop ke XFCE dan LightDM

> Ditulis oleh: **Meilda Dwi Indriyanti**

```bash
DEBIAN_FRONTEND=noninteractive apt install -y xfce4 xfce4-goodies lightdm lightdm-gtk-greeter xfce4-terminal network-manager-gnome
```

Jadikan LightDM display manager bawaan:

```bash
echo "lightdm shared/default-x-display-manager select lightdm" | debconf-set-selections
echo "/usr/sbin/lightdm" > /etc/X11/default-display-manager
dpkg-reconfigure -f noninteractive lightdm
cat /etc/X11/default-display-manager
```

Output harus `/usr/sbin/lightdm`. Hapus GNOME dan aplikasi berat:

```bash
apt purge -y ubuntu-desktop gnome-shell gdm3 libreoffice* rhythmbox* thunderbird* aisleriot gnome-mahjongg gnome-mines gnome-sudoku
apt autoremove -y
```

Pasang ulang installer dan live-boot (wajib):

```bash
apt install -y ubiquity ubiquity-frontend-gtk casper
```

> Pesan `ERROR couldn't connect to zsys daemon` aman diabaikan.


### Langkah 4. Autologin untuk sesi Live

> Ditulis oleh: **Farid Wadipraja**

Cek username sesi live:

```bash
grep USERNAME /etc/casper.conf
```

Buat dua berkas konfigurasi LightDM. Ganti `ubuntu` pada `autologin-user` kalau hasil `grep` berbeda.

```bash
mkdir -p /etc/lightdm/lightdm.conf.d
cat << 'EOF' > /etc/lightdm/lightdm.conf.d/50-xfce-default.conf
[Seat:*]
user-session=xfce
greeter-session=lightdm-gtk-greeter
EOF
```

```bash
cat << 'EOF' > /etc/lightdm/lightdm.conf.d/50-live-autologin.conf
[Seat:*]
autologin-guest=false
autologin-user=ubuntu
autologin-user-timeout=0
autologin-session=xfce
EOF
```

### Langkah 5. Wallpaper desktop dan layar login

> Ditulis oleh: **Mutmainnah**

```bash
mkdir -p /usr/share/backgrounds/distro-custom
cd /usr/share/backgrounds/distro-custom
```

Drag-and-drop `wallpaper-distro.png` ke jendela terminal Cubic, klik **Copy** di pojok kanan atas, lalu cek dengan `ls`. Atur izin:

```bash
chmod 755 /usr/share/backgrounds/distro-custom
chmod 644 /usr/share/backgrounds/distro-custom/wallpaper-distro.png
```

Wallpaper default untuk semua pengguna baru:

```bash
mkdir -p /etc/skel/.config/xfce4/xfconf/xfce-perchannel-xml
cat << 'EOF' > /etc/skel/.config/xfce4/xfconf/xfce-perchannel-xml/xfce4-desktop.xml
<?xml version="1.0" encoding="UTF-8"?>
<channel name="xfce4-desktop" version="1.0">
 <property name="backdrop" type="empty">
 <property name="screen0" type="empty">
 <property name="monitorVirtual1" type="empty">
 <property name="workspace0" type="empty">
 <property name="last-image" type="string" value="/usr/share/backgrounds/distro-custom/wallpaper-distro.png"/>
 <property name="image-style" type="int" value="5"/>
 </property>
 </property>
 <property name="monitor0" type="empty">
 <property name="workspace0" type="empty">
 <property name="last-image" type="string" value="/usr/share/backgrounds/distro-custom/wallpaper-distro.png"/>
 <property name="image-style" type="int" value="5"/>
 </property>
 </property>
 </property>
 </property>
</channel>
EOF
```

Wallpaper layar login:

```bash
cat << 'EOF' > /etc/lightdm/lightdm-gtk-greeter.conf
[greeter]
background=/usr/share/backgrounds/distro-custom/wallpaper-distro.png
theme-name=Greybird
icon-theme-name=elementary-xfce-dark
EOF
```

### Langkah 6. Boot splash Plymouth

> Ditulis oleh: **Anugrah Aprilia**

```bash
apt install -y plymouth plymouth-themes linux-image-generic linux-headers-generic
mkdir -p /usr/share/plymouth/themes/distro-splash
cd /usr/share/plymouth/themes/distro-splash
```

Drag-and-drop `logo-distro.png` ke terminal Cubic, klik **Copy**, cek dengan `ls`. Buat berkas tema:

```bash
cat << 'EOF' > /usr/share/plymouth/themes/distro-splash/distro-splash.plymouth
[Plymouth Theme]
Name=Distro Custom Splash
Description=Splash screen kustom tugas proyek Sistem Operasi
ModuleName=script

[script]
ImageDir=/usr/share/plymouth/themes/distro-splash
ScriptFile=/usr/share/plymouth/themes/distro-splash/distro-splash.script
EOF
```

```bash
cat << 'EOF' > /usr/share/plymouth/themes/distro-splash/distro-splash.script
Window.SetBackgroundTopColor(0.08, 0.10, 0.14);
Window.SetBackgroundBottomColor(0.05, 0.06, 0.09);

logo.image = Image("logo-distro.png");
logo.sprite = Sprite(logo.image);
logo.sprite.SetX(Window.GetWidth() / 2 - logo.image.GetWidth() / 2);
logo.sprite.SetY(Window.GetHeight() / 2 - logo.image.GetHeight() / 2);
logo.sprite.SetOpacity(1);
EOF
```

Aktifkan tema dan bangun ulang initramfs:

```bash
update-alternatives --install /usr/share/plymouth/themes/default.plymouth default.plymouth /usr/share/plymouth/themes/distro-splash/distro-splash.plymouth 200
update-alternatives --set default.plymouth /usr/share/plymouth/themes/distro-splash/distro-splash.plymouth
update-initramfs -u -k all
update-alternatives --display default.plymouth
```

Output terakhir harus menunjuk ke `distro-splash.plymouth`.

### Langkah 7. Paket, branding, bahasa, dan skrip login pertama

> Ditulis oleh: **Titin Safitri**

Pasang 10 paket:

```bash
apt install -y htop smartmontools testdisk gparted memtester iotop nmap ncdu lshw gddrescue
```

Ganti nama distro (jangan ubah `ID_LIKE` dan `VERSION_CODENAME`):

```bash
sed -i 's/^PRETTY_NAME=.*/PRETTY_NAME="MedicOS"/' /etc/os-release
sed -i 's/^NAME=.*/NAME="MedicOS"/' /etc/os-release
sed -i 's/^DISTRIB_DESCRIPTION=.*/DISTRIB_DESCRIPTION="MedicOS"/' /etc/lsb-release
cat /etc/os-release
```

Zona waktu dan locale:

```bash
ln -sf /usr/share/zoneinfo/Asia/Makassar /etc/localtime
echo "Asia/Makassar" > /etc/timezone
locale-gen en_US.UTF-8 id_ID.UTF-8
update-locale LANG=en_US.UTF-8
```

Skrip first-login (berjalan sekali per pengguna):

```bash
mkdir -p /usr/local/bin /etc/skel/.config/autostart
cat << 'EOF' > /usr/local/bin/first-login.sh
#!/bin/bash
FLAG="$HOME/.first_login_done"
if [ ! -f "$FLAG" ]; then
  xfce4-terminal --hold -e "bash -c 'echo Selamat datang di MedicOS!; uname -a; echo Konfigurasi awal berhasil dijalankan.'"
  touch "$FLAG"
fi
EOF
chmod +x /usr/local/bin/first-login.sh
```

```bash
cat << 'EOF' > /etc/skel/.config/autostart/first-login.desktop
[Desktop Entry]
Type=Application
Name=First Login Setup
Exec=/usr/local/bin/first-login.sh
X-GNOME-Autostart-enabled=true
EOF
```

Bersihkan cache:

```bash
apt clean
rm -rf /tmp/* /var/lib/apt/lists/*
```


### Langkah 8. Atur Cubic dan generate ISO

> Ditulis oleh: **Marliza Binti Mingkas**

1. Klik **Next** untuk keluar dari chroot. Di halaman Packages biarkan default.
2. Tab **Kernel**: pilih `5.15.0-204` (`vmlinuz-5.15.0-204-generic` dan `initrd.img-5.15.0-204-generic`). Jangan pilih kernel bawaan `6.8.0-40`, karena initrd bawaan tidak memuat tema Plymouth.
3. Tab Preseed dan Boot: biarkan default.
4. Pilih kompresi (**gzip** lebih cepat, **xz** lebih kecil), klik **Generate**, tunggu sampai selesai.

## 6. Pengujian

> Ditulis oleh: **Muhammad Ali R**

1. Buat VM baru di VirtualBox: RAM 2 sampai 4 GB, 2 CPU, disk 25 GB, Video Memory 64 sampai 128 MB, Graphics Controller VMSVGA.
2. Pasang ISO hasil Cubic di Optical Drive, lalu jalankan VM.
3. Cek mode Live: splash Plymouth menampilkan logo, masuk desktop XFCE tanpa layar login, wallpaper tampil, jendela first-login muncul.
4. Instal ke disk lewat ikon **Install**, restart dari disk, lalu cek splash, layar login dengan wallpaper, login berhasil, dan 10 paket bisa dijalankan.
5. Verifikasi tambahan di terminal sistem terinstal:

```bash
cat /etc/os-release
timedatectl
locale
cat /usr/local/bin/first-login.sh
```

## 7. Troubleshooting

> Ditulis oleh: **Salman Alfarizy Syahrir**

| Masalah | Penyebab | Solusi |
|---|---|---|
| `Permission denied` dan "are you root?" saat `apt install` | Perintah diketik di terminal host, bukan terminal Cubic | Jalankan di terminal `root@cubic:~#` |
| `Is a directory` saat menulis `xfce4-desktop.xml` | Folder dengan nama berkas itu terbuat salah | `rm -rf` folder tersebut, `mkdir -p` folder induk, tulis ulang berkas dengan `cat` |
| `ERROR couldn't connect to zsys daemon` | Layanan `zsysd` tidak aktif di chroot | Aman diabaikan |
| `cryptsetup ... /dev/sda3` | Peringatan normal di chroot | Aman diabaikan |
| `/etc/X11/default-display-manager` tetap `gdm3` | Debconf belum diarahkan ke LightDM | Ulangi perintah `debconf-set-selections` di langkah 3 |
| Live USB tertahan di layar login | Autologin belum dikonfigurasi atau `autologin-user` tidak sama dengan `USERNAME` di `/etc/casper.conf` | Cek dua berkas di langkah 4 |
| Layar login hitam polos | Path atau izin wallpaper salah | `chmod 755` folder dan `chmod 644` berkas, cek path di `lightdm-gtk-greeter.conf` |
| Splash Plymouth tidak muncul | Tab Kernel memilih kernel original (6.8.0-40) | Pilih kernel 5.15.0-204 lalu generate ulang |
| `error: invalid magic number` saat boot ISO | [isi penyebab dan solusi yang berhasil] | [isi] |
| `PRETTY_NAME` kembali menjadi teks Ubuntu | Opsi "Update the release description" tercentang di Cubic | Hilangkan centang opsi tersebut lalu generate ulang |

## 8. Struktur Repositori

```text
.
├── README.md
└── tahap1/
    ├── packages.md
    ├── assets/
    │   ├── logo-distro.png
    │   └── wallpaper-distro.png
    ├── config/
    │   ├── lightdm/
    │   │   ├── 50-xfce-default.conf
    │   │   ├── 50-live-autologin.conf
    │   │   └── lightdm-gtk-greeter.conf
    │   └── plymouth/
    │       ├── distro-splash.plymouth
    │       └── distro-splash.script
    ├── scripts/
    │   └── first-login.sh
    └── screenshots/
```

## 9. Kontribusi Anggota

Setiap anggota mengunggah berkas dan menulis bagian README yang tertera di bawah dari akun GitHub masing-masing.

| Anggota | Berkas di repositori | Bagian README |
|---|---|---|
| Fharhan Sumardi Saputra | `README.md` (kerangka) | 1. Identitas, 2. Ringkasan, Langkah 1 |
| Nur Hadelya Mustari | `tahap1/assets/logo-distro.png` dan `wallpaper-distro.png` | 3. Spesifikasi Bahan dan Lingkungan |
| Meilda Dwi Indriyanti | `tahap1/scripts/setup-xfce.sh` | Langkah 2 dan Langkah 3 |
| Farid Wadipraja | `tahap1/config/lightdm/50-xfce-default.conf` dan `50-live-autologin.conf` | Langkah 4 |
| Mutmainnah | `tahap1/config/lightdm/lightdm-gtk-greeter.conf` | Langkah 5 |
| Anugrah Aprilia | `tahap1/config/plymouth/distro-splash.plymouth` dan `distro-splash.script` | Langkah 6 |
| Titin Safitri | `tahap1/scripts/first-login.sh` | Langkah 7 |
| Marliza Binti Mingkas | `tahap1/screenshots/` (proses build di Cubic) | Langkah 8 |
| Muhammad Ali R | `tahap1/screenshots/` (instalasi, boot dari disk, login) | 6. Pengujian |
| Salman Alfarizy Syahrir | `tahap1/packages.md` | 4. Paket yang Dipasang, 7. Troubleshooting |

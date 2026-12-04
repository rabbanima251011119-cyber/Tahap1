# Paket MedicOS

## Paket yang dipasang (10 paket)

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

Perintah instalasi (di terminal virtual Cubic):

```bash
apt install -y htop smartmontools testdisk gparted memtester iotop nmap ncdu lshw gddrescue
```

## Paket yang dihapus

| Paket | Alasan dihapus |
|---|---|
| ubuntu-desktop, gnome-shell, gdm3 | Diganti XFCE dan LightDM yang lebih ringan |
| libreoffice* | Aplikasi perkantoran tidak relevan dengan distro diagnostik |
| rhythmbox*, thunderbird* | Aplikasi multimedia dan email tidak dibutuhkan |
| aisleriot, gnome-mahjongg, gnome-mines, gnome-sudoku | Permainan tidak berkaitan dengan fungsi distro |

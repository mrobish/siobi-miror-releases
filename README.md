# siobi miror

Klien VNC untuk tablet Android: menampilkan dan mengendalikan layar laptop
Windows dan Linux lewat jaringan lokal atau Tailscale.

**mrobis Studio** - since 2023

## Unduh aplikasi tablet

Unduh APK resmi dari halaman
[Releases](https://github.com/mrobish/siobi-miror-releases/releases).
Pasang APK di tablet Android, lalu tambahkan host laptop yang menjalankan
server VNC.

## Pasang server di Windows

Cara tercepat: buka PowerShell di komputer Windows, salin perintah ini,
tempel, lalu tekan Enter.

```powershell
irm https://raw.githubusercontent.com/mrobish/siobi-miror-releases/main/windows/pasang-siobi-miror-windows.ps1 -OutFile pasang-siobi-miror-windows.ps1; irm https://raw.githubusercontent.com/mrobish/siobi-miror-releases/main/windows/pasang-siobi-miror-windows.bat -OutFile pasang-siobi-miror-windows.bat; .\pasang-siobi-miror-windows.bat
```

Installer akan:

1. Meminta hak administrator.
2. Meminta kata sandi VNC 6-8 karakter.
3. Mengunduh TightVNC resmi, memeriksa tanda tangan digitalnya, lalu
   memasangnya sebagai layanan latar yang menyala otomatis.
4. Membuka port 5900 hanya untuk jaringan lokal dan Tailscale.
5. Menawarkan memasang dan mengaktifkan Tailscale. Tekan Enter untuk ya,
   lalu login akun Tailscale di browser yang terbuka.

Di akhir, installer menampilkan alamat komputer ini. Masukkan alamat itu
ke aplikasi siobi miror di tablet, port 5900, dengan kata sandi yang dibuat
saat pemasangan. Alamat Tailscale (awalan 100.) bisa dipakai dari jaringan
mana pun, termasuk lewat hotspot HP.

Berkas installer juga bisa diunduh manual dari folder
[windows](windows/): `pasang-siobi-miror-windows.bat` dan
`pasang-siobi-miror-windows.ps1`. Simpan keduanya di folder yang sama,
lalu klik dua kali berkas `.bat`.

Catatan: berkas skrip yang menempel sebagai aset di rilis lama bisa
tertinggal dari versi terbaru. Untuk installer Windows, selalu ambil dari
folder `windows` atau perintah salin-tempel di atas.

Menjalankan installer lagi di komputer yang sudah terpasang aman:
TightVNC dipasang ulang, kata sandi diganti, aturan firewall dibuat ulang.

## Cek pemasangan Tailscale yang macet

Kalau installer berhenti lama di tulisan "Memasang Tailscale...", jangan
tutup jendelanya. Buka PowerShell baru sebagai administrator, salin
perintah ini, tempel, lalu tekan Enter.

```powershell
Test-Path 'C:\Program Files\Tailscale\tailscale.exe'; Get-Service Tailscale -ErrorAction SilentlyContinue; Get-Process msiexec -ErrorAction SilentlyContinue | Select-Object Id,CPU,StartTime
```

Kalau hasil cek menunjukkan `True` tetapi proses `msiexec` sudah berjalan
lebih dari 10 menit, pemasangan diam-diamnya macet. Hentikan proses itu
lalu unduh ulang installer Tailscale resmi dan jalankan dengan tampilan
biasa, selesaikan pemasangannya, kemudian login:

```powershell
Get-Process msiexec -ErrorAction SilentlyContinue | Stop-Process -Force; Invoke-WebRequest 'https://pkgs.tailscale.com/stable/tailscale-setup-latest-amd64.msi' -OutFile "$env:USERPROFILE\Downloads\tailscale-setup.msi" -UseBasicParsing; Start-Process "$env:USERPROFILE\Downloads\tailscale-setup.msi" -Wait; & 'C:\Program Files\Tailscale\tailscale.exe' up; & 'C:\Program Files\Tailscale\tailscale.exe' ip -4
```

Kalau unduhan di PowerShell berhenti tidak bergerak lebih dari 3 menit,
tekan Ctrl+C untuk membatalkannya, lalu unduh installer Tailscale lewat
browser dari tautan resmi ini dan jalankan berkasnya:

<https://pkgs.tailscale.com/stable/tailscale-setup-latest-amd64.msi>

Sesudah pemasangan selesai, login dan tampilkan alamat Tailscale:

```powershell
& 'C:\Program Files\Tailscale\tailscale.exe' up; & 'C:\Program Files\Tailscale\tailscale.exe' ip -4
```

## Hapus bersih server Windows

Buka PowerShell sebagai administrator, salin perintah ini, tempel, lalu
tekan Enter. Perintah ini menghapus TightVNC beserta layanannya dan aturan
firewall siobi miror.

```powershell
$app = Get-ItemProperty 'HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*','HKLM:\Software\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*' -ErrorAction SilentlyContinue | Where-Object { $_.DisplayName -like 'TightVNC*' } | Select-Object -First 1; if ($app) { Start-Process msiexec.exe -ArgumentList @('/x', $app.PSChildName, '/quiet', '/norestart') -Wait }; Get-NetFirewallRule -DisplayName 'siobi miror VNC' -ErrorAction SilentlyContinue | Remove-NetFirewallRule; if (Get-Service tvnserver -ErrorAction SilentlyContinue) { 'Layanan tvnserver masih ada, coba restart komputer.' } else { 'Bersih. Server siobi miror sudah terhapus.' }
```

Tailscale tidak ikut terhapus. Hapus Tailscale lewat
Settings > Apps > Installed apps bila memang tidak dipakai lagi.

## Server di Linux

Linux Wayland/Hyprland: wayvnc. Linux X11: x11vnc.

Gunakan hanya di jaringan lokal atau Tailscale. Jangan membuka port VNC
(5900) ke internet publik.

## Hak cipta

Hak Cipta © 2026 mrobis Studio (Muhamad Robi Shaeri).
Seluruh hak dilindungi undang-undang.

Repo ini hanya untuk menerbitkan rilis APK resmi. Kode sumber siobi miror
bersifat privat dan tidak diterbitkan di sini. Lihat [LICENSE](LICENSE)
untuk ketentuan pemakaian.

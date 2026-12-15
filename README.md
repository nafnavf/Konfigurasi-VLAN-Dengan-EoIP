# 🎈 Interkoneksi VLAN Lintas Lokasi Menggunakan Protokol EoIP over IPSec Berbasis MikroTik RouterOS.🎈

## 🎨Ringkasan
Proyek ini bertujuan menghubungkan dua jaringan LAN yang berada di gedung berbeda menggunakan MikroTik RouterOS dengan teknologi EoIP over IPSec.

Inti dari proyek ini adalah membuat jaringan VLAN di dua lokasi berbeda seolah-olah berada dalam satu jaringan lokal (Layer 2), tetapi komunikasi antarlokasinya tetap dilindungi enkripsi IPSec.

## 🎀Topologi
<img width="982" height="567" alt="image" src="https://github.com/user-attachments/assets/1149adc1-1af7-4d6b-b5e9-291fe76fed57" />


## 🥊Media dan Konfigurasi Yang Akan Digunakan
* GNS3VM
* GNS3
* WinBox
* EoIP
* InterVlan

## 🗿Cara Menguji
1. Buka PC dan Verifikasi:
    * Tetapkan IP secara static
    * Ping ke sesama Vlan berhasil
2. Buka Router lalu verifikasi:
    * Lihat flag konfigurasi di Interfaces>EoIP Tunnel
    * Ping ke router tetangga

  ## 🧶Catatan Konfigurasi
  | Perangkat | Fitur Utama |
  |-----------|--------------|
  | Router | Terhubung ke internet dan EoIP Tunnel |
  | IP PC | 192.168.10.1/29 (Vlan Cetho), 192.168.20.1/29 (Vlan Sastra) |

  #

  💋Projek ini dibuat dan diuji oleh Nafisa Maulida Hasan dengan menggunakan WinBox<3

  #

  <img width="327" height="320" alt="image" src="https://github.com/user-attachments/assets/a78722e0-93c3-4208-80d3-eddd03d2c4cc" /> <img width="327" height="320" alt="image" src="https://github.com/user-attachments/assets/d8b7e8f7-2274-41a6-83e8-6945346ffa2b" />


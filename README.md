<div align="center">
  <img src="media/brayclean.png" width="108" alt="Logo BrayClean">
  <h1>BrayClean</h1>
  <p>Atur ukuran dan kualitas video di Android sebelum membagikannya ke Status WhatsApp.</p>
  <p>
    <a href="https://github.com/brekay7/BrayClean/releases/latest"><img alt="Unduh APK terbaru" src="https://img.shields.io/badge/Unduh_APK-Rilis_terbaru-365DFF?style=for-the-badge&logo=android&logoColor=white"></a>
  </p>
  <p><strong>Android 10+</strong> &nbsp; · &nbsp; Pemrosesan di perangkat &nbsp; · &nbsp; Tanpa akun</p>
</div>

<p align="center">
  <img src="media/ekspor.webp" width="31%" alt="Kontrol resolusi, fps dan bitrate">
  &nbsp;
  <img src="media/upscale.webp" width="31%" alt="Pilihan Otomatis, CPU Cepat, dan CPU Detail untuk video 4K">
  &nbsp;
  <img src="media/status.webp" width="31%" alt="Empat preset untuk menguji kualitas Status">
</p>

## Mulai dalam tiga langkah

1. Buka [rilis terbaru](https://github.com/brekay7/BrayClean/releases/latest), pilih file **.apk** di bagian **Assets**, lalu instal di Android.
2. Ketuk **Pilih video**. Periksa resolusi, frame rate, dan bitrate sumber.
3. Pilih mode di bawah. Setelah ekspor, ketuk **Bagikan** dan pilih **Status saya** di WhatsApp.

| Mode | Kapan digunakan |
| --- | --- |
| **Asli** | Bagikan video tanpa konversi. Untuk MP4, kamu juga bisa menyimpan salinan asli. |
| **Ekspor → Manual** | Atur resolusi, frame rate, dan bitrate. Pantau estimasi ukuran file atau bisukan audio sebelum menyimpan. |
| **Ekspor → Upscale 4K** | Perbesar video ke 4K 60 fps dengan HEVC pada target 25 Mbps. Pilih Otomatis untuk memeriksa dukungan hardware HP. |
| **Uji Status** | Bandingkan empat preset AVC dan HEVC dengan sumber 1080p atau 4K 60 fps berasio 9∶16 atau 16∶9. |

**Hasil ekspor** tersimpan di `Movies/BrayClean`. Ketuk ikon riwayat di kanan atas untuk memutar atau membagikan kembali enam hasil terakhir.

## Upscale 4K

Pilih video SDR, lalu buka **Ekspor → Upscale 4K → Otomatis**. Lihat baris **Pemrosesan** untuk mengetahui cara yang dipilih BrayClean.

| Pilihan | Cara kerja |
| --- | --- |
| **Otomatis** | Jika MP4 HEVC sudah 4K 60 fps dengan bitrate mendekati 25 Mbps dan audio tidak diubah, kamu bisa langsung membagikan file asli. Untuk konversi, BrayClean mencoba GPU dan encoder HEVC hardware yang sesuai. Jika tidak tersedia atau gagal memulai, aplikasi beralih ke CPU Cepat. |
| **CPU Cepat** | Mempersingkat waktu encoding dengan mengurangi pencarian detail. Sebagian detail halus bisa berkurang. |
| **CPU Detail** | Menggunakan profil CPU v0.8.0. Cocok untuk membandingkan kualitas saat waktu ekspor lebih longgar. |

Coba klip 3–5 detik dulu. Ekspor lewat CPU bisa lama dan membuat HP panas. Biarkan aplikasi terbuka hingga ekspor selesai.

- **Gambar** diperbesar ke 3840 × 2160 atau 2160 × 3840 dengan proporsi asli. Jika rasio berbeda, tepi hitam mengisi ruang kosong.
- **Gerakan** mengikuti sumber. Untuk video 30 fps, setiap frame diulang agar file berisi 60 fps. Upscale tidak memulihkan detail yang sudah hilang.
- **Ukuran** sekitar 31 MB per 10 detik video sebelum audio. Bitrate aktual bisa berbeda dari target 25 Mbps.

Kedua mode CPU memakai [Kvazaar 2.3.1](https://github.com/ultravideo/kvazaar/tree/v2.3.1) untuk encoding HEVC. Lisensi tersedia di menu **Upscale 4K**. Mode CPU memerlukan decoder yang bisa membaca video sumber sebagai YUV 8-bit.

## Kualitas video

Pilih 1080p 60 fps untuk video sumber Full HD dengan gerakan cepat. Jika file terlalu besar, turunkan bitrate sambil memeriksa perkiraan ukuran. Ekspor mendukung video SDR dengan audio AAC atau tanpa suara.

Mode manual **4K 120 fps** memerlukan video sumber yang sesuai dan encoder HEVC hardware yang mendukungnya. Pilih **Asli** jika perangkat tidak bisa melakukan encoding pada pengaturan tersebut.

> WhatsApp bisa mengompres ulang video. Resolusi dan frame rate ekspor tidak menjamin kualitas yang sama setelah video menjadi Status.

## Pembaruan dan privasi

BrayClean memproses video di HP. Pemeriksaan pembaruan menghubungi GitHub tanpa mengirim video. Ketuk nomor versi untuk memeriksa secara manual. Sejak v0.6.0, aplikasi juga memeriksa pembaruan saat dibuka jika sudah enam jam sejak pemeriksaan terakhir yang berhasil.

Jika kamu memilih **Unduh**, BrayClean memeriksa SHA-256, nama paket, versi, dan sertifikat APK. Android meminta persetujuan sebelum memasang pembaruan.

[Lihat semua rilis](https://github.com/brekay7/BrayClean/releases) · [Laporkan masalah](https://github.com/brekay7/BrayClean/issues/new)

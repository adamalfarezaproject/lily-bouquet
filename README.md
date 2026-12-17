# Buket Bunga Lili — Vercel

Website ini menggunakan video MP4 hasil render dari source Pygame. Vercel akan meng-host halaman dan file video sebagai aset statis; Pygame tidak dijalankan di Vercel.

## 1. Siapkan Python di Windows

Pastikan Python 3.10 atau lebih baru sudah terpasang. Buka terminal di folder proyek ini, lalu jalankan:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
py -m pip install -r requirements.txt
```

Jika PowerShell memblokir aktivasi environment, jalankan perintah instalasi tanpa aktivasi:

```powershell
py -m pip install -r requirements.txt
```

## 2. Render animasi ke MP4

Dari folder utama proyek, jalankan:

```powershell
py scripts/lily_bouquet.py --export social --scale 0.6667
```

Perintah tersebut membuat video sekitar 15 detik dengan resolusi 9:16. File harus muncul di:

```text
video/lily_bouquet.mp4
```

Pastikan file MP4 itu ada sebelum lanjut. Jangan unggah file `.part.mp4`.

## 3. Tes website secara lokal

Buka `index.html` di browser, atau jalankan server lokal sederhana:

```powershell
py -m http.server 5500
```

Lalu buka `http://localhost:5500`.

## 4. Deploy ke Vercel

1. Buat repository GitHub baru.
2. Ekstrak folder proyek ini, lalu upload seluruh isi folder ke repository.
3. Pastikan `video/lily_bouquet.mp4` ikut terunggah.
4. Masuk ke Vercel dan pilih **Add New → Project**.
5. Import repository GitHub tersebut.
6. Pilih **Other** sebagai Framework Preset.
7. Biarkan Build Command dan Output Directory pada pengaturan default/kosong jika Vercel mendeteksi situs statis.
8. Klik **Deploy**.

Setelah deployment selesai, Vercel memberikan URL publik.

## Catatan penting

- Source Pygame asli tetap disimpan di `scripts/lily_bouquet.py`.
- Vercel tidak menjalankan jendela Pygame atau proses render Python yang terus hidup. Animasi dirender menjadi MP4 lebih dahulu, kemudian MP4 diputar di browser.
- Video memakai autoplay muted agar bisa autoplay di kebanyakan browser. Pengunjung dapat mengaktifkan suara jika nanti audio ditambahkan.
- Jika video terlalu besar untuk batas ukuran aset Vercel, kecilkan nilai `--scale` menjadi `0.5`.

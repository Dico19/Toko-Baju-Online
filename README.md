# Toko Baju Online

## a. Nama Aplikasi
**Toko Baju Online**

Aplikasi e-commerce sederhana untuk penjualan pakaian berbasis Flutter.

---

## b. Identitas

- *Nama*  : Putri Leonita
- *NIM*   : 14022300037
- *Kelas* : 5B-INF
- *Mata Kuliah* : Pemrograman Mobile
- *Dosen Pengampu* : Faisal Akhmad S.Kom., M.Kom.
- *Prodi* : Sistem Informasi
- *Fakultas* : Ilmu Komputer
- *UNIVERSITAS BINA BANGSA SERANG*

---

## c. Deskripsi Singkat
Toko Baju Online adalah aplikasi mobile yang menampilkan katalog produk pakaian (kaos, kemeja, dress, hoodie) dengan fitur keranjang belanja dan checkout sederhana.  
Aplikasi ini juga sudah mendukung **mode gelap (dark mode)** dan navigasi yang nyaman menggunakan **bottom navigation bar kustom** serta **navigation drawer** di sisi kiri.

---

## d. Fitur

- **Beranda**
  - Banner promo sederhana.
  - Grid produk dengan gambar, nama, kategori, dan harga.
  - Tombol *Tambah* untuk memasukkan produk ke keranjang.
  - Badge jumlah item pada ikon keranjang di AppBar.

- **Bottom Navigation**
  - Tombol tengah melayang untuk **Beranda**.
  - Tab lain: **Kategori**, **Promo**, **Favorit**, dan **Akun**.

- **Kategori**
  - Daftar kategori produk (Pria, Wanita, Unisex, dll).

- **Promo**
  - Daftar promo / penawaran yang sedang berjalan (dummy).

- **Favorit**
  - Placeholder halaman produk favorit (bisa dikembangkan lebih lanjut).

- **Akun**
  - Menampilkan informasi akun sederhana.
  - Foto profil yang diambil dari `assets/profile.jpeg`.
  - Menu: Alamat Pengiriman, Ubah Password, Notifikasi.

- **Drawer (Menu Samping)**
  - Riwayat Pesanan (dummy).
  - Pengaturan (toggle mode gelap / terang).
  - Pusat Bantuan.
  - Tentang Aplikasi.
  - Keluar (dummy).

- **Keranjang Belanja**
  - Menampilkan daftar item yang sudah ditambahkan.
  - Bisa menambah/mengurangi jumlah item.
  - Menghapus item tertentu.
  - Menampilkan total harga.
  - Tombol *Checkout*.

- **Checkout**
  - Form data penerima: nama, alamat, nomor telepon.
  - Pilihan metode pembayaran (Transfer Bank, COD, E-Wallet).
  - Ringkasan pesanan.
  - Dialog konfirmasi setelah pesanan dikirim.

- **Dark Mode**
  - Pengaturan mode gelap/terang di halaman Pengaturan.
  - Seluruh tampilan mengikuti tema yang dipilih.

---

## e. Cara Menjalankan

1. **Clone repository**

   ```bash
   git clone https://github.com/<username>/<nama-repo>.git
   cd <nama-repo>

2. **Pastikan Flutter sudah terpasang** 
   Cek versi:
   - flutter --version

3. **Install dependencies**
   - flutter pub get

4. **Jalankan aplikasi**
   - Jalankan emulator / hubungkan device Android.
   - Lalu: flutter run

---

## f. Screenshot Halaman Utama
![Home](screenshots/home.png)
![Kategori](screenshots/kategori.png)
![Favorit](screenshots/favorit.png)
![Keranjang](screenshots/keranjang.png)
![Help](screenshots/help.png)
![About](screenshots/about.png)
![Klik](screenshots/klik.png)
![Profile](screenshots/profile.png)
![Promo](screenshots/promo.png)
![Settings](screenshots/settings.png)
![Riwayat](screenshots/riwayat.png)
![Navbar](screenshots/navbar.png)

---

## g. Commit Message
   - feat: buat tampilan homepage, bottom navigation, dan dark mode

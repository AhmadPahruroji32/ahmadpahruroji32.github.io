# 🌙 Manajemen Keuangan Ramadhan

Aplikasi web modern dan responsif untuk mengelola keuangan bersama selama bulan Ramadhan.

## 📋 Fitur Utama

### 1. **Dashboard**
- Menampilkan total saldo semua anggota
- Jumlah anggota aktif
- Pengurangan saldo hari ini
- Hari ke berapa di Ramadhan
- List saldo anggota dengan tindakan cepat

### 2. **Manajemen Anggota**
- ✅ **Tambah Anggota**: Tambahkan anggota baru dengan saldo awal
- ✅ **Edit Anggota**: Ubah nama atau saldo anggota
- ✅ **Hapus Anggota**: Menghapus anggota dari sistem
- ✅ **Detail Anggota**: Lihat detail lengkap dan riwayat transaksi anggota
- ✅ **Top Up**: Tambah saldo anggota kapan saja

### 3. **Sistem Pengurangan Saldo**
- **Buka Puasa**: -Rp 3.000 per orang
- **Sahur**: -Rp 3.000 per orang  
- **Keduanya**: -Rp 6.000 per orang
- Sistem otomatis untuk semua anggota atau terpilih
- Validasi saldo tidak cukup

### 4. **Jadwal Masak**
- ✅ **Tambah Jadwal**: Buat grup/jadwal masak untuk hari tertentu
- ✅ **Edit Jadwal**: Ubah detail jadwal masak
- ✅ **Hapus Jadwal**: Menghapus jadwal masak
- Tampilan kartu yang menarik dengan info hari Ramadhan
- Deskripsi lengkap untuk setiap jadwal

### 5. **Rekap Riwayat Transaksi**
- Lihat semua transaksi dari hari 1-30 Ramadhan
- Filter berdasarkan anggota
- Total transaksi dan total pengurangan
- ✅ **Export CSV**: Unduh rekap dalam format CSV
- ✅ **Hapus Riwayat**: Hapus semua riwayat transaksi

## 🚀 Cara Memulai

### 1. **Buka Aplikasi**
- Buka browser Anda
- Akses: `http://localhost/Menejemen_ramadhan/` (jika menggunakan Laragon)
- Atau buka file `index.html` langsung di browser

### 2. **Tambah Anggota Pertama**
- Klik tab "Anggota"
- Klik tombol "+ Tambah Anggota"
- Masukkan nama anggota
- Masukkan saldo awal (default Rp 100.000)
- Klik "Simpan"

### 3. **Mulai Mencatat Pengurangan**
- Pergi ke tab "Dashboard"
- Gunakan tombol tindakan cepat:
  - "Buka Puasa (-Rp 3.000)"
  - "Sahur (-Rp 3.000)"
  - "Buka + Sahur (-Rp 6.000)"
- Atau di setiap member klik "Tindakan" untuk tindakan individual

### 4. **Kelola Jadwal Masak**
- Klik tab "Jadwal Masak"
- Klik "+ Tambah Jadwal"
- Masukkan nama grup/jadwal
- Pilih hari ke Ramadhan (1-30)
- Tambahkan deskripsi
- Klik "Simpan"

### 5. **Lihat Riwayat**
- Klik tab "Riwayat"
- Filter berdasarkan anggota jika perlu
- Export data ke CSV dengan klik "📥 Export"

## 💾 Penyimpanan Data

Semua data disimpan secara lokal di browser menggunakan **localStorage**:
- Data anggota
- Data jadwal masak
- Riwayat transaksi
- Hari Ramadhan saat ini

Data tetap tersimpan meski browser ditutup. Untuk menghapus semua data, buka Developer Tools (F12) dan jalankan:
```javascript
localStorage.clear()
```

## 🎨 Desain & Interface

- **Modern & Responsif**: Bekerja sempurna di desktop, tablet, dan mobile
- **Tema Ungu-Pink**: Tema Ramadhan yang indah
- **Animasi Halus**: Transisi yang menarik
- **User Friendly**: Interface yang intuitif dan mudah digunakan
- **Dark Mode Ready**: Dapat disesuaikan dengan preferensi sistem

## 📊 Contoh Penggunaan

### Skenario 1: Grup Masak Harian
```
1. Tambah 3 anggota: Ali, Budi, Citra (saldo Rp 100.000 masing-masing)
2. Tambah jadwal masak untuk setiap hari
3. Setiap hari aplikasikan deducting untuk semua anggota
4. Lihat riwayat dan total pengurangan
```

### Skenario 2: Tracking Individual
```
1. Tambah anggota
2. Klik "Detail" untuk melihat riwayat individual
3. Top up jika saldo tidak cukup
4. Monitor saldo real-time
```

## ⚙️ Pengaturan

### Mengubah Jumlah Deducting
Buka `app.js` dan cari:
```javascript
this.deductionBuka = 3000;  // Ubah jumlah buka puasa
this.deductionSahur = 3000; // Ubah jumlah sahur
```

### Hari Ramadhan
Setiap kali membuka aplikasi, atur hari Ramadhan di dashboard atau langsung di localStorage.

## 🔍 Troubleshooting

### Data tidak tersimpan
- Pastikan localStorage browser tidak dinonaktifkan
- Cek apakah browser mendukung localStorage
- Clear cache dan coba lagi

### Aplikasi terlihat aneh
- Clear cache browser (Ctrl + Shift + Delete)
- Hard refresh (Ctrl + F5)
- Coba browser lain

### Tombol tidak berfungsi
- Buka Developer Console (F12)
- Lihat pesan error
- Refresh halaman

## 📱 Kompatibilitas

- ✅ Chrome/Chromium
- ✅ Firefox
- ✅ Safari
- ✅ Edge
- ✅ Mobile Browsers

## 🎯 Tips Penggunaan

1. **Backup Data**: Gunakan export CSV untuk backup
2. **Organisasi Grup**: Gunakan jadwal masak untuk mengorganisir grup
3. **Monitoring Real-time**: Cek dashboard berkala
4. **Reminder**: Set notification atau alarm untuk sahur/buka puasa
5. **Laporan**: Export tiap minggu untuk laporan

## 📝 Catatan

- Saldo tidak boleh negatif
- Aplikasi akan menolak deducting jika saldo tidak cukup
- Riwayat mencatat tanggal, jam, dan deskripsi setiap transaksi
- Hari Ramadhan dimulai dari hari ke-1 sampai 30

## 🤝 Support

Jika mengalami masalah atau punya saran:
1. Cek troubleshooting di atas
2. Clear data dan coba lagi
3. Gunakan browser yang berbeda

## 📄 License

Aplikasi ini dibuat untuk penggunaan personal/komunitas.

---

**Selamat menggunakan Manajemen Keuangan Ramadhan! 🌙**

Semoga ibadah dan kerjasama di bulan Ramadhan menjadi lebih mudah dan terorganisir.

Barakallahu fiikum! 🤲

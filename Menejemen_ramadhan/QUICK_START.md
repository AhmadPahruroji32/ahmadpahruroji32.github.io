# 🚀 PANDUAN CEPAT - Mulai Menggunakan Aplikasi

## Langkah 1: Buka Aplikasi
Buka browser dan akses:
```
http://localhost/Menejemen_ramadhan/
```

Atau jika menggunakan Laragon:
1. Buka Laragon
2. Klik "WWW" folder
3. Buka folder "Menejemen_ramadhan"
4. Klik file `index.html`

## Langkah 2: Tambah Anggota (Contoh Data)

Klik tab **"Anggota"** → Klik **"+ Tambah Anggota"**

Tambahkan 3 anggota:

### Anggota 1:
- Nama: **Ibu Umum**
- Saldo: **150000**
- Klik Simpan

### Anggota 2:
- Nama: **Bapak Sholeh**
- Saldo: **150000**
- Klik Simpan

### Anggota 3:
- Nama: **Adik Fauziah**
- Saldo: **100000**
- Klik Simpan

## Langkah 3: Coba Fitur Pengurangan

Klik tab **"Dashboard"**

### Test 1: Buka Puasa untuk Semua
- Klik tombol **"Buka Puasa (-Rp 3.000)"**
- Pilih semua anggota
- Klik **"Aplikasikan ke Semua"**
- Lihat saldo berkurang 3000 per anggota

### Test 2: Sahur Individual
- Pada salah satu anggota, klik **"Tindakan"**
- Klik **"Sahur (-Rp 3.000)"**
- Saldo berkurang 3000 lebih

### Test 3: Top Up Saldo
- Pada anggota yang saldo kurang, klik **"Tindakan"**
- Klik **"+ Top Up"**
- Masukkan jumlah (misal: 50000)
- Saldo akan bertambah

## Langkah 4: Kelola Jadwal Masak

Klik tab **"Jadwal Masak"** → Klik **"+ Tambah Jadwal"**

Tambahkan jadwal:

### Jadwal 1:
- Nama Grup: **Grup A - Ibu Umum & Adik Fauziah**
- Hari Ke: **1**
- Deskripsi: **Masak nasgor, kuah, sambal**
- Simpan

### Jadwal 2:
- Nama Grup: **Grup B - Bapak Sholeh**
- Hari Ke: **2**
- Deskripsi: **Masak nasi kuning, ayam goreng**
- Simpan

## Langkah 5: Lihat Riwayat & Export

Klik tab **"Riwayat"**

### Lihat Rekap:
- Total Transaksi: akan menampilkan jumlah
- Total Dikurangi: akan menampilkan total pengurangan

### Filter Berdasarkan Anggota:
- Pilih anggota di dropdown
- Hanya transaksi anggota itu yang ditampilkan

### Export Data:
- Klik **"📥 Export"**
- File CSV akan diunduh otomatis
- Dapat dibuka di Excel

## 🎮 Fitur Lanjutan

### Edit Anggota
1. Klik tab "Anggota"
2. Di kartu member, klik **"✏️ Edit"**
3. Ubah nama atau saldo
4. Klik konfirmasi

### Lihat Detail Individual
1. Klik tab "Anggota"
2. Di kartu member, klik **"👁️ Detail"**
3. Lihat riwayat transaksi lengkap
4. Lihat total yang telah dikurangi

### Hapus Data
1. Di kartu member/jadwal, klik tombol **"🗑️ Hapus"**
2. Konfirmasi penghapusan
3. Data akan dihapus

### Clear Semua Riwayat
1. Klik tab "Riwayat"
2. Klik **"🗑️ Hapus Semua"**
3. Konfirmasi (TIDAK DAPAT DIBATALKAN!)

## ✅ Checklist Fitur

- [ ] Tambah anggota minimal 3
- [ ] Test pengurangan buka puasa
- [ ] Test pengurangan sahur
- [ ] Test top up saldo
- [ ] Tambah jadwal masak minimal 3
- [ ] Export riwayat ke CSV
- [ ] Edit salah satu anggota
- [ ] Lihat detail anggota
- [ ] Test filter riwayat

## 💡 Tips Penggunaan

### Tindakan Cepat di Dashboard
```
Buka Puasa (-Rp 3.000)   → Kurangi untuk buka puasa semua anggota
Sahur (-Rp 3.000)        → Kurangi untuk sahur semua anggota
Buka + Sahur (-Rp 6.000) → Kurangi keduanya untuk semua anggota
```

### Tindakan Individual
```
Klik "Tindakan" pada setiap member untuk:
- Buka Puasa individual
- Sahur individual
- Keduanya
- Top Up tambahan
```

### Riwayat Terperinci
```
Setiap transaksi mencatat:
- Tanggal dan jam
- Hari ke berapa di Ramadhan
- Nama anggota
- Tipe transaksi (Buka/Sahur/Top Up)
- Nominal
```

## 🔄 Data Tersimpan Otomatis

Semua data disimpan otomatis di browser Anda:
- Anggota
- Jadwal Masak
- Riwayat Transaksi
- Hari Ramadhan

**Data tetap ada meski browser ditutup!**

## ⚠️ PENTING

1. **Jangan Clear Browser Data** - Akan menghapus semua data aplikasi
2. **Backup Penting** - Gunakan Export CSV untuk backup berkala
3. **Check Saldo** - Pastikan cukup sebelum deducting
4. **Saldo Negatif** - Aplikasi akan tolak jika saldo tidak cukup

## 🆘 Jika Ada Masalah

### Aplikasi Tidak Muncul
- Refresh halaman (F5 atau Ctrl+R)
- Hard refresh (Ctrl+Shift+R atau Ctrl+F5)
- Coba browser lain

### Data Hilang
- Cek apakah localStorage aktif
- Jangan clear browser data/cache
- Jika sudah hilang, buat ulang dari awal

### Tombol Tidak Responsif
- Buka console (F12)
- Lihat error message
- Refresh halaman

---

**Selamat berkerjasama di bulan Ramadhan yang mulia! 🌙🤲**

Jika ada pertanyaan, baca file **README.md** untuk dokumentasi lengkap.

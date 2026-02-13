# 🍽️ Update Fitur Jadwal Masak

## Versi Terbaru

Fitur jadwal masak telah diperbarui dengan kemampuan berikut:

### ✨ Fitur Baru

1. **Anggota Grup (Max 3 Orang)**
   - Saat membuat jadwal, pilih anggota yang akan memasak
   - Maksimal 3 anggota per grup
   - Nama-nama anggota akan ditampilkan di card jadwal

2. **Edit Jadwal Lengkap**
   - Buka modal edit dengan tombol ✏️ Edit
   - Ubah nama grup, hari Ramadhan, dan anggota grup
   - Form yang lebih intuitif dengan checkbox

3. **Tampilan Anggota**
   - Card jadwal sekarang menampilkan daftar anggota grup
   - Memudahkan melihat siapa yang bertugas masak di hari itu

## 📋 Cara Menggunakan

### Tambah Jadwal Masak:

1. Klik tab **"Jadwal Masak"**
2. Klik **"+ Tambah Jadwal"**
3. Isi **Nama Grup** (contoh: "Grup A - Nasi")
4. Pilih **Hari Ke** Ramadhan (1-30)
5. **Pilih Anggota** (checkbox):
   - ✓ Centang 1-3 anggota yang akan masak
   - Minimal 1, maksimal 3 anggota
6. Isi **Deskripsi** (menu yang akan dibuat)
7. Klik **Simpan**

### Edit Jadwal Masak:

1. Di card jadwal, klik **✏️ Edit**
2. Modal edit akan terbuka
3. Ubah informasi yang diperlukan
4. Update anggota dengan checkbox
5. Ubah hari Ramadhan kapan saja
6. Klik **Simpan**

### Hapus Jadwal Masak:

1. Di card jadwal, klik **🗑️ Hapus**
2. Konfirmasi penghapusan
3. Jadwal akan dihapus

## 📝 Contoh Data

### Jadwal Hari 1:
- **Nama:** Grup A - Masak Utama
- **Hari Ke:** 1
- **Anggota:** Ibu Umum, Bapak Sholeh, Adik Fauziah
- **Deskripsi:** Nasi goreng, kuah, sambal

### Jadwal Hari 2:
- **Nama:** Grup B - Hidangan Pelengkap
- **Hari Ke:** 2
- **Anggota:** Kak Muslim, Mbak Siti
- **Deskripsi:** Ayam goreng, tempe, tahu

## 🎯 Tips

1. **Pembagian Grup**
   - Bagi anggota menjadi beberapa grup
   - Setiap grup bertanggung jawab di hari tertentu
   - Maksimal 3 orang per grup untuk efisiensi

2. **Rotasi Jadwal**
   - Buat jadwal untuk semua 30 hari Ramadhan
   - Rotasi anggota setiap beberapa hari
   - Atur ulang dengan fitur edit

3. **Koordinasi**
   - Deskripsi jelas tentang menu apa saja
   - Koordinasikan dengan anggota grup
   - Update jadwal jika ada perubahan

## ✅ Fitur Lengkap Jadwal Masak

- ✓ CRUD (Create, Read, Update, Delete)
- ✓ Pemilihan anggota dengan checkbox
- ✓ Batasan maksimal 3 anggota per grup
- ✓ Edit hari Ramadhan kapan saja
- ✓ Tampilan kartu yang menarik
- ✓ Daftar anggota di card jadwal
- ✓ Validasi input

## 🔧 Developer Notes

### Struktur Data Jadwal:
```javascript
{
    id: 12345,
    name: "Grup A - Masak Utama",
    day: 1,
    description: "Nasi goreng, kuah, sambal",
    memberIds: [1, 2, 3],  // ID anggota
    createdAt: "2024-02-27T..."
}
```

### Fungsi Penting:
- `addSchedule(name, day, description, memberIds)` - Tambah jadwal
- `updateSchedule(id, name, day, description, memberIds)` - Update jadwal
- `deleteSchedule(id)` - Hapus jadwal
- `renderSchedules()` - Render semua jadwal
- `showEditScheduleModal(scheduleId)` - Buka modal edit

---

**Nikmati fitur jadwal masak yang lebih baik!** 🎉


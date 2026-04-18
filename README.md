# Tugas 6.1 - Navigation

## Identitas Mahasiswa

| Field        | Detail                    |
|-------------|---------------------------|
| **Nama**    | Muhammad Fajar Shodiq     |
| **NIM**     | 1202230045                |
| **Mata Kuliah** | Aplikasi Perangkat Bergerak (APB) |

---

## Deskripsi

Repository ini berisi tugas praktikum **Navigation** pada mata kuliah Aplikasi Perangkat Bergerak menggunakan **Flutter**.

### File yang disertakan:

- **`main.dart`** — Halaman utama berupa daftar kontak (ListView) dengan fitur tambah dan hapus item menggunakan Dialog Form.
- **`tutor_6.dart`** — Implementasi navigasi menggunakan `BottomNavigationBar` dengan 3 tab (Home, Email, Profile) dan `PageView` untuk berpindah antar halaman.

---

## Cara Menjalankan

### Menjalankan `main.dart`:
```bash
flutter run
```

### Menjalankan `tutor_6.dart`:
```bash
flutter run -t lib/tutor_6.dart
```

---

## Output

### main.dart
Menampilkan daftar item dengan nama dan nomor telepon. Terdapat tombol `+` untuk menambah item baru dan tombol hapus pada setiap item.

### tutor_6.dart
Menampilkan Bottom Navigation Bar dengan 3 halaman:
- **Home** — Halaman utama dengan teks "Go to Home page"
- **Email** — Halaman email
- **Profile** — Halaman profil
<img width="393" height="860" alt="Screenshot 2026-04-18 134116" src="https://github.com/user-attachments/assets/36977460-9c80-4926-a46d-f37ec15fc969" />
<img width="396" height="860" alt="Screenshot 2026-04-18 134604" src="https://github.com/user-attachments/assets/8ecb4df1-be75-4c13-a7c5-9ea198946a5d" />

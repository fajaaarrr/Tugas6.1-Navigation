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

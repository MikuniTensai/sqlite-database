# sqlite-database

Rakit Komputer: aplikasi Android sederhana dengan penyimpanan SQLite lokal. Ada splash screen, slider gambar, login admin, serta tambah, ubah, hapus, dan tampil data yang disimpan di database `db_rakitkomputer`. Dari strukturnya, proyek ini tampak sebagai latihan CRUD SQLite di Android; tujuan pastinya [perlu dilengkapi].

## Stack

- Java, Android SDK (compileSdk dan targetSdk 30, minSdk 24), AppCompat, Material Components.
- SQLiteOpenHelper (`helper/DBHelper_Account.java`, `helper/DBHelper_Item.java`), CursorAdapter untuk daftar data.
- Glide, Android Image Cropper, CircleIndicator, CircularImageView.
- Application ID `com.example.sqlite_database`, versi 1.0.

## Menjalankan

Buka folder ini di Android Studio, atau:

```bash
./gradlew assembleDebug
```

## Struktur

- `app/src/main/java/com/example/sqlite_database/`: activity login, admin, tambah, ubah, utama, splash.
- `.../adapter/`: adapter daftar data dan slider.
- `.../helper/`: helper database SQLite dan halaman info kontak.

## Status

[perlu dilengkapi]

Sebelumnya bernama `SQLITE_DATABASE`.

# Dapur Pintar 2.0

Aplikasi asisten dapur berbasis **Flutter & Dart** yang menggabungkan data dinamis dari **DummyJSON Recipes API** dengan fitur penyimpanan lokal, manajemen belanja, pencocok bahan kulkas, CRUD resep pribadi, dan sistem survei menu komunitas.

- **Live Demo (Hosting GitHub Pages / PWA):** https://fahmizaki45.github.io/dapur_pintar_uas/
- **Repository UAS:** https://github.com/fahmizaki45/dapur_pintar_uas
- **Repository UTS (Versi Awal):** https://github.com/fahmizaki45/dapur_pintar

## Fitur Utama

1. **Eksplor Resep (API + Komunitas):** Katalog resep responsif dengan *Debounce Search* (500ms), filter (*Semua, Favorit, Komunitas, Breakfast, Lunch, Dinner, Snack, Dessert*), pengurutan, dan **Gacha Menu ("Bingung Masak?")**.
2. **Isi Kulkas (Pencocok Bahan Dwibahasa):** Memilih atau mengetik bahan dapur (ID/EN) untuk melihat persentase kecocokan resep dan jumlah bahan yang kurang.
3. **Daftar Belanja Pintar:** Mengirim bahan kurang dari detail resep dalam satu ketukan, tambah manual, centang selesai, hapus dengan **Batalkan (Undo)**, dan *badge* jumlah item aktif.
4. **Resep Saya (CRUD Lokal + Persetujuan Publikasi):** Tambah, edit, dan hapus resep pribadi lengkap dengan saklar persetujuan **Publikasikan ke Eksplor**.
5. **Survei & Usul Menu User:** Sistem *vote* dan usulan menu baru yang otomatis tayang di Eksplor setelah mencapai 5 suara.
6. **Detail Resep, Timer Memasak, & Mode Fokus:** Checklist bahan interaktif, timer memasak, dan panduan layar penuh per langkah (*Step-by-Step*).
7. **Personalisasi & Aksesibilitas:** *Dark/Light Mode*, multi-bahasa **ID/EN** beserta terjemahan bahan otomatis, serta *fallback* gambar (URL langsung, Google Drive, Base64).

## Teknologi & Package

- **Framework:** Flutter (Material 3) & Dart
- **API:** [DummyJSON Recipes API](https://dummyjson.com/docs/recipes)
- **Package:** `http`, `shared_preferences`
- **Hosting:** GitHub Pages (Flutter Web / PWA)

## Struktur Folder

```text
lib/
├── main.dart
├── models/
│   └── recipe.dart
├── services/
│   ├── recipe_service.dart
│   ├── favorite_service.dart
│   ├── theme_service.dart
│   ├── language_service.dart
│   ├── ingredient_translator.dart
│   ├── shopping_service.dart
│   ├── my_recipe_service.dart
│   └── survey_service.dart
├── screens/
│   ├── main_shell.dart
│   ├── home_screen.dart
│   ├── detail_screen.dart
│   ├── cooking_mode_screen.dart
│   ├── fridge_screen.dart
│   ├── shopping_screen.dart
│   ├── my_recipes_screen.dart
│   └── survey_screen.dart
└── widgets/
    ├── recipe_card.dart
    ├── cooking_timer_card.dart
    └── state_views.dart
test/
└── recipe_test.dart
```

## Cara Menjalankan Aplikasi

```bash
git clone [https://github.com/fahmizaki45/dapur_pintar_uas.git](https://github.com/fahmizaki45/dapur_pintar_uas.git)
cd dapur_pintar_uas
flutter pub get
flutter analyze
flutter test
flutter run -d chrome
```

## Identitas Pengembang

- **Nama:** Fahmi Zaki Darmawan
- **NIM:** 240605110239
- **Jurusan:** Teknik Informatika — UIN Maulana Malik Ibrahim Malang

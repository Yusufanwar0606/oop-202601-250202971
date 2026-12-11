# Dokumentasi Prinsip SOLID

Dokumentasi ini menjelaskan prinsip SOLID yang terlihat pada struktur kode project Aset-Pinjam. Penjelasan dibatasi pada implementasi yang benar-benar terdapat di source code.

## 1. Open/Closed Principle (OCP)

**Kelas terkait:**
- `AturanDenda` (`core/.../kontrak/AturanDenda.java`)
- `DendaFlat` (`core/.../denda/DendaFlat.java`)
- `DendaProgresif` (`core/.../denda/DendaProgresif.java`)

**Penerapan:**

`AturanDenda` merupakan interface yang menyediakan kontrak method `hitung(Aset aset, int hariTerlambat)`. Kelas `DendaFlat` dan `DendaProgresif` menerapkan interface tersebut dengan perhitungan denda yang berbeda.

Struktur ini mendukung Open/Closed Principle karena jenis aturan denda baru dapat ditambahkan dengan membuat kelas baru yang mengimplementasikan `AturanDenda`, tanpa perlu mengubah interface atau implementasi aturan denda yang sudah ada.

## 2. Dependency Inversion Principle (DIP)

**Kelas terkait:**
- `AsetRepository` (`api/.../aset/AsetRepository.java`)
- `AsetService` (`api/.../aset/AsetService.java`)
- `InMemoryAsetRepository` (`api/.../aset/InMemoryAsetRepository.java`)

**Penerapan:**

`AsetService` memiliki field bertipe `AsetRepository` dan menerima dependensi tersebut melalui constructor. `InMemoryAsetRepository` merupakan salah satu implementasi dari interface `AsetRepository`.

Dengan demikian, `AsetService` bergantung pada abstraksi `AsetRepository`, bukan langsung pada kelas penyimpanan tertentu. Implementasi repository dapat diganti dengan implementasi lain tanpa mengubah deklarasi dependensi pada `AsetService`. Struktur ini juga memudahkan pengujian karena repository dapat diganti dengan implementasi pengujian.

## Catatan kondisi implementasi

Struktur interface dan dependensi di atas sudah terlihat pada source code. Namun, method-method pada `AsetService` masih berisi `TODO` dan melempar `UnsupportedOperationException`. Begitu juga `LayananDenda`: konstruktor dan method `hitung` masih `TODO`. Karena itu, dokumentasi ini menjelaskan prinsip yang tampak dari struktur kelas, bukan menyatakan bahwa seluruh alur layanan tersebut sudah selesai dan berjalan.

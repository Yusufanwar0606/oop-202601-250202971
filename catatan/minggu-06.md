# Catatan Minggu 06: UML dan SOLID
## Yang saya kerjakan
Pada minggu ini, saya mempelajari dan menyusun dokumentasi UML untuk proyek Aset-Pinjam. Saya membuat Class Diagram berdasarkan class, atribut, method, dan relasi yang terdapat pada source code. Saya juga menyusun Sequence Diagram untuk menggambarkan proses pengajuan peminjaman dengan skenario berhasil dan bentrok. Selain itu, saya mengidentifikasi penerapan prinsip SOLID, terutama Open/Closed Principle (OCP) dan Dependency Inversion Principle (DIP).

## Keputusan desain
Saya memilih Open/Closed Principle (OCP) pada interface AturanDenda yang memiliki implementasi DendaFlat dan DendaProgresif. Pemisahan ini memungkinkan penambahan aturan denda baru tanpa harus mengubah kontrak utama.Saya juga mengidentifikasi Dependency Inversion Principle (DIP) pada AsetService yang bergantung pada interface AsetRepository, bukan langsung pada implementasi penyimpanan tertentu. InMemoryAsetRepository menjadi salah satu implementasi dari interface tersebut.

## Kendala
Kendala yang saya temui adalah memahami hubungan antarclass dan menentukan relasi yang sesuai dengan source code. Saya mengatasinya dengan memeriksa deklarasi class, atribut, method, serta penggunaan interface pada kode. Saya juga menemukan beberapa method seperti JadwalPeminjaman.bentrok() dan JadwalPeminjaman.ajukan() yang masih berupa TODO, sehingga alur pada Sequence Diagram perlu disesuaikan dan tidak boleh dianggap sebagai fitur yang sudah berjalan.

## Penggunaan AI
- Alat yang dipakai: ChatGPT
- Bagian yang dibantu AI:Pembuatan diagram UML dan analisis prinsip SOLID.
- Prompt utama: 
    1. Bantu saya memahami struktur class dari project ini
    2. jelaskan penerapan prinsip SOLID dalam project ini.
- Yang saya ubah atau tolak dari saran AI, dan alasannya:
    Saya menyesuaikan hasil AI dengan source code agar diagram dan penjelasannya tetap sesuai dengan project.
- Satu hal yang saya pahami lebih baik sekarang:
Saya jadi lebih memahami hubungan antarclass, alur interaksi, dan penerapan prinsip SOLID dalam program.
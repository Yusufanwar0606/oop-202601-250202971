# Catatan Minggu 07: Koleksi

## Yang saya kerjakan
Pada minggu ini, saya mengerjakan pengelolaan data jadwal peminjaman pada class JadwalPeminjaman. Saya melengkapi beberapa method seperti bentrok(), semuaUrutMulai(), perAset(), dan hapus(). Saya juga membuat pengujian untuk memastikan jadwal dapat diperiksa, diurutkan, dikelompokkan, dan dihapus sesuai kebutuhan.

## Keputusan desain
Saya menggunakan List untuk menyimpan daftar peminjaman karena data perlu disimpan secara berurutan dan mudah ditambahkan maupun dihapus. Untuk mengurutkan jadwal, saya menggunakan Comparator berdasarkan waktu mulai peminjaman. Saya juga menggunakan Map pada method perAset() agar data peminjaman dapat dikelompokkan berdasarkan kode aset.

Saya memilih bahwa dua peminjaman yang waktunya berurutan, misalnya pukul 09.00–11.00 dan 11.00–13.00, tidak dianggap bentrok karena waktu peminjaman pertama sudah selesai ketika peminjaman berikutnya dimulai.

## Kendala
Kendala yang saya temui adalah memahami cara membandingkan waktu peminjaman dan penggunaan beberapa struktur data Collections. Saya juga sempat mengalami masalah pada bagian import di file pengujian BatasBentrokTest.java. Saya mengatasinya dengan menambahkan import yang diperlukan dan menggunakan @Tag("week7") agar pengujian dapat dikenali saat dijalankan.

## Penggunaan AI
- Alat yang dipakai: ChatGPT.
- Bagian yang dibantu AI: Method pada JadwalPeminjaman dan pengujian BatasBentrokTest.
- Prompt utama: 
    1. Bagaimana cara menentukan apakah dua jadwal peminjaman saling bentrok?
    2. pada bagian ini ,errornya karena masalah apa?
- Yang saya ubah atau tolak dari saran AI, dan alasannya:
    Saya memilih aturan bahwa jadwal yang waktunya berurutan tidak dianggap bentrok, karena aset sudah selesai digunakan sebelum peminjaman berikutnya dimulai.
- Satu hal yang saya pahami lebih baik sekarang:
    Saya jadi lebih memahami perbedaan penggunaan List, Map, dan Set, serta bagaimana Comparator digunakan untuk mengurutkan data.
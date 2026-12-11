# Catatan Minggu 09: Exception Handling

## Yang saya kerjakan
Pada minggu ini, saya mengerjakan penanganan error pada proses peminjaman aset. Saya membuat beberapa exception khusus, seperti PeminjamanBentrokException, KuotaHabisException, dan StatusTidakSahException. Saya juga melengkapi method ubahStatus() pada class Peminjaman dan ajukan() pada class JadwalPeminjaman agar proses peminjaman memiliki validasi yang sesuai.
## Keputusan desain
Saya menggunakan exception khusus agar setiap kesalahan memiliki pesan yang lebih jelas dan mudah dipahami. Pada method ubahStatus(), saya memastikan perubahan status diperiksa terlebih dahulu sebelum nilai status diperbarui, sehingga status lama tetap aman jika perpindahan tidak diperbolehkan.
Untuk aturan kuota laptop, saya mengikuti ketentuan bahwa hanya peminjaman dengan status DISETUJUI dan DIPINJAM yang dihitung. Dengan begitu, pengajuan yang belum disetujui tidak ikut mengurangi kuota.
## Kendala
Kendala yang saya temui adalah memahami aturan perpindahan status dan menentukan kapan exception harus dilempar. Saya juga perlu memastikan bahwa data jadwal tidak berubah ketika pengajuan gagal, misalnya karena jadwal bentrok atau kuota laptop sudah habis. Saya mengatasinya dengan melakukan validasi terlebih dahulu sebelum data ditambahkan atau status diubah.
## Penggunaan AI
- Alat yang dipakai: ChatGPT.
- Bagian yang dibantu AI: Exception pada package exception, method Peminjaman.ubahStatus(), dan JadwalPeminjaman.ajukan().
- Prompt utama: 
    1. saya perlu memahami bagaimana caranya membuat exception khusus di Java?
    2. cara membatasi perubahan status peminjaman agar hanya perpindahan tertentu yang diperbolehkan gimana?
- Yang saya ubah atau tolak dari saran AI, dan alasannya:
    Saya menyesuaikan contoh custom exception yang diberikan AI agar sesuai dengan package dan struktur project yang digunakan. Selain itu, validasi perubahan status peminjaman disesuaikan dengan aturan bisnis pada sistem sehingga tidak seluruh contoh implementasi diterapkan secara langsung.
- Satu hal yang saya pahami lebih baik sekarang:


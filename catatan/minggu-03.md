# Catatan Minggu 03 : Inheritance

## Yang saya kerjakan
pada praktikum ini , saya membuat hierarki class aset dengan memanfaatkan inheritance. saya menambahkan class Ruang, Laptop, dan AlatLab yang mewarisi class Aset , kemudian membuat konstruktor yang memanggil super agar validasi pada class induk tetap digunakan .

## Keputusan desain
keputusan saya adalah menempatkan atribut yang dimiliki semua aset pada class Aset agar tidak terjadi duplikasi kode. sementara itu atribut yang dimiliki jenis aset tertentu seperti kapasitas pada ruang, spesifikasi dan nomor inventaris pada laptop ,serta laboratorium dan tingkat risiko pada AlatLab, ditempatkan di masing-masing subclass.

## Kendala
kendala yang saya temui adalah saat mengubah/menambahkan code ,terjadinya error karena ada yang salah atau lupa menambahkan kodenya 

## Penggunaan AI
- Alat yang dipakai: claude
- Bagian yang dibantu AI: Penjelasan konsep inheritance, penggunaan super(), dan pengecekan struktur class.
- Prompt utama: 
    - pengkodeannya seperti apa dalam minggu 3 dengan materi inheritance?
    - jelaskan perbaris codingan inheritancenya dan kegunaannya untuk apa?
    - field itu apaan?
- Yang saya ubah atau tolak dari saran AI, dan alasannya: saya ubah/ rombak sedikit codingannya,karena ada yang kurang sesuai dengan materi yang sudah dijelaskan
- Satu hal yang saya pahami lebih baik sekarang: saya memahami bahwa inheritance digunakan untuk mewariskan atribut dan perilaku utama, hal ini kode dapat digunakan kembali tanpa perlu menulis ulang di setiap class nya

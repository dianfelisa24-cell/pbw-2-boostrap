- Mengapa memilih konfigurasi col- tertentu untuk tiap breakpoint?
Pada kode feed foto digunakan kombinasi col-12 col-sm-6 col-md-4 col-lg-3.
Artinya:
col-12 → di layar sangat kecil (mobile), 1 kolom per baris agar foto mudah dilihat.
col-sm-6 → di layar kecil (tablet), 2 kolom per baris.
col-md-4 → di layar menengah (laptop kecil), 3 kolom per baris.
col-lg-3 → di layar besar (desktop), 4 kolom per baris.
Konfigurasi ini dipilih supaya tampilan responsif dan menyesuaikan ukuran layar, sehingga foto tetap proporsional dan nyaman dilihat.
- Bagaimana kamu memastikan tombol Follow/Edit Profile tetap mudah dijangkau di mobile? Jelaskan pendekatannya.
Pada kode, tombol ditempatkan dalam d-flex flex-wrap align-items-center yang otomatis membuat tombol berdampingan di layar lebar.
Di mobile (layar kecil), tombol memiliki class btn-sm, sehingga ukurannya lebih kecil tapi tetap terbaca.
Karena menggunakan Bootstrap grid (col-8 col-md-9), saat layar mengecil tombol akan tetap berada dekat dengan username di atas profil, sehingga mudah diakses dengan jempol tanpa harus scroll jauhPendekatan yang digunakan:
Memakai class grid + flex untuk menjaga posisi tombol.
Memakai btn-sm agar ukuran pas di layar kecil.
- Jika postingan bertambah jadi 50, apa potensi masalah dan bagaimana solusi gridmu mengatasinya?
Potensi masalah:
Halaman menjadi panjang dan perlu scroll banyak.
Loading gambar lebih berat karena semakin banyak foto.
Susunan foto bisa tampak monoton jika grid tidak adaptif.
Solusi dengan grid Bootstrap:
Grid sudah responsif, jadi meskipun 50 foto ditambahkan, tampilannya tetap menyesuaikan ukuran layar (1–4 kolom tergantung breakpoint).
Bisa menambahkan pagination atau infinite scroll supaya tidak semua foto dimuat sekaligus.
Jika ingin lebih efisien, bisa gunakan lazy loading pada <img> (misalnya <img loading="lazy">) agar gambar baru dimuat saat mendekati viewport.
Apakah kamu mau saya buatkan versi jawaban ini dalam form

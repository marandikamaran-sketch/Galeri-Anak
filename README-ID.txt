GALERI PEMBAGIAN RAPOR - KELAS 7B (EDISI LAYAR SENTUH / PID)

Isi proyek:
- index.html              Galeri dan tampilan foto lengkap.
- students.json           Daftar 25 foto dan nomor urut 01-25.
- assets/preview/         Foto potongan bibir hingga dagu.
- assets/full/            Foto asli ukuran penuh.
- manifest.webmanifest    Pengaturan pemasangan aplikasi (PWA).
- service-worker.js       Menyimpan halaman dan foto yang sudah dibuka agar dapat dipakai offline.
- icons/                  Ikon aplikasi 192 dan 512 piksel.

Fitur layar sentuh / Papan Interaktif Digital:
1. Semua 25 siswa ditampilkan sebagai kartu yang dapat disentuh.
2. Potongan foto di halaman utama hanya memperlihatkan area bibir hingga dagu.
3. Sentuh foto untuk membuka foto lengkap dan nomor besar di sampingnya.
4. Tombol Kembali ke Galeri dibuat besar agar mudah disentuh.
5. Tombol Layar Penuh untuk menyembunyikan antarmuka browser saat presentasi.
6. Mendukung layar lebar/landscape, tablet, ponsel, mouse, dan sentuhan.
7. Mendukung pemasangan sebagai aplikasi web (PWA) pada browser yang kompatibel.
8. Halaman dan foto yang telah dimuat dapat tersedia offline setelah pertama kali dibuka.

Cara memakai di PID:
A. Cara paling mudah
- Unggah isi folder proyek ini ke hosting HTTPS yang aksesnya dibatasi (bukan folder ZIP-nya).
- Buka alamat situs dari browser PID.
- Pilih Pasang Aplikasi bila tombol tersebut muncul. Pada browser tertentu, gunakan menu browser > Install app / Tambahkan ke layar utama.
- Buka aplikasi lalu sentuh tombol Layar Penuh.
- Uji layar sentuh dan buka foto terlebih dahulu saat masih terhubung internet agar file foto tersimpan di cache untuk penggunaan offline.

B. Cara presentasi lewat komputer/laptop yang tersambung ke PID
- Jalankan folder ini melalui server web lokal (misalnya Live Server) atau hosting HTTPS.
- Buka di Chrome/Edge, lalu tekan F11 atau tombol Layar Penuh pada halaman.
- Sambungkan komputer ke PID dan pastikan mode layar sentuh aktif.

Catatan teknis:
- Website statis ini tidak memerlukan npm, database, ataupun environment variable.
- Jangan membuka index.html dengan alamat file:// jika ingin memakai daftar JSON dan fitur offline; gunakan hosting HTTPS atau server lokal.
- Browser/PID harus mendukung teknologi web modern. Tombol layar penuh dan pemasangan aplikasi bergantung pada dukungan browser.

PRIVASI FOTO SISWA:
Arsip memuat foto asli siswa. Jangan mengunggah ke hosting publik terbuka. Gunakan hosting dengan login/akses privat atau jalankan pada jaringan lokal yang hanya dapat diakses pihak berwenang. Foto yang telah dibuka akan disimpan oleh cache browser untuk dukungan offline; gunakan PID/perangkat khusus dan hapus data situs/cache setelah kegiatan selesai. Pastikan izin orang tua/wali tersedia.

Nomor 01-25 mengikuti urutan nama file di arsip sumber, bukan nomor absen resmi karena daftar nama/nomor absen tidak disertakan.

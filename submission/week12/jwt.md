# Jawaban Lab Week 12: Login dan Proteksi API dengan JWT

## Question 1: Mengapa JWT lebih baik daripada session-based authentication?

Pada session-based authentication, server menyimpan data login (session) di memori atau database, lalu browser membawa `Session ID` lewat cookie. Setiap request harus dicocokkan dengan data session tersebut. Pada JWT, server **tidak menyimpan apa pun**: semua informasi yang dibutuhkan (misalnya `subject` = username dan waktu `exp`) ada di dalam token yang sudah **ditandatangani** (signature). Server cukup memverifikasi signature dan masa berlaku token.

Keunggulan JWT untuk REST API seperti proyek ini:

- **Stateless**: tidak ada session di server (`SessionCreationPolicy.STATELESS`), sehingga tidak ada beban memori dan tidak perlu menyimpan/menyinkronkan data login.
- **Mudah di-scale**: request dapat dilayani oleh server mana pun selama memakai secret yang sama, tanpa *sticky session* atau shared session store (misalnya Redis).
- **Cocok untuk frontend terpisah dan klien lain**: frontend di `localhost:5500` dan backend di `localhost:8081` berbeda origin. Token dikirim lewat header `Authorization: Bearer <token>`, sehingga tidak bergantung pada cookie. Header yang sama dapat dipakai Postman, aplikasi mobile, atau layanan lain.
- **Self-contained**: identitas dan expiry ada di dalam token, jadi backend tidak perlu query ke database pada setiap request hanya untuk mengetahui siapa penggunanya.

Catatan: JWT bukan "selalu lebih baik". Kelemahannya, token sulit dicabut sebelum kedaluwarsa (lihat Question 5). Namun untuk API stateless yang diakses dari frontend terpisah, JWT lebih sederhana dan lebih mudah diskalakan.

## Question 2: Mengapa secret key harus disimpan di environment variable, bukan di application.properties?

Secret key dipakai untuk menandatangani (`signWith`) dan memverifikasi JWT. Siapa pun yang mengetahui secret dapat **membuat token palsu** dengan username apa saja dan lolos validasi backend. Karena itu secret harus dirahasiakan.

- `application.properties` adalah file di dalam repository dan ikut ter-commit/push ke Git. Jika secret ditulis di sana, secret tersebut terlihat oleh semua orang yang bisa membuka repository dan tetap tersimpan di riwayat commit walaupun file sudah diubah kemudian.
- Environment variable berada di luar kode. Di `application.properties` cukup ditulis `app.jwt.secret=${JWT_SECRET}`; Spring mengambil nilainya saat aplikasi berjalan, sehingga repository hanya berisi *nama* konfigurasi, bukan nilainya.
- Nilai secret dapat **berbeda untuk setiap lingkungan** (development, testing, production) dan dapat **diganti (rotate)** tanpa mengubah kode atau membuild ulang aplikasi.
- Secret yang stabil juga penting: bila secret dibuat acak setiap aplikasi start (seperti `Keys.secretKeyFor(...)` pada kode awal), semua token lama menjadi tidak valid setiap restart.
- Base64 hanya *encoding* agar key biner dapat ditulis sebagai teks; Base64 **bukan enkripsi**, sehingga secret dalam format Base64 yang ditulis di repository tetap bocor.

## Question 3: Mengapa JwtAuthenticationFilter harus berjalan sebelum UsernamePasswordAuthenticationFilter?

Spring Security memproses request melalui rangkaian filter (*filter chain*) yang berurutan. Tugas `JwtAuthenticationFilter` adalah membaca header `Authorization: Bearer ...`, memvalidasi token, lalu menyimpan identitas pengguna ke `SecurityContext`. Hal ini harus selesai **sebelum** Spring Security memutuskan boleh atau tidaknya request mengakses `/api/products/**`.

- `UsernamePasswordAuthenticationFilter` adalah titik standar tempat proses autentikasi (username/password) dilakukan di rangkaian filter. Dengan `addFilterBefore(jwtAuthenticationFilter, UsernamePasswordAuthenticationFilter.class)`, filter JWT diletakkan pada tahap autentikasi, **sebelum** filter-filter berikutnya dan sebelum pemeriksaan otorisasi (`authorizeHttpRequests`) di bagian akhir chain.
- Jika filter JWT berjalan terlambat, saat aturan `.authenticated()` diperiksa `SecurityContext` masih kosong, sehingga request yang membawa token valid tetap ditolak dengan `401`.
- Pada proyek ini API tidak memakai form login (`formLogin` dinonaktifkan) dan tidak memakai session, jadi tidak ada mekanisme lain yang mengisi `SecurityContext`. Satu-satunya sumber identitas adalah token JWT, sehingga filter ini wajib sudah menetapkan identitas lebih dulu sebelum request diteruskan ke tahap otorisasi dan controller.

## Question 4: Mengapa endpoint /api/auth/** harus public, sedangkan /api/products/** harus authenticated?

- **`/api/auth/**` harus public** karena endpoint ini yang menerbitkan token. Pengguna belum memiliki token ketika login. Jika endpoint login mewajibkan token, pengguna tidak akan pernah bisa mendapatkan token (masalah "ayam dan telur").
- **`/api/products/**` harus authenticated** karena endpoint ini mengakses dan mengubah data katalog (GET, POST, PUT, DELETE). Tanpa proteksi, siapa pun dapat membaca, menambah, mengubah, atau menghapus produk. Dengan `authenticated()`, request tanpa token atau dengan token palsu/kedaluwarsa ditolak dengan `401 Unauthorized`, dan hanya request dengan JWT valid yang diteruskan ke `ProductController`.
- Ini menerapkan prinsip *least privilege*: hanya bagian yang memang harus terbuka yang dibuat publik (login), sedangkan data dan operasi sensitif dilindungi. Keputusan akhir tetap diambil backend, bukan frontend: pengalihan ke halaman login di frontend hanya mengatur tampilan dan dapat dilewati dengan memanggil API secara langsung (misalnya lewat Postman).

## Question 5: Mengapa token yang sudah dikirim dari browser masih valid setelah logout di frontend?

Karena JWT bersifat **stateless**. Server tidak menyimpan daftar token atau session yang aktif, jadi server tidak tahu bahwa pengguna sudah "logout". Tombol **Keluar** pada frontend hanya menjalankan `localStorage.removeItem('jwtToken')` dan mengalihkan halaman ke `login.html`; itu hanya menghapus token dari browser, **tidak memberi tahu atau mencabut token di server**.

Backend hanya memeriksa dua hal pada setiap request: signature benar (dibuat dengan secret yang sama) dan belum melewati waktu `exp` (24 jam pada lab ini). Selama kedua syarat itu terpenuhi, token tetap diterima, termasuk token yang sebelumnya sudah disalin atau dicuri (misalnya lewat XSS atau disalin ke Postman).

Cara mengatasinya pada aplikasi nyata antara lain: memakai masa berlaku token yang pendek dan *refresh token*, menyimpan daftar token yang dicabut (*blacklist/denylist*) di server, atau mengganti secret (yang membatalkan semua token sekaligus).

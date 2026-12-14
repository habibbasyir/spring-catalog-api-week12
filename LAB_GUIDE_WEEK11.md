# Week 11: Frontend Katalog Produk

## Tujuan
Membangun halaman `index.html` dengan Bootstrap 5 untuk menampilkan daftar produk dari database dan menambahkan produk melalui form.

## Persiapan
Backend Spring Boot dari Week 10, `SecurityConfig`, DTO, dan database sudah tersedia. Pastikan MySQL berjalan dan konfigurasi database di `application.properties` sudah sesuai.

Buat folder `frontend` di root proyek. Hasil akhirnya berisi:

```text
frontend/
  index.html
  app.js
```

Jalankan backend di port `8080`. Endpoint yang dipakai halaman adalah `GET` dan `POST http://localhost:8080/api/products`.

## Langkah Lab

### 1. Aktifkan CORS pada `ProductController.java`

Tambahkan anotasi `@CrossOrigin` pada controller agar halaman yang dijalankan dari Live Server dapat mengakses backend:

```java
@RestController
@RequestMapping("/api/products")
@CrossOrigin(origins = "*")
public class ProductController {
```

Origin `*` digunakan untuk latihan lokal. Untuk aplikasi sebenarnya, batasi origin hanya ke alamat frontend yang dipercaya.

### 2. Buat `frontend/index.html`

Buat file `frontend/index.html` dengan isi lengkap berikut:

```html
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Katalog Produk</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
    <script src="app.js" defer></script>
</head>
<body class="bg-light">
    <main class="container py-5">
        <h1 class="h2 mb-4">Katalog Produk</h1>
        <div class="row g-4">
            <section class="col-md-4">
                <h2 class="h5">Tambah Produk</h2>
                <form id="productForm">
                    <div class="mb-3">
                        <label for="productId" class="form-label">ID Produk</label>
                        <input id="productId" class="form-control" required>
                    </div>
                    <div class="mb-3">
                        <label for="productName" class="form-label">Nama Produk</label>
                        <input id="productName" class="form-control" required>
                    </div>
                    <div class="mb-3">
                        <label for="productPrice" class="form-label">Harga (Rp)</label>
                        <input id="productPrice" class="form-control" type="number" min="1000" required>
                    </div>
                    <button class="btn btn-primary" type="submit">Simpan Produk</button>
                </form>
            </section>
            <section class="col-md-8">
                <div class="d-flex justify-content-between align-items-center mb-2">
                    <h2 class="h5 mb-0">Daftar Produk</h2>
                    <button id="refreshButton" class="btn btn-outline-secondary btn-sm" type="button">Muat Ulang</button>
                </div>
                <div class="table-responsive">
                    <table class="table table-striped">
                        <thead>
                            <tr><th>ID</th><th>Nama</th><th>Harga</th></tr>
                        </thead>
                        <tbody id="productTableBody"></tbody>
                    </table>
                </div>
            </section>
        </div>
    </main>
</body>
</html>
```

**Poin penting `index.html`:**
- Bootstrap 5 dimuat dari CDN untuk styling dan layout responsif.
- `app.js` memakai atribut `defer`, sehingga dijalankan setelah elemen HTML selesai dibaca browser.
- ID form, input, tombol, dan tabel harus sama dengan ID yang dirujuk oleh `app.js`.
- `required` dan `min="1000"` memberikan validasi dasar di browser; backend tetap melakukan validasi sendiri.

### 3–4. Buat `frontend/app.js` untuk GET dan POST

Isi `frontend/app.js` dengan kode lengkap berikut. File ini mengambil daftar produk melalui `GET` dan mengirim produk baru melalui `POST`.

```javascript
const API_URL = 'http://localhost:8080/api/products';
const tableBody = document.getElementById('productTableBody');
const productForm = document.getElementById('productForm');

async function loadProducts() {
    try {
        const response = await fetch(API_URL);
        if (!response.ok) {
            throw new Error(`HTTP ${response.status}`);
        }

        const products = await response.json();
        tableBody.replaceChildren();

        if (products.length === 0) {
            const row = tableBody.insertRow();
            const cell = row.insertCell();
            cell.colSpan = 3;
            cell.className = 'text-center text-muted';
            cell.textContent = 'Belum ada produk.';
            return;
        }

        products.forEach(product => {
            const row = tableBody.insertRow();
            row.insertCell().textContent = product.id;
            row.insertCell().textContent = product.name;
            row.insertCell().textContent = `Rp ${product.price.toLocaleString('id-ID')}`;
        });
    } catch (error) {
        alert(`Gagal memuat produk: ${error.message}`);
    }
}

productForm.addEventListener('submit', async event => {
    event.preventDefault();

    const productData = {
        id: document.getElementById('productId').value.trim(),
        name: document.getElementById('productName').value.trim(),
        price: Number(document.getElementById('productPrice').value)
    };

    try {
        const response = await fetch(API_URL, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(productData)
        });

        if (!response.ok) {
            throw new Error(`HTTP ${response.status}. Periksa data yang dikirim.`);
        }

        const savedProduct = await response.json();
        productForm.reset();
        alert(`Produk ${savedProduct.name} berhasil disimpan.`);
        await loadProducts();
    } catch (error) {
        alert(`Gagal menyimpan produk: ${error.message}`);
    }
});

document.getElementById('refreshButton').addEventListener('click', loadProducts);
loadProducts();
```

**Poin penting `app.js`:**
- `API_URL` menunjuk ke endpoint produk backend dan harus sesuai dengan port serta path aplikasi Spring Boot.
- `fetch()` tanpa opsi method mengirim `GET`; handler form memakai `POST`, header JSON, dan `JSON.stringify()`.
- Data yang dikirim memiliki properti `id`, `name`, dan `price` sesuai `ProductCreateRequest`.
- `response.ok` memeriksa keberhasilan HTTP. Jika request gagal, pesan ditampilkan melalui `catch`.
- Setelah `POST` berhasil, form dikosongkan dan `loadProducts()` dipanggil kembali agar tabel menampilkan data terbaru.
- Tombol **Muat Ulang** memanggil `loadProducts()` secara manual; pemanggilan di akhir file memuat data saat halaman dibuka.

## Jalankan dan Uji
1. Pastikan backend dan database aktif.
2. Buka `frontend/index.html` melalui Live Server di VS Code, bukan dengan membuka file langsung.
3. Pastikan daftar produk tampil. Isi form lalu simpan; produk baru harus muncul di tabel tanpa memuat ulang halaman.
4. Uji harga di bawah Rp1.000 melalui Postman/Thunder Client agar validasi browser tidak mencegah request terkirim. Backend seharusnya merespons `400 Bad Request` karena validasi pada `ProductCreateRequest`.

Bootstrap dimuat dari CDN sehingga memerlukan koneksi internet. CORS `*` dan endpoint produk tanpa autentikasi hanya sesuai untuk latihan lokal, bukan deployment.
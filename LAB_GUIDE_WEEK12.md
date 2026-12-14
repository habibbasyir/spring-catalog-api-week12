# Lab Guide Week 12: Login dan Proteksi API dengan JWT

## Tujuan Praktik

Setelah menyelesaikan praktik ini, mahasiswa mampu:

- Menjelaskan alur login berbasis JWT dari browser ke backend.
- Membuat dan memvalidasi JWT menggunakan secret yang stabil.
- Memeriksa Bearer token melalui filter Spring Security.
- Melindungi endpoint produk tanpa memakai HTTP session.
- Mengirim token dari frontend untuk operasi GET, POST, PUT, dan DELETE.
- Membuktikan endpoint menolak request tanpa token atau dengan token tidak valid.

Praktik ini melanjutkan backend Week 10 dan frontend katalog Week 11. Docker dan Swagger belum dibahas di panduan ini.

## Persiapan

Pastikan hal berikut sudah tersedia:

- JDK 21 dan Maven Wrapper pada root proyek.
- MySQL berjalan dan database `catalog_db` dapat diakses.
- JavaScript frontend berada di folder `frontend/`.
- Dependency Spring Security dan JJWT tersedia di `pom.xml`.

Proyek ini memakai port backend `8081`, sesuai `server.port` di `application.properties`. Jika menggunakan port lain, samakan nilai `server.port` dengan URL API di `frontend/login.js` dan `frontend/app.js`.

## Alur Konsep

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as AuthController
    participant J as JwtUtils
    participant F as JwtAuthenticationFilter
    participant S as Spring Security
    participant P as ProductController

    B->>A: POST /api/auth/login (username, password)
    A->>J: Buat JWT untuk username
    J-->>B: JWT + tokenType Bearer
    B->>B: Simpan jwtToken di localStorage
    B->>F: Request produk + Authorization: Bearer JWT
    F->>J: Validasi signature dan expiry
    J-->>F: Token valid, subject username
    F->>S: Simpan Authentication di SecurityContext
    S->>P: Izinkan request /api/products/**
    P-->>B: Data / hasil operasi produk
```

JWT bersifat stateless: server tidak menyimpan sesi login. Browser membawa token pada setiap request yang dilindungi. Frontend yang mengalihkan halaman ke login hanya mengatur tampilan; keputusan menerima atau menolak request tetap dilakukan backend.

## Langkah 1: Periksa Endpoint Login dan Dependency

Backend Week 10 sudah menyediakan `LoginRequest`, `AuthResponse`, `AuthController`, dan dependency JJWT. Pastikan `pom.xml` memiliki dependency berikut; jangan menambahkannya lagi jika sudah ada.

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-api</artifactId>
    <version>0.11.5</version>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-impl</artifactId>
    <version>0.11.5</version>
    <scope>runtime</scope>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-jackson</artifactId>
    <version>0.11.5</version>
    <scope>runtime</scope>
</dependency>
```

`AuthController` menyediakan `POST /api/auth/login`. Pada latihan ini kredensial masih hardcoded: username `admin`, password `password123`. Jika cocok, controller memanggil `JwtUtils` dan mengembalikan objek seperti:

```json
{
  "token": "eyJ...",
  "tokenType": "Bearer"
}
```

Hardcoded credential hanya untuk latihan, bukan untuk aplikasi produksi.

## Langkah 2: Konfigurasikan JWT Secret

Tambahkan baris berikut di bagian bawah `src/main/resources/application.properties`:

```properties
app.jwt.secret=${JWT_SECRET}
```

Untuk praktik ini, simpan nilai secret di environment variable, bukan sebagai teks langsung di `application.properties`. File properties tetap dipakai untuk menyatakan nama konfigurasi yang dibutuhkan aplikasi; `${JWT_SECRET}` berarti Spring mengambil nilainya dari environment.

Base64 hanya encoding agar key biner dapat disimpan sebagai teks; Base64 bukan enkripsi dan tidak membuat secret aman jika nilainya ditulis di repository. Jangan pernah memasukkan nilai secret ke JavaScript atau mengunggahnya ke Git.

JJWT HS256 memerlukan key minimal 32 byte. Nilai environment variable di bawah disimpan dalam format Base64. Di PowerShell, jalankan blok berikut satu kali untuk membuat secret lokal pada akun Windows, kemudian muat nilainya ke terminal yang dipakai menjalankan backend:

```powershell
if (-not [Environment]::GetEnvironmentVariable("JWT_SECRET", "User")) {
    $secretBytes = New-Object byte[] 32
    $rng = [System.Security.Cryptography.RandomNumberGenerator]::Create()
    $rng.GetBytes($secretBytes)
    [Environment]::SetEnvironmentVariable(
        "JWT_SECRET",
        [Convert]::ToBase64String($secretBytes),
        "User"
    )
    $rng.Dispose()
}
$env:JWT_SECRET = [Environment]::GetEnvironmentVariable("JWT_SECRET", "User")
```


## Langkah 3: Buat Utilitas untuk Membuat dan Memvalidasi JWT

Buat atau ganti isi `src/main/java/com/budiluhur/spring/catalog/api/config/JwtUtils.java`:

```java
package com.budiluhur.spring.catalog.api.config;

import io.jsonwebtoken.Claims;
import io.jsonwebtoken.Jwts;
import io.jsonwebtoken.JwtException;
import io.jsonwebtoken.SignatureAlgorithm;
import io.jsonwebtoken.io.Decoders;
import io.jsonwebtoken.security.Keys;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Component;

import java.security.Key;
import java.util.Date;

@Component
public class JwtUtils {
    private final Key key;
    private final long jwtExpirationMs = 86400000;

    public JwtUtils(@Value("${app.jwt.secret}") String jwtSecret) {
        this.key = Keys.hmacShaKeyFor(Decoders.BASE64.decode(jwtSecret));
    }

    public String generateToken(String username) {
        return Jwts.builder()
                .setSubject(username)
                .setIssuedAt(new Date())
                .setExpiration(new Date(System.currentTimeMillis() + jwtExpirationMs))
                .signWith(key, SignatureAlgorithm.HS256)
                .compact();
    }

    public boolean isTokenValid(String token) {
        try {
            parseToken(token);
            return true;
        } catch (JwtException | IllegalArgumentException exception) {
            return false;
        }
    }

    public String extractUsername(String token) {
        return parseToken(token).getSubject();
    }

    private Claims parseToken(String token) {
        return Jwts.parserBuilder()
                .setSigningKey(key)
                .build()
                .parseClaimsJws(token)
                .getBody();
    }
}
```

Penjelasan:

- Constructor membaca secret dari `app.jwt.secret` dan mengubah Base64 menjadi key HMAC.
- `generateToken` memasukkan username sebagai `subject`, waktu penerbitan, dan masa berlaku 24 jam.
- `parseClaimsJws` memeriksa signature dan expiry. Token dengan signature salah atau kedaluwarsa akan gagal diparse.
- `isTokenValid` mengubah kegagalan validasi menjadi `false`, sehingga filter dapat meneruskan request sebagai belum terautentikasi.

## Langkah 4: Buat Filter Bearer JWT

Buat file `src/main/java/com/budiluhur/spring/catalog/api/config/JwtAuthenticationFilter.java`:

```java
package com.budiluhur.spring.catalog.api.config;

import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.springframework.http.HttpHeaders;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.security.web.authentication.WebAuthenticationDetailsSource;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;

import java.io.IOException;
import java.util.List;

@Component
public class JwtAuthenticationFilter extends OncePerRequestFilter {
    private final JwtUtils jwtUtils;

    public JwtAuthenticationFilter(JwtUtils jwtUtils) {
        this.jwtUtils = jwtUtils;
    }

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain) throws ServletException, IOException {
        String authorization = request.getHeader(HttpHeaders.AUTHORIZATION);

        if (authorization != null && authorization.startsWith("Bearer ")) {
            String token = authorization.substring(7);
            if (jwtUtils.isTokenValid(token)) {
                String username = jwtUtils.extractUsername(token);
                UsernamePasswordAuthenticationToken authentication =
                        new UsernamePasswordAuthenticationToken(username, null, List.of());
                authentication.setDetails(new WebAuthenticationDetailsSource().buildDetails(request));
                SecurityContextHolder.getContext().setAuthentication(authentication);
            } else {
                SecurityContextHolder.clearContext();
            }
        }

        filterChain.doFilter(request, response);
    }
}
```

Filter ini berjalan pada setiap request. Jika ada header `Authorization` dengan awalan `Bearer `, filter mengambil token, memvalidasinya, lalu menyimpan identitas pengguna pada `SecurityContext`. Jika token tidak ada atau invalid, request diteruskan tanpa identitas; aturan security pada langkah berikutnya yang akan menolak akses ke API produk.

## Langkah 5: Lindungi Endpoint Produk di Spring Security

Ganti isi `src/main/java/com/budiluhur/spring/catalog/api/config/SecurityConfig.java`:

```java
package com.budiluhur.spring.catalog.api.config;

import jakarta.servlet.http.HttpServletResponse;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.HttpMethod;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;

@Configuration
@EnableWebSecurity
public class SecurityConfig {
    private final JwtAuthenticationFilter jwtAuthenticationFilter;

    public SecurityConfig(JwtAuthenticationFilter jwtAuthenticationFilter) {
        this.jwtAuthenticationFilter = jwtAuthenticationFilter;
    }

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .cors(Customizer.withDefaults())
            .csrf(csrf -> csrf.disable())
            .formLogin(form -> form.disable())
            .httpBasic(basic -> basic.disable())
            .sessionManagement(session -> session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .exceptionHandling(exceptions -> exceptions
                .authenticationEntryPoint((request, response, exception) ->
                    response.sendError(HttpServletResponse.SC_UNAUTHORIZED)))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers(HttpMethod.OPTIONS, "/**").permitAll()
                .requestMatchers("/api/auth/**").permitAll()
                .requestMatchers("/api/products/**").authenticated()
                .anyRequest().permitAll())
            .addFilterBefore(jwtAuthenticationFilter, UsernamePasswordAuthenticationFilter.class);
        return http.build();
    }
}
```

Penjelasan aturan:

- `/api/auth/**` publik supaya pengguna bisa login sebelum memiliki token.
- `/api/products/**` mewajibkan pengguna terautentikasi. Aturan ini mencakup GET, POST, PUT, dan DELETE.
- `OPTIONS` publik agar browser dapat mengirim CORS preflight sebelum request dengan header `Authorization`.
- `STATELESS` berarti server tidak membuat session untuk menyimpan status login.
- Form login dan HTTP Basic dinonaktifkan agar API tidak mengalihkan pengguna ke halaman login Spring Security.
- `anyRequest().permitAll()` berarti route lain di luar auth dan products tetap publik. Tambahkan aturan khusus jika route baru juga perlu dilindungi.

Karena browser membuka halaman frontend dan API pada origin berbeda (misalnya frontend `localhost:5500` dan backend `localhost:8081`), izinkan CORS pada **kedua controller**. Jika CORS hanya dipasang di `ProductController`, request login tetap gagal pada preflight sebelum POST dikirim.

Pada `AuthController`, tambahkan `@CrossOrigin`:

```java
@RestController
@RequestMapping("/api/auth")
@CrossOrigin(origins = "*")
public class AuthController {
```

Pastikan `ProductController` juga mengizinkan origin frontend untuk latihan lokal:

```java
@RestController
@RequestMapping("/api/products")
@CrossOrigin(origins = "*")
public class ProductController {
```

Origin `*` hanya untuk lab. Pada aplikasi nyata, batasi ke origin frontend yang dipercaya.

## Langkah 6: Buat Halaman Login

Buat `frontend/login.html`:

```html
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Login Admin - Katalog Produk</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
    <script src="login.js" defer></script>
</head>
<body class="bg-light">
    <main class="container py-5" style="max-width: 440px;">
        <section class="card shadow-sm">
            <div class="card-header bg-primary text-white text-center fw-bold">
                <h1 class="h4 mb-0">Admin Login</h1>
            </div>
            <div class="card-body">
                <div id="loginMessage" class="alert alert-danger" role="alert" hidden></div>
                <form id="loginForm">
                    <div class="mb-3">
                        <label for="username" class="form-label">Username</label>
                        <input id="username" class="form-control" autocomplete="username" required>
                    </div>
                    <div class="mb-3">
                        <label for="password" class="form-label">Password</label>
                        <input id="password" class="form-control" type="password"
                               autocomplete="current-password" required>
                    </div>
                    <button id="loginButton" class="btn btn-primary w-100" type="submit">Masuk</button>
                </form>
            </div>
        </section>
    </main>
</body>
</html>
```

`id` pada form, input, tombol, dan pesan harus sama dengan elemen yang diambil oleh `login.js`.

## Langkah 7: Kirim Kredensial dan Simpan Token

Buat `frontend/login.js`:

```javascript
const AUTH_URL = 'http://localhost:8081/api/auth/login';

const loginForm = document.getElementById('loginForm');
const loginButton = document.getElementById('loginButton');
const loginMessage = document.getElementById('loginMessage');

loginForm.addEventListener('submit', async event => {
    event.preventDefault();
    loginMessage.hidden = true;
    loginButton.disabled = true;

    const credentials = {
        username: document.getElementById('username').value.trim(),
        password: document.getElementById('password').value
    };

    try {
        const response = await fetch(AUTH_URL, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(credentials)
        });

        if (!response.ok) {
            throw new Error(response.status === 401
                ? 'Username atau password salah.'
                : `Login gagal (HTTP ${response.status}).`);
        }

        const auth = await response.json();
        localStorage.setItem('jwtToken', auth.token);
        window.location.replace('index.html');
    } catch (error) {
        loginMessage.textContent = error.message || 'Backend tidak dapat dihubungi.';
        loginMessage.hidden = false;
    } finally {
        loginButton.disabled = false;
    }
});
```

`fetch` mengirim username/password sebagai JSON. Jika login berhasil, token disimpan di `localStorage` dengan nama `jwtToken`, lalu browser menuju halaman katalog. Jika login gagal, pesan kesalahan tampil dan token tidak disimpan.

## Langkah 8: Kirim Bearer Token dari Halaman Katalog

Di `frontend/index.html`, tambahkan tombol logout pada header:

```html
<button id="logoutButton" class="button quiet" type="button">Keluar</button>
```

Di `frontend/app.js`, gunakan helper berikut untuk request ke API. Jika file sudah memiliki `requestApi`, ganti isi helper tersebut:

```javascript
async function requestApi(url, options = {}) {
    const headers = new Headers(options.headers || {});
    const token = localStorage.getItem('jwtToken');
    if (token) headers.set('Authorization', `Bearer ${token}`);

    const response = await fetch(url, { ...options, headers });
    if (response.status === 401) {
        localStorage.removeItem('jwtToken');
        window.location.replace('login.html');
        throw new Error('Sesi login tidak valid atau sudah berakhir.');
    }
    if (response.ok) {
        return response.status === 204 ? null : response.json();
    }

    let message = `Permintaan gagal (HTTP ${response.status}).`;
    try {
        const body = await response.json();
        if (typeof body.error === 'string') {
            message = body.error;
        } else {
            const validationMessages = Object.values(body).filter(value => typeof value === 'string');
            if (validationMessages.length > 0) message = validationMessages.join(' ');
        }
    } catch {
        // Respons non-JSON tetap menggunakan pesan status HTTP.
    }
    throw new Error(message);
}
```

Pastikan semua operasi produk menggunakan helper ini, bukan `fetch` langsung:

```javascript
// GET
const products = await requestApi(API_URL);

// POST
await requestApi(API_URL, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(productData)
});

// PUT
await requestApi(`${API_URL}/${encodeURIComponent(id)}`, {
    method: 'PUT',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(productData)
});

// DELETE
await requestApi(`${API_URL}/${encodeURIComponent(id)}`, { method: 'DELETE' });
```

Helper menambahkan header `Authorization` pada semua method. Jika server membalas `401`, token dihapus dan browser dikembalikan ke login. Status `403` tidak menghapus token: artinya pengguna sudah terautentikasi tetapi tidak memiliki izin.

Tambahkan handler logout dan perlindungan halaman katalog di bagian bawah `app.js`:

```javascript
document.getElementById('logoutButton').addEventListener('click', () => {
    localStorage.removeItem('jwtToken');
    window.location.replace('login.html');
});

if (localStorage.getItem('jwtToken')) {
    loadProducts();
} else {
    window.location.replace('login.html');
}
```

Logout menghapus token di browser. Karena server menggunakan JWT stateless, token yang sudah disalin masih dapat digunakan sampai expiry; logout pada lab ini bukan mekanisme pencabutan token di server.

## Langkah 9: Jalankan Aplikasi

1. Pastikan secret sudah dimuat pada terminal PowerShell yang sama.
2. Dari root proyek, jalankan backend:

```powershell
.\mvnw.cmd spring-boot:run
```

3. Jalankan Live Server dari root proyek dan buka:

```text
http://localhost:5500/frontend/login.html
```

Jika Live Server memakai port berbeda, gunakan port yang ditampilkan VS Code. Jangan membuka halaman dengan klik dua kali file karena origin dan penyimpanan browser bisa berbeda.

## Langkah 10: Uji Login dan Endpoint

### Uji lewat browser

1. Masuk dengan `admin` / `password123`. Browser harus berpindah ke `index.html`.
2. Buka DevTools > Application > Local Storage. Pastikan key `jwtToken` berisi token.
3. Buka DevTools > Network, pilih request `/api/products`, lalu periksa Request Headers. Harus ada `Authorization: Bearer ...`.
4. Coba tambah, edit, dan hapus produk. Semua operasi harus berhasil selama token valid.
5. Klik **Keluar**. Token hilang dan browser kembali ke halaman login.
6. Setelah logout, buka langsung halaman katalog. Browser harus mengalihkan kembali ke login.

### Uji API dengan Postman

Buat environment bernama `Catalog API`, lalu tambahkan variable:

| Variable | Initial value |
| --- | --- |
| `baseUrl` | `http://localhost:8081` |
| `jwtToken` | (kosongkan) |

Pilih environment `Catalog API` saat menjalankan request. Semua request berikut memakai `{{baseUrl}}`.

#### 1. Pastikan API produk menolak request anonim

1. Buat request `GET {{baseUrl}}/api/products`.
2. Pada tab **Authorization**, pilih **No Auth**.
3. Klik **Send**.
4. Hasil yang benar adalah `401 Unauthorized`.

Ulangi dengan token palsu: pilih **Bearer Token**, isi token dengan `token-palsu`, lalu kirim lagi. Hasilnya tetap harus `401`.

#### 2. Login dan simpan token otomatis

1. Buat request `POST {{baseUrl}}/api/auth/login`.
2. Pada tab **Body**, pilih **raw** lalu tipe **JSON**. Masukkan:

```json
{
  "username": "admin",
  "password": "password123"
}
```

3. Pada tab **Scripts** > **Post-response**, simpan token dari response ke environment:

```javascript
pm.test("Login berhasil", function () {
    pm.response.to.have.status(200);
});

pm.environment.set("jwtToken", pm.response.json().token);
```

4. Klik **Send**. Response harus `200 OK`, berisi `token` dan `tokenType: "Bearer"`. Buka environment untuk memastikan `jwtToken` sudah terisi.
5. Untuk menguji kredensial salah, ubah password, kirim ulang, dan pastikan response `401`. Jangan menyimpan token dari response gagal.

#### 3. Akses API produk dengan token

1. Buat request `GET {{baseUrl}}/api/products`.
2. Pada tab **Authorization**, pilih **Bearer Token** dan isi token dengan `{{jwtToken}}`.
3. Klik **Send**. Response harus `200 OK` berisi daftar produk.

Gunakan pengaturan Authorization yang sama untuk operasi tulis berikut. Jika memakai Postman Collection, pengaturan Bearer Token dapat dipasang di tingkat collection dan request diatur ke **Inherit auth from parent**.

| Method | URL | JSON Body | Hasil yang diharapkan |
| --- | --- | --- | --- |
| `POST` | `{{baseUrl}}/api/products` | `{"id":"PRD01","name":"Produk Uji Auth","price":25000}` | `201 Created` |
| `PUT` | `{{baseUrl}}/api/products/PRD01` | `{"name":"Produk Uji Auth Edit","price":30000}` | `200 OK` |
| `DELETE` | `{{baseUrl}}/api/products/PRD01` | Tidak ada body | `204 No Content` |

Jika ID `PRD01` sudah digunakan, pilih ID lain. Setelah pengujian, kirim ulang GET untuk memastikan produk sudah dihapus.

> Catatan: Postman berguna untuk memeriksa endpoint, header Authorization, body, dan status HTTP. Postman tidak menerapkan kebijakan CORS browser. Untuk menguji CORS, buka frontend lewat Live Server dan periksa tab **Network** pada DevTools browser.

## Troubleshooting

| Gejala | Penyebab umum | Perbaikan |
| --- | --- | --- |
| Aplikasi gagal start dengan `Could not resolve placeholder 'JWT_SECRET'` | Environment variable belum dimuat pada terminal | Jalankan blok PowerShell pembuatan/pemuatan secret, lalu start ulang backend dari terminal yang sama. |
| Error `WeakKeyException` | Secret bukan Base64 valid atau hasil decode kurang dari 32 byte | Gunakan secret 32 byte yang dibuat pada Langkah 2; jangan mengetik teks biasa sebagai secret. |
| Login membalas `401` | Username/password tidak cocok | Untuk konfigurasi latihan, gunakan `admin` dan `password123`. |
| Produk selalu membalas `401` setelah login | Header tidak dikirim, token lama, atau secret berubah | Periksa `Authorization: Bearer ...`, login ulang, dan pastikan secret sama dengan saat token dibuat. |
| Browser menampilkan CORS error saat login | `AuthController` tidak mengizinkan origin frontend | Tambahkan `@CrossOrigin(origins = "*")` pada `AuthController` dan `ProductController`, pastikan `.cors(...)` aktif, lalu restart backend. |
| API mengalihkan ke `/login` dengan `302` | Yang berjalan mungkin aplikasi lama atau port yang salah | Hentikan instance lama, cek `server.port`, lalu jalankan ulang aplikasi ini. API REST yang dikonfigurasi di lab mengembalikan `401`, bukan redirect. |

## Catatan Keamanan

- `localStorage` dipakai untuk latihan agar token mudah diperiksa lewat DevTools. JavaScript pada origin yang sama dapat membacanya, jadi XSS berisiko mencuri token. Aplikasi produksi perlu mempertimbangkan cookie `HttpOnly`, `Secure`, dan `SameSite` serta mitigasi XSS.
- Username dan password masih hardcoded dan tidak memakai password hashing atau tabel pengguna. Ganti dengan autentikasi pengguna tersimpan dan password hashing sebelum penggunaan nyata.
- Secret harus dirahasiakan dan dikelola di environment/secret manager, bukan ditulis di repository.
- CORS `*` dan `anyRequest().permitAll()` untuk route lain hanya untuk ruang lingkup lab ini. Atur origin dan authorization per route untuk aplikasi sebenarnya.
- Logout menghapus token dari browser, bukan mencabut JWT di server. Token tetap valid sampai kedaluwarsa.
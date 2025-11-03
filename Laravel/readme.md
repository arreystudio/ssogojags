# 🔐 Integrasi Login SSO GOJAGS di Laravel

Dokumentasi ini menjelaskan langkah-langkah untuk mengintegrasikan login SSO (Single Sign-On) menggunakan sistem **GOJAGS** di aplikasi Laravel Anda.

---

## 📌 Prasyarat

- Aplikasi Laravel
- Akun GOJAGS (admin)
- Composer sudah terpasang
- PHP versi ≥ 7.4

---

## 🧾 Langkah-Langkah Integrasi

### 1. 📝 Daftarkan Aplikasi ke Admin GOJAGS

Hubungi admin GOJAGS dan berikan informasi berikut:

- **Nama Aplikasi**  
- **Redirect URI**  
  Contoh: `http://localhost:8000/callback-gojags`

> Redirect URI ini adalah endpoint yang akan dipanggil oleh GOJAGS setelah proses login berhasil.

---

### 2. 📬 Terima Konfigurasi dari Admin

Admin akan memberikan:

- `UUID` → Digunakan sebagai **Client ID**
- `JWT Secret` → Digunakan sebagai **Client Secret**

---

### 3. 🔐 Simpan Konfigurasi di `.env`

Tambahkan konfigurasi berikut ke dalam file `.env` Anda (jangan disimpan di `public_html` atau `www`):

```
JWT_SECRET=zxcvbnmm

GOJAGS_CLIENT_ID=b63cd536-ecdf-491d-9f4a-e2a4d9512345
GOJAGS_OAUTH_URI=https://gojags.web.bps.go.id/auth/client
GOJAGS_REDIRECT_URI=http://localhost:8000/callback-gojags
```

---

### 4. 📦 Install JWT Library

```
composer require firebase/php-jwt
```

---

### 5. 🛠 Buat Helper JWT

**Path**: `app/Helpers/JwtHelper.php`

```php
<?php

namespace App\Helpers;

use Firebase\JWT\JWT;
use Firebase\JWT\Key;

class JwtHelper
{
    public static function generateToken($user)
    {
        $payload = [
            'iss' => env('APP_URL'),
            'sub' => $user->id,
            'email' => $user->email,
            'name' => $user->name,
            'iat' => time(),
            'exp' => time() + 3600,
        ];

        return JWT::encode($payload, env('JWT_SECRET'), 'HS256');
    }

    public static function validateToken($token)
    {
        try {
            return JWT::decode($token, new Key(env('JWT_SECRET'), 'HS256'));
        } catch (\Exception $e) {
            return false;
        }
    }
}
```

---

### 6. 🔘 Buat Tombol Login

Tambahkan kode berikut di halaman login, silahkan sesuaikan tampilannya:

```html
<div class="row">
    <div class="mb-2 col-12">
        <a href="/gojags/sso/sso" class="btn btn-primary btn-block">
            <span class="mr-2 fas fa-user-circle"></span>Login dengan SSO BPS
        </a>
    </div>
    <div class="col-12">
        <a href="/gojags/sso/google" class="btn btn-info btn-block">
            <span class="mr-2 fas fa-user-circle"></span>Login dengan Google
        </a>
    </div>
</div>
```

---

### 7. 🛣 Tambahkan Route untuk Redirect

Tambahkan route berikut ke dalam `routes/web.php`:

```php
Route::get('/gojags/sso/{realm}', [\App\Http\Controllers\Auth\LoginController::class, 'redirectGojags']);
```

---

### 8. 🔄 Tambahkan Fungsi Redirect di Controller

```php
use Illuminate\Support\Str;

public function redirectGojags($realm): \Illuminate\Http\RedirectResponse
{
    $uuid = env('GOJAGS_CLIENT_ID');
    $state = Str::random(16);

    session(['oauth_state' => $state]);

    $url = env('GOJAGS_OAUTH_URI') . '?' . http_build_query([
        'uuid' => $uuid,
        'state' => $state,
        'realm' => $realm,
    ]);

    return redirect()->away($url);
}
```

### 📄 Penjelasan Per Baris Kode

| Baris Kode | Penjelasan |
|------------|------------|
| `use Illuminate\Support\Str;` | Mengimpor class `Str` dari Laravel, digunakan untuk menghasilkan string acak. |
| `$uuid = env('GOJAGS_CLIENT_ID');` | Mengambil `Client ID` (UUID) dari file `.env`, yang diberikan oleh admin GOJAGS. |
| `$state = Str::random(16);` | Membuat string acak sepanjang 16 karakter sebagai `state`, berfungsi untuk keamanan (mencegah serangan CSRF). |
| `session(['oauth_state' => $state]);` | Menyimpan nilai `state` ke dalam session agar bisa divalidasi saat proses callback dari GOJAGS. |
| `$url = env('GOJAGS_OAUTH_URI') . '?' . http_build_query([...]);` | Menyusun URL login GOJAGS dengan query parameter: `uuid`, `state`, dan `realm`. |
| `return redirect()->away($url);` | Mengalihkan pengguna ke URL login GOJAGS untuk melakukan proses autentikasi. |

---

### 9. 🧭 Buat Route Callback

```php
Route::get('/callback-gojags', [\App\Http\Controllers\Auth\LoginController::class, 'callbackGojags']);
```

---

### 10. 🔑 Proses Callback & Autentikasi

```php
use App\Helpers\JwtHelper;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;
use App\Models\User;

public function callbackGojags(Request $request) {
    $token = $request->query('token');
    $state = $request->query('state');
    $storedState = session('oauth_state');

    if (!$token) {
        return response()->json(['error' => 'Token missing'], 401);
    }

    if (!$state || $state !== $storedState) {
        return response()->json(['error' => 'Invalid or missing state'], 403);
    }

    session()->forget('oauth_state');

    $userData = JwtHelper::validateToken($token);

    if (!$userData) {
        return response()->json(['error' => 'Invalid token'], 401);
    }

    $user = User::where('email', $userData->email)->first();

    Auth::login($user);

    return redirect()->route('home');
}
```

### 📄 Penjelasan Per Baris Kode `callbackGojags`

| Baris Kode | Penjelasan |
|------------|------------|
| `use App\Helpers\JwtHelper;` | Mengimpor helper `JwtHelper` untuk memvalidasi token JWT yang diterima dari GOJAGS. |
| `use Illuminate\Http\Request;` | Mengimpor class `Request` untuk menangani data permintaan HTTP. |
| `use Illuminate\Support\Facades\Auth;` | Mengimpor facade `Auth` untuk proses login pengguna di Laravel. |
| `use App\Models\User;` | Mengimpor model `User` untuk mencari pengguna di database berdasarkan email. |

#### Fungsi `callbackGojags`

| Baris Kode | Penjelasan |
|------------|------------|
| `$token = $request->query('token');` | Mengambil parameter `token` dari query string yang dikirim GOJAGS. |
| `$state = $request->query('state');` | Mengambil parameter `state` dari query string. |
| `$storedState = session('oauth_state');` | Mengambil nilai `state` yang disimpan sebelumnya di session saat redirect. |
| `if (!$token) { ... }` | Mengecek apakah `token` tidak tersedia. Jika tidak ada, balas error 401 (Unauthorized). |
| `if (!$state || $state !== $storedState) { ... }` | Memastikan nilai `state` valid dan sama dengan yang disimpan. Jika tidak, balas error 403 (Forbidden). |
| `session()->forget('oauth_state');` | Menghapus `state` dari session setelah validasi selesai, sebagai langkah keamanan. |
| `$userData = JwtHelper::validateToken($token);` | Memvalidasi token JWT dan mengembalikan data pengguna (email, nama, nip, dsb). |
| `if (!$userData) { ... }` | Jika token tidak valid, balas error 401. |
| `$user = User::where('email', $userData->email)->first();` | Mencari user di database berdasarkan email yang ada di dalam token. |
| `Auth::login($user);` | Melakukan login Laravel ke user yang ditemukan. |
| `return redirect()->route('home');` | Mengarahkan user ke halaman utama aplikasi setelah login sukses. |

---

### ✅ Data yang Bisa Diakses dari Token

Setelah token berhasil divalidasi, Anda bisa mengakses data berikut:

```php
$userData->sub          // User ID
$userData->email        // Email
$userData->name         // Nama
$userData->nip          // NIP (jika tersedia)
$userData->unit_kerja   // ID Unit Kerja
```

---

## 🧪 Tips Testing

- Gunakan tools seperti [http://localhost:8000/callback-gojags?token=...](#) untuk debug
- Pastikan waktu server sesuai timezone Indonesia
- Gunakan `dd($userData)` untuk melihat struktur token

---

## 🔒 Keamanan

- Jangan simpan `.env` di folder publik
- Selalu validasi `state` saat callback
- Periksa `exp` (expiry) untuk validasi token

---

## 📞 Bantuan

Untuk bantuan lebih lanjut, silakan hubungi admin GOJAGS atau NOC Pusdiklat.

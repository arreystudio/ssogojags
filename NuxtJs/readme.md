
# 🔐 Integrasi Login SSO GOJAGS di Nuxt 3

Dokumentasi ini menjelaskan cara mengintegrasikan login SSO (Single Sign-On) menggunakan sistem **GOJAGS** di aplikasi **Nuxt.js versi 3 ke atas**.

---

## 📌 Prasyarat

- Nuxt.js 3+ sudah terpasang
- Akun GOJAGS (admin)
- Server backend (Node.js/Express, Laravel, dll) untuk menangani token dan autentikasi

---

## 🧾 Langkah-Langkah Integrasi

### 1. 📝 Daftarkan Aplikasi ke Admin GOJAGS

Hubungi admin GOJAGS dan sampaikan informasi berikut:

- **Nama Aplikasi**
- **Redirect URI**  
  Contoh: `http://localhost:3000/callback-gojags`

---

### 2. 📬 Terima Konfigurasi dari Admin

Admin akan memberikan informasi berikut:

- `UUID` → Digunakan sebagai **Client ID**
- `JWT Secret` → Digunakan untuk memverifikasi token (di sisi server)

---

### 3. 🌐 Konfigurasi Environment

Buat file `.env` (atau `.env.local`) di root project Nuxt Anda:

```
GOJAGS_CLIENT_ID=b63cd536-ecdf-491d-9f4a-e2a4d9512345
GOJAGS_OAUTH_URI=https://gojags.web.bps.go.id/auth/client
GOJAGS_REDIRECT_URI=http://localhost:3000/callback-gojags
```

Tambahkan variabel ini di Nuxt config `nuxt.config.ts`:

```ts
export default defineNuxtConfig({
  runtimeConfig: {
    public: {
      gojagsClientId: process.env.GOJAGS_CLIENT_ID,
      gojagsOauthUri: process.env.GOJAGS_OAUTH_URI,
      gojagsRedirectUri: process.env.GOJAGS_REDIRECT_URI
    }
  }
});
```

---

### 4. 🔘 Tambahkan Tombol Login

```vue
<template>
  <div>
    <button @click="redirectToSSO">Login dengan SSO GOJAGS</button>
  </div>
</template>

<script setup>
const config = useRuntimeConfig();

const redirectToSSO = () => {
  const state = crypto.randomUUID();
  localStorage.setItem('oauth_state', state);

  const url = `${config.gojagsOauthUri}?` + new URLSearchParams({
    uuid: config.gojagsClientId,
    state,
    realm: 'bps'
  });

  window.location.href = url;
}
</script>
```

---

### 5. 🧭 Buat Halaman Callback

Buat file `pages/callback-gojags.vue`:

```vue
<template>
  <div>Memproses login...</div>
</template>

<script setup>
import { useRouter, useRoute } from 'vue-router';

const router = useRouter();
const route = useRoute();

const token = route.query.token;
const state = route.query.state;
const storedState = localStorage.getItem('oauth_state');

if (!token || !state || state !== storedState) {
  alert('Login gagal atau tidak valid!');
} else {
  // Kirim token ke server untuk validasi & simpan sesi pengguna
  await fetch('/api/sso/callback', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ token })
  });

  localStorage.removeItem('oauth_state');
  router.push('/');
}
</script>
```

---

### 6. ⚙️ Endpoint Backend (Opsional)

Di server backend (Express, Laravel, dsb), buat endpoint `/api/sso/callback` untuk memverifikasi token dari GOJAGS dan login user.

Contoh (Node.js Express):

```js
const jwt = require('jsonwebtoken');

app.post('/api/sso/callback', (req, res) => {
  const { token } = req.body;

  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    // Simpan data user ke session/token sesuai kebutuhan
    res.status(200).json({ success: true });
  } catch (e) {
    res.status(401).json({ error: 'Invalid token' });
  }
});
```

---

## 🧪 Tips Testing

- Pastikan URL callback cocok dengan yang terdaftar di GOJAGS
- Gunakan `console.log` atau `dd()` untuk debugging token
- Cek waktu server agar tidak terjadi error expiry token

---

## 📞 Bantuan

Silakan hubungi admin GOJAGS atau NOC Pusdiklat jika memerlukan dukungan teknis.


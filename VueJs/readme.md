
# 🔐 Integrasi Login SSO GOJAGS di Vue 3

Dokumentasi ini menjelaskan cara mengintegrasikan login SSO (Single Sign-On) menggunakan sistem **GOJAGS** di aplikasi Vue 3 frontend.

---

## 📌 Prasyarat

- Aplikasi Vue 3 (Vite/Webpack)
- Backend (Node.js, Laravel, dll) yang sudah memiliki endpoint login SSO GOJAGS
- Akun GOJAGS dan konfigurasi `Client ID` (UUID)

---

## 🧾 Alur Integrasi

1. Frontend (Vue 3) mengarahkan user ke endpoint backend `/gojags/sso/sso`
2. Backend mengarahkan user ke halaman login GOJAGS
3. Setelah login sukses, GOJAGS akan mengirimkan token ke endpoint callback backend
4. Backend memverifikasi token dan login pengguna
5. Backend mengirimkan status login atau menyimpan session/token untuk digunakan frontend

---

## 📂 Struktur Folder (Contoh)

```
src/
│
├── components/
│   └── LoginWithSSO.vue
│
├── views/
│   └── LoginView.vue
│
└── main.js
```

---

## 🔘 Komponen Tombol Login (LoginWithSSO.vue)

```vue
<template>
  <button @click="loginWithSSO" class="btn btn-primary">
    🔐 Login dengan SSO BPS
  </button>
</template>

<script setup>
const loginWithSSO = () => {
  const realm = 'sso'; // Bisa juga 'google' jika multi-realm
  window.location.href = `/gojags/sso/${realm}`;
};
</script>
```

---

## 🔄 Tambahkan Route Backend di Vue Proxy (Vite)

Jika backend berbeda domain (misal frontend di port 5173 dan backend di 8000), tambahkan di `vite.config.js`:

```js
server: {
  proxy: {
    '/gojags': 'http://localhost:8000',
  },
}
```

---

## 🧪 Testing & Validasi

- Cek apakah tombol mengarahkan ke halaman login GOJAGS
- Setelah login, pastikan user berhasil diarahkan kembali ke aplikasi Anda
- Gunakan Vuex/Pinia/Composables untuk menyimpan status login (misal dari cookie, session, atau JWT)

---

## 💡 Tips Tambahan

- Gunakan library `vue-router` untuk redirect otomatis jika user sudah login
- Gunakan interceptor di `axios` untuk memeriksa session/jwt
- Backend harus mengatur CORS jika frontend dan backend beda domain

---

## 📞 Bantuan

Untuk bantuan lebih lanjut, silakan hubungi admin GOJAGS atau NOC Pusdiklat.


# 🔐 Integrasi Login SSO GOJAGS di Node.js

Dokumentasi ini menjelaskan langkah-langkah integrasi login Single Sign-On (SSO) dengan sistem **GOJAGS** di aplikasi Node.js Anda.

---

## 📌 Prasyarat

- Node.js ≥ 14
- Framework (contoh: Express.js)
- Akun GOJAGS (admin)
- Package manager seperti `npm` atau `yarn`

---

## 📝 1. Daftarkan Aplikasi ke Admin GOJAGS

Hubungi admin GOJAGS dan berikan:

- **Nama Aplikasi**
- **Redirect URI**  
  Contoh: `http://localhost:3000/callback-gojags`

---

## 📬 2. Terima Konfigurasi dari Admin

Anda akan menerima:

- `UUID` → Digunakan sebagai **Client ID**
- `JWT Secret` → Digunakan untuk memverifikasi token JWT dari GOJAGS

---

## 🔐 3. Simpan Konfigurasi di `.env`

```env
GOJAGS_CLIENT_ID=b63cd536-ecdf-491d-9f4a-e2a4d9512345
GOJAGS_OAUTH_URI=https://gojags.web.bps.go.id/auth/client
GOJAGS_REDIRECT_URI=http://localhost:3000/callback-gojags
GOJAGS_JWT_SECRET=zxcvbnmm
```

---

## 📦 4. Install Dependensi

```bash
npm install express jsonwebtoken dotenv express-session axios
```

---

## 🛠 5. Setup Helper JWT

**File:** `helpers/jwtHelper.js`

```js
const jwt = require('jsonwebtoken');

function validateToken(token) {
  try {
    return jwt.verify(token, process.env.GOJAGS_JWT_SECRET);
  } catch (err) {
    return null;
  }
}

module.exports = { validateToken };
```

---

## 🔄 6. Redirect ke GOJAGS

**Route:** `/gojags/sso/:realm`

```js
const express = require('express');
const router = express.Router();
const crypto = require('crypto');

router.get('/gojags/sso/:realm', (req, res) => {
  const state = crypto.randomBytes(8).toString('hex');
  req.session.oauth_state = state;

  const redirectUrl = `${process.env.GOJAGS_OAUTH_URI}?` +
    new URLSearchParams({
      uuid: process.env.GOJAGS_CLIENT_ID,
      state: state,
      realm: req.params.realm,
    }).toString();

  res.redirect(redirectUrl);
});

module.exports = router;
```

---

## 📥 7. Callback dari GOJAGS

**Route:** `/callback-gojags`

```js
const express = require('express');
const router = express.Router();
const { validateToken } = require('../helpers/jwtHelper');

router.get('/callback-gojags', (req, res) => {
  const { token, state } = req.query;
  const storedState = req.session.oauth_state;

  if (!token) return res.status(401).json({ error: 'Token missing' });
  if (!state || state !== storedState) return res.status(403).json({ error: 'Invalid state' });

  req.session.oauth_state = null;

  const userData = validateToken(token);
  if (!userData) return res.status(401).json({ error: 'Invalid token' });

  // Simpan ke session / cookie / login
  req.session.user = {
    email: userData.email,
    name: userData.name,
    nip: userData.nip,
  };

  res.redirect('/dashboard');
});

module.exports = router;
```

---

## 🧑‍💼 Data yang Bisa Diakses dari Token

```js
userData.sub          // ID Pengguna
userData.email        // Email
userData.name         // Nama Lengkap
userData.nip          // NIP
userData.unit_kerja   // ID Unit Kerja
```

---

## 🧪 Tips Testing

- Gunakan console.log untuk melihat hasil `userData`
- Pastikan waktu server sesuai zona Indonesia
- Jalankan dengan mode development

---

## 🔒 Keamanan

- Simpan `.env` di luar direktori publik
- Selalu validasi `state` sebelum memproses token
- Periksa `exp` dalam payload JWT

---

## 📞 Kontak Bantuan

Jika butuh bantuan lebih lanjut, silakan hubungi admin GOJAGS atau tim NOC Pusdiklat BPS.

---

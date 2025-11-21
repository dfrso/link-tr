# ⚡ Quick Start Guide - LinkTree Clone

Panduan cepat untuk memulai menggunakan aplikasi LinkTree Clone Anda!

## 🚀 Langkah-Langkah Cepat

### 1️⃣ Pastikan Dependencies Sudah Terinstall

```bash
pnpm install
```

### 2️⃣ Jalankan Development Server

```bash
pnpm dev
```

Aplikasi akan otomatis terbuka di browser: `http://localhost:3000`

### 3️⃣ Edit Profil Anda

Buka file `src/data/profile.js` dan ubah:

```javascript
export const profileData = {
  username: '@username_anda',           // ← Ubah ini
  avatar: 'URL_GAMBAR_ANDA',            // ← Ubah ini
  bio: 'Deskripsi anda',                // ← Ubah ini
  links: [
    {
      id: 1,
      title: 'Judul Link',              // ← Ubah ini
      url: 'https://link-anda.com',     // ← Ubah ini
      icon: '🔗'                         // ← Ubah ini
    }
  ]
}
```

### 4️⃣ Simpan & Lihat Perubahan

Setiap kali Anda save file, browser akan otomatis refresh! ✨

## 🎨 Kustomisasi Cepat

### Ubah Warna Background

Edit `src/style.css` baris 8-9:

```css
--bg-gradient-start: #822294;  /* Warna awal */
--bg-gradient-end: #E935F8;    /* Warna akhir */
```

**Rekomendasi Warna:**
- Biru: `#2193b0` → `#6dd5ed`
- Pink: `#f857a6` → `#ff5858`
- Hijau: `#11998e` → `#38ef7d`
- Ungu: `#667eea` → `#764ba2`

### Ubah Style Button

Edit `src/style.css` baris 16-17:

```css
--button-bg: transparent;              /* Background button */
--button-border: rgba(255, 255, 255, 0.5);  /* Border button */
```

## 📱 Menambah Link Baru

Di `src/data/profile.js`, tambahkan di array `links`:

```javascript
{
  id: 5,  // Nomor urut baru
  title: 'Instagram',
  url: 'https://instagram.com/username',
  icon: '📸'
}
```

## 🌐 Upload Avatar

**Cara Termudah - Imgur:**

1. Buka https://imgur.com
2. Klik "New post"
3. Upload gambar anda
4. Klik kanan pada gambar → "Copy image address"
5. Paste URL di `profile.js`

```javascript
avatar: 'https://i.imgur.com/abc123.jpg',
```

## 🏗️ Build untuk Production

Jika sudah siap untuk deploy:

```bash
pnpm build
```

Hasilnya ada di folder `dist/` - siap untuk di-deploy!

## 🚀 Deploy Gratis

### Vercel (Recommended)

1. Push code ke GitHub
2. Buka https://vercel.com
3. Import repository
4. Deploy! (Gratis & otomatis)

### Netlify

1. Buka https://netlify.com
2. Drag & drop folder `dist/`
3. Selesai!

## 🎯 Checklist Sebelum Deploy

- [ ] Username sudah diubah
- [ ] Avatar sudah diganti
- [ ] Bio sudah ditulis
- [ ] Semua link sudah benar
- [ ] Warna sudah disesuaikan
- [ ] Test semua link berfungsi
- [ ] Build production berhasil

## 📚 Dokumentasi Lengkap

- **README.md** - Dokumentasi teknis lengkap
- **CUSTOMIZATION_GUIDE.md** - Panduan kustomisasi detail
- **QUICK_START.md** - File ini! Panduan cepat

## 🆘 Butuh Bantuan?

### Aplikasi tidak jalan?

```bash
# Hapus node_modules dan install ulang
rm -rf node_modules pnpm-lock.yaml
pnpm install
pnpm dev
```

### Port 3000 sudah dipakai?

Edit `vite.config.js`:

```javascript
server: {
  port: 3001,  // Ubah ke port lain
}
```

### Avatar tidak muncul?

- Pastikan URL gambar bisa diakses publik
- Coba gunakan Imgur atau hosting lain
- Cek tidak ada typo di URL

## 💡 Tips Cepat

1. **Live Preview**: Setiap perubahan langsung terlihat di browser
2. **Hot Reload**: Tidak perlu manual refresh
3. **Console**: Buka DevTools (F12) untuk lihat error
4. **Mobile Test**: Klik icon mobile di DevTools
5. **Share**: Copy URL localhost untuk test di device lain (same network)

## 🎨 Inspirasi

### Tema Warna Populer

**Vibrant Sunrise** 🌅
```css
--bg-gradient-start: #ff6b6b;
--bg-gradient-end: #feca57;
```

**Ocean Breeze** 🌊
```css
--bg-gradient-start: #00d2ff;
--bg-gradient-end: #3a7bd5;
```

**Purple Dream** 💜
```css
--bg-gradient-start: #a8edea;
--bg-gradient-end: #fed6e3;
```

**Dark Knight** 🌙
```css
--bg-gradient-start: #0f0c29;
--bg-gradient-end: #302b63;
```

### Icon Emoji Populer

Copy paste emoji ini untuk icon link:

```
🌐 Website
📸 Instagram  
🎬 YouTube
🎵 TikTok
💬 WhatsApp/LINE
📧 Email
🛍️ Shop
🎮 Gaming
📝 Blog
💼 LinkedIn
🎨 Portfolio
📱 App Store
⚡ Important Link
🔗 Other Link
```

## ✅ Langkah Selanjutnya

1. ✨ Kustomisasi profil anda
2. 🎨 Pilih warna favorit
3. 🔗 Tambahkan semua link
4. 📱 Test di mobile
5. 🚀 Deploy ke internet
6. 📢 Share link anda!

---

**Selamat membuat link-in-bio anda! 🎉**

Jika ada pertanyaan, cek file **CUSTOMIZATION_GUIDE.md** untuk panduan lebih detail.


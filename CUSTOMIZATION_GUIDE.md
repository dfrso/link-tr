# 📝 Panduan Kustomisasi LinkTree Clone

Panduan lengkap untuk mengkustomisasi aplikasi LinkTree Clone Anda.

## 🎨 1. Mengubah Profil

### Lokasi File
Buka file: `src/data/profile.js`

### Contoh Perubahan

```javascript
export const profileData = {
  // Ubah username Anda
  username: '@nama_anda',
  
  // Ganti dengan URL avatar Anda
  // Bisa dari: Imgur, Cloudinary, atau hosting lainnya
  avatar: 'https://i.imgur.com/your-image.jpg',
  
  // Tulis bio Anda (bisa multi-line dengan \n)
  bio: 'Welcome to my links! 🎉\nFind all my content here',
  
  // Daftar link Anda
  links: [
    {
      id: 1,
      title: 'Website Saya',
      url: 'https://yourwebsite.com',
      icon: '🌐' // Emoji sebagai icon
    },
    {
      id: 2,
      title: 'Instagram',
      url: 'https://instagram.com/username',
      icon: '📸'
    },
    {
      id: 3,
      title: 'YouTube',
      url: 'https://youtube.com/@username',
      icon: '🎬'
    }
    // Tambahkan link sebanyak yang Anda mau!
  ]
}
```

## 🎨 2. Mengubah Warna & Tema

### Lokasi File
Buka file: `src/style.css`

### Ubah Gradient Background

```css
:root {
  /* Warna awal gradient */
  --bg-gradient-start: #822294;  /* Ubah sesuai keinginan */
  
  /* Warna akhir gradient */
  --bg-gradient-end: #E935F8;    /* Ubah sesuai keinginan */
}
```

### Contoh Tema Alternatif

#### Tema Biru Ocean 🌊
```css
:root {
  --bg-gradient-start: #2193b0;
  --bg-gradient-end: #6dd5ed;
}
```

#### Tema Sunset 🌅
```css
:root {
  --bg-gradient-start: #f83600;
  --bg-gradient-end: #f9d423;
}
```

#### Tema Forest 🌲
```css
:root {
  --bg-gradient-start: #134e5e;
  --bg-gradient-end: #71b280;
}
```

#### Tema Dark Mode 🌙
```css
:root {
  --bg-gradient-start: #232526;
  --bg-gradient-end: #414345;
}
```

### Ubah Warna Text

```css
:root {
  --text-primary: #ffffff;      /* Warna text utama */
  --text-secondary: rgba(255, 255, 255, 0.9);  /* Warna text sekunder */
}
```

### Ubah Style Button

```css
:root {
  --button-bg: transparent;      /* Background button */
  --button-border: rgba(255, 255, 255, 0.5);  /* Warna border */
  --button-hover: rgba(255, 255, 255, 0.1);   /* Warna saat hover */
  --border-radius: 28px;         /* Kelengkungan sudut */
}
```

#### Contoh Button Styles

**Filled Button:**
```css
:root {
  --button-bg: rgba(255, 255, 255, 0.2);
  --button-border: transparent;
}
```

**Shadow Button:**
```css
:root {
  --button-bg: rgba(255, 255, 255, 0.1);
  --shadow: 0 8px 16px rgba(0, 0, 0, 0.2);
}
```

**Square Button:**
```css
:root {
  --border-radius: 8px;  /* Sudut lebih kotak */
}
```

## 🖼️ 3. Mengubah Avatar

### Upload Avatar

1. **Menggunakan Imgur:**
   - Buka https://imgur.com
   - Upload gambar
   - Klik kanan → Copy image address
   - Paste URL di `profile.js`

2. **Menggunakan Cloudinary:**
   - Buka https://cloudinary.com
   - Upload gambar
   - Copy URL public
   - Paste di `profile.js`

3. **Menggunakan GitHub:**
   - Upload ke repository GitHub
   - Klik "Raw" pada gambar
   - Copy URL
   - Paste di `profile.js`

### Ukuran Avatar Rekomendasi
- Minimal: 200x200 px
- Optimal: 400x400 px
- Format: JPG, PNG, WEBP

## 🔗 4. Menambah atau Mengurangi Link

### Menambah Link Baru

Di file `src/data/profile.js`:

```javascript
links: [
  // Link yang sudah ada...
  
  // Tambahkan link baru:
  {
    id: 5,  // ID unik, increment dari yang terakhir
    title: 'TikTok',
    url: 'https://tiktok.com/@username',
    icon: '🎵'
  }
]
```

### Menghapus Link

Hapus object link yang tidak diinginkan:

```javascript
links: [
  // Hapus link ini jika tidak diperlukan
  // {
  //   id: 3,
  //   title: 'LINE@',
  //   url: 'https://lin.ee/yN4hZ8s',
  //   icon: '💬'
  // },
  
  // Link lainnya tetap ada...
]
```

## 📱 5. Emoji Icons

Gunakan emoji sebagai icon untuk link Anda:

- 🌐 Website
- 📸 Instagram
- 🎬 YouTube
- 🎵 TikTok / Music
- 💬 Chat / LINE
- 📧 Email
- 🛍️ Shop / Store
- 📱 App
- 🎨 Portfolio
- 📝 Blog
- 🎮 Gaming
- 💼 Business
- 🎓 Education
- ⚡ Quick Link

Copy emoji dari: https://emojipedia.org/

## ⚙️ 6. Pengaturan Lanjutan

### Mengubah Port Development Server

Di file `vite.config.js`:

```javascript
export default defineConfig({
  plugins: [vue()],
  server: {
    port: 3000,  // Ubah ke port yang Anda inginkan
    open: true   // Auto-open browser
  }
})
```

### Menonaktifkan Auto-Open Browser

```javascript
server: {
  port: 3000,
  open: false  // Browser tidak otomatis terbuka
}
```

## 🚀 7. Deploy ke Production

### Build Project

```bash
pnpm build
```

Folder `dist/` akan berisi file production-ready.

### Deploy Options

1. **Vercel** (Recommended)
   - Push ke GitHub
   - Import repository di vercel.com
   - Auto-deploy!

2. **Netlify**
   - Drag & drop folder `dist/`
   - Atau connect dengan GitHub

3. **GitHub Pages**
   - Push folder `dist/` ke branch `gh-pages`
   - Enable di repository settings

## 📸 8. Tips & Tricks

### Optimasi Gambar Avatar
- Compress gambar menggunakan TinyPNG.com
- Gunakan format WEBP untuk performa lebih baik
- Ukuran file ideal: < 100KB

### SEO Tips
- Gunakan username yang memorable
- Bio yang deskriptif dan menarik
- Link dengan judul yang jelas

### Performance
- Jangan terlalu banyak link (max 10-15)
- Gunakan external image hosting
- Compress assets sebelum build

## ❓ Troubleshooting

### Avatar tidak muncul?
- Pastikan URL avatar bisa diakses public
- Cek CORS policy dari hosting gambar
- Gunakan hosting yang support hotlinking

### Warna tidak berubah?
- Clear browser cache (Ctrl + F5)
- Pastikan syntax CSS benar
- Restart dev server

### Link tidak berfungsi?
- Pastikan URL lengkap dengan `https://`
- Cek tidak ada typo di URL
- Test URL di browser terlebih dahulu

## 💡 Inspirasi Desain

Cek gradient dari:
- https://uigradients.com
- https://webgradients.com
- https://cssgradient.io

---

**Selamat Berkreasi! 🎨✨**


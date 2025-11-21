# LinkTree Clone - Vue.js

Clone dari LinkTree yang dibuat menggunakan Vue.js 3 dan Vite, dengan package manager pnpm.

## 🚀 Features

- ✨ Desain modern dan responsif
- 🎨 Gradient background yang menarik
- 💫 Animasi smooth pada komponen
- 📱 Mobile-friendly
- 🔗 Tombol link dengan hover effects
- 👤 Profile header dengan avatar
- 🎯 Share functionality
- ⚡ Fast refresh dengan Vite

## 📋 Prerequisites

- Node.js (v18 atau lebih tinggi)
- pnpm (package manager)

## 🛠️ Instalasi

1. Install dependencies:
```bash
pnpm install
```

2. Jalankan development server:
```bash
pnpm dev
```

3. Buka browser dan akses:
```
http://localhost:3000
```

## 📦 Build untuk Production

```bash
pnpm build
```

File production akan tersimpan di folder `dist/`.

## 👀 Preview Production Build

```bash
pnpm preview
```

## 🎨 Kustomisasi

### Mengubah Data Profil

Edit file `src/data/profile.js` untuk mengubah:
- Username
- Avatar URL
- Bio
- Links
- Theme colors

Contoh:
```javascript
export const profileData = {
  username: '@username_anda',
  avatar: 'URL_AVATAR_ANDA',
  bio: 'Bio anda disini',
  links: [
    {
      id: 1,
      title: 'Judul Link',
      url: 'https://example.com',
      icon: '🔗'
    }
  ]
}
```

### Mengubah Tema Warna

Edit CSS variables di `src/style.css`:
```css
:root {
  --bg-gradient-start: #822294;
  --bg-gradient-end: #E935F8;
  --text-primary: #ffffff;
  /* ... */
}
```

## 📁 Struktur Project

```
link-tr/
├── src/
│   ├── components/
│   │   ├── ProfileHeader.vue   # Komponen header profil
│   │   ├── LinkButton.vue       # Komponen tombol link
│   │   └── Footer.vue           # Komponen footer
│   ├── data/
│   │   └── profile.js           # Data profil & links
│   ├── App.vue                  # Komponen utama
│   ├── main.js                  # Entry point
│   └── style.css                # Global styles
├── index.html
├── vite.config.js
└── package.json
```

## 🔧 Tech Stack

- **Vue.js 3** - Progressive JavaScript Framework
- **Vite** - Next Generation Frontend Tooling
- **pnpm** - Fast, disk space efficient package manager
- **CSS3** - Styling dengan animations & transitions

## 📱 Responsive Design

Aplikasi ini sudah responsive dan akan beradaptasi dengan baik di:
- 📱 Mobile devices (< 768px)
- 💻 Tablets & Desktop (>= 768px)

## ✨ Fitur Komponen

### ProfileHeader
- Avatar dengan border dan shadow
- Username dengan typography yang jelas
- Bio dengan multi-line support
- Hover effects pada avatar

### LinkButton
- Outline button style
- Smooth hover animations
- External link indicator (arrow)
- Icon support (emoji)
- Staggered animation entrance

### Footer
- Social links
- Privacy & Report links
- Minimalist design

## 🎯 To-Do List (Future Enhancements)

- [ ] Admin panel untuk edit profil
- [ ] Analytics tracking
- [ ] Theme switcher (light/dark mode)
- [ ] Social media icons
- [ ] Link statistics
- [ ] Custom domain support
- [ ] QR Code generator

## 📝 License

MIT License - Silakan gunakan untuk keperluan pribadi atau komersial.

## 👨‍💻 Author

Dibuat dengan ❤️ menggunakan Vue.js

## 🤝 Contributing

Pull requests are welcome! Untuk perubahan besar, silakan buka issue terlebih dahulu.

---

**Happy Coding! 🚀**


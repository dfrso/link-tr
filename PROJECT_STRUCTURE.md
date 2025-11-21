# 📁 Struktur Project - LinkTree Clone

Penjelasan lengkap struktur file dan folder dalam project ini.

## 🌳 Tree Structure

```
link-tr/
│
├── 📄 index.html              # Entry point HTML
├── 📄 vite.config.js          # Konfigurasi Vite
├── 📄 package.json            # Dependencies & scripts
├── 📄 pnpm-lock.yaml          # Lock file pnpm
├── 📄 .gitignore              # File yang diabaikan Git
│
├── 📁 .vscode/
│   └── extensions.json        # Rekomendasi VSCode extensions
│
├── 📁 src/                    # Source code utama
│   │
│   ├── 📄 main.js             # Entry point JavaScript
│   ├── 📄 style.css           # Global styles & CSS variables
│   ├── 📄 App.vue             # Komponen utama aplikasi
│   │
│   ├── 📁 components/         # Vue components
│   │   ├── ProfileHeader.vue  # Header dengan avatar & bio
│   │   ├── LinkButton.vue     # Tombol link individual
│   │   └── Footer.vue         # Footer aplikasi
│   │
│   └── 📁 data/               # Data & konfigurasi
│       └── profile.js         # Data profil & links
│
├── 📁 node_modules/           # Dependencies (auto-generated)
│
├── 📁 dist/                   # Build output (setelah pnpm build)
│
└── 📚 Documentation/
    ├── README.md              # Dokumentasi utama
    ├── QUICK_START.md         # Panduan quick start
    ├── CUSTOMIZATION_GUIDE.md # Panduan kustomisasi
    └── PROJECT_STRUCTURE.md   # File ini!
```

## 📄 Penjelasan File Penting

### 🔧 Configuration Files

#### `package.json`
```json
{
  "name": "link-tr",
  "scripts": {
    "dev": "vite",           // Jalankan dev server
    "build": "vite build",   // Build production
    "preview": "vite preview" // Preview build
  }
}
```

**Fungsi:** Menyimpan informasi project, dependencies, dan npm scripts.

#### `vite.config.js`
```javascript
export default defineConfig({
  plugins: [vue()],
  server: {
    port: 3000,
    open: true
  }
})
```

**Fungsi:** Konfigurasi Vite build tool dan development server.

#### `.gitignore`
```
node_modules
dist
*.local
```

**Fungsi:** Menentukan file/folder yang tidak di-track oleh Git.

---

### 🎯 Source Files

#### `src/main.js`
```javascript
import { createApp } from 'vue'
import './style.css'
import App from './App.vue'

createApp(App).mount('#app')
```

**Fungsi:** Entry point aplikasi, mount Vue app ke DOM.

**Flow:**
1. Import Vue createApp
2. Import global styles
3. Import App component
4. Create & mount app

---

#### `src/style.css`
```css
:root {
  --bg-gradient-start: #822294;
  --bg-gradient-end: #E935F8;
  /* ... CSS variables */
}
```

**Fungsi:** 
- Global styles
- CSS variables untuk theming
- Reset CSS
- Responsive breakpoints

**Isi Utama:**
- CSS Variables (theming)
- Body & HTML styles
- Global app container
- Media queries

---

#### `src/App.vue`
```vue
<template>
  <ProfileHeader />
  <LinkButton />
  <Footer />
</template>
```

**Fungsi:** Komponen root yang mengatur layout utama.

**Struktur:**
- Top bar (home & share buttons)
- Profile header
- Links container
- Footer

**State Management:**
- Mengimport `profileData`
- Handle share functionality
- Pass props ke child components

---

### 🧩 Components

#### `src/components/ProfileHeader.vue`

**Props:**
- `username` (String) - Username ditampilkan
- `avatar` (String) - URL gambar avatar
- `bio` (String) - Bio text

**Features:**
- Avatar dengan border & shadow
- Username typography
- Multi-line bio support
- Hover animation pada avatar
- Error handling untuk gambar

**Style:**
- Centered layout
- Fade-in animation
- Responsive sizing
- Professional spacing

---

#### `src/components/LinkButton.vue`

**Props:**
- `title` (String) - Judul link
- `url` (String) - URL tujuan
- `icon` (String) - Emoji icon

**Features:**
- External link (target="_blank")
- Hover effects
- Arrow indicator
- Icon support
- Staggered entrance animation

**Style:**
- Outline button style
- Smooth transitions
- Backdrop blur effect
- Scale animation on hover
- Responsive padding

**Animation:**
- Slide-in from bottom
- Staggered delay per item
- Hover lift effect
- Arrow slide on hover

---

#### `src/components/Footer.vue`

**Features:**
- Footer links (Privacy, Report)
- Powered by text
- Minimalist design

**Style:**
- Centered alignment
- Small font size
- Link hover effects
- Responsive spacing

---

### 📊 Data Files

#### `src/data/profile.js`

```javascript
export const profileData = {
  username: String,
  avatar: String (URL),
  bio: String,
  theme: Object,
  links: Array[
    {
      id: Number,
      title: String,
      url: String,
      icon: String
    }
  ]
}
```

**Fungsi:** Single source of truth untuk data profil.

**Keuntungan:**
- Easy to edit
- Centralized data
- Type-safe structure
- Reusable

---

## 🔄 Data Flow

```
profileData (profile.js)
    ↓
App.vue (import & pass as props)
    ↓
    ├→ ProfileHeader.vue (username, avatar, bio)
    ├→ LinkButton.vue (v-for each link)
    └→ Footer.vue (no props)
```

---

## 🎨 Styling Architecture

### Global Styles (`style.css`)
```css
:root {
  /* CSS Variables - Easy theming */
}

body {
  /* Base styles */
}

#app {
  /* App container */
}
```

### Component Styles (Scoped)
```vue
<style scoped>
/* Component-specific styles */
/* Tidak affect komponen lain */
</style>
```

**Benefits:**
- Isolated styles
- No naming conflicts
- Easy maintenance
- Reusable components

---

## 🚀 Build Process

### Development Mode
```bash
pnpm dev
```

**Process:**
1. Vite starts dev server
2. Hot Module Replacement (HMR) enabled
3. Instant updates on file save
4. Source maps for debugging

### Production Build
```bash
pnpm build
```

**Process:**
1. Vite bundles all files
2. Code minification
3. Asset optimization
4. Output to `dist/` folder

**Output Structure:**
```
dist/
├── index.html          # Minified HTML
├── assets/
│   ├── index-[hash].js # Bundled JavaScript
│   └── index-[hash].css # Bundled CSS
```

---

## 🎯 Component Hierarchy

```
App.vue (Root)
│
├── TopBar
│   ├── Home Button
│   └── Share Button
│
├── ProfileHeader
│   ├── Avatar
│   ├── Username
│   └── Bio
│
├── LinksContainer
│   └── LinkButton (multiple, v-for)
│       ├── Icon
│       ├── Title
│       └── Arrow
│
└── Footer
    ├── Footer Text
    └── Footer Links
```

---

## 📱 Responsive Breakpoints

```css
/* Mobile First Approach */

/* Mobile: Default (< 768px) */
@media (max-width: 768px) {
  /* Smaller padding, font-sizes */
}

/* Tablet & Desktop: (>= 768px) */
@media (min-width: 768px) {
  /* Larger spacing, font-sizes */
}
```

**Responsive Elements:**
- Avatar size
- Font sizes
- Padding & margins
- Button heights
- Container widths

---

## 🔌 Dependencies

### Production Dependencies
```json
{
  "vue": "^3.5.24"  // Vue.js framework
}
```

### Development Dependencies
```json
{
  "vite": "^7.2.2",               // Build tool
  "@vitejs/plugin-vue": "^6.0.2"  // Vue plugin for Vite
}
```

---

## 🛠️ Development Workflow

1. **Edit Code** → File di `src/`
2. **Auto Reload** → Browser refresh otomatis
3. **Check Console** → F12 untuk debug
4. **Test Mobile** → DevTools responsive mode
5. **Build** → `pnpm build` untuk production
6. **Deploy** → Upload `dist/` ke hosting

---

## 📝 File Naming Conventions

- **Vue Components:** PascalCase (`ProfileHeader.vue`)
- **JavaScript Files:** camelCase (`profile.js`)
- **CSS Files:** kebab-case (`style.css`)
- **Config Files:** kebab-case (`vite.config.js`)

---

## 🎓 Learning Path

1. **Beginner:**
   - Edit `profile.js`
   - Change colors in `style.css`
   - Add/remove links

2. **Intermediate:**
   - Modify component styles
   - Add new components
   - Customize animations

3. **Advanced:**
   - Add state management (Pinia)
   - Integrate API
   - Add admin panel
   - Custom routing

---

## 🔍 Debugging Tips

### Check Dev Server
```bash
# Terminal output shows errors
pnpm dev
```

### Browser Console
```javascript
// F12 → Console tab
// Check for:
// - JavaScript errors
// - Network errors
// - Vue warnings
```

### Vue DevTools
```
Install: Vue DevTools browser extension
Features:
- Component tree
- Props inspection
- State management
- Performance profiling
```

---

## 📦 Adding New Features

### Example: Add Social Icons

1. Create new component:
```
src/components/SocialIcons.vue
```

2. Import in App.vue:
```javascript
import SocialIcons from './components/SocialIcons.vue'
```

3. Add to template:
```vue
<SocialIcons :links="profile.socialLinks" />
```

4. Add data in profile.js:
```javascript
socialLinks: [
  { name: 'GitHub', url: '...', icon: '...' }
]
```

---

## ✅ Best Practices

### Code Organization
- ✅ One component per file
- ✅ Descriptive component names
- ✅ Group related files
- ✅ Use consistent naming

### Styling
- ✅ Use CSS variables for theming
- ✅ Mobile-first responsive design
- ✅ Scoped styles in components
- ✅ Consistent spacing

### Performance
- ✅ Lazy load images
- ✅ Minimize bundle size
- ✅ Use production build for deploy
- ✅ Optimize images before use

### Maintenance
- ✅ Comment complex logic
- ✅ Keep components small
- ✅ Update dependencies regularly
- ✅ Version control with Git

---

**Happy Coding! 🚀**


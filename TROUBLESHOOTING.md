# 🔧 Troubleshooting Guide

Panduan mengatasi masalah umum yang mungkin Anda temui.

---

## ⚠️ Error: Node.js Version Requirement

### Error Message
```
You are using Node.js 20.12.2. Vite requires Node.js version 20.19+ or 22.12+
```

### ✅ Solusi yang Sudah Diterapkan

Project ini menggunakan **Vite 5.x** yang compatible dengan Node.js 20.12.2.

Jika masih ada error, pastikan dependencies terinstall dengan benar:

```bash
# Hapus node_modules dan reinstall
rm -rf node_modules pnpm-lock.yaml
pnpm install
pnpm dev
```

### Solusi Alternatif

**Option 1: Upgrade Node.js (Recommended untuk jangka panjang)**

1. Download Node.js terbaru: https://nodejs.org
2. Install versi LTS (22.x atau 20.19+)
3. Restart terminal
4. Verify: `node --version`
5. Reinstall dependencies:
   ```bash
   pnpm install
   pnpm dev
   ```

**Option 2: Gunakan NVM (Node Version Manager)**

```bash
# Install NVM
# Windows: https://github.com/coreybutler/nvm-windows

# Install Node.js 22
nvm install 22
nvm use 22

# Verify
node --version

# Reinstall project
pnpm install
pnpm dev
```

---

## ⚠️ Error: ESM Module Error

### Error Message
```
Error [ERR_REQUIRE_ESM]: require() of ES Module ... not supported
```

### ✅ Solusi yang Sudah Diterapkan

File `package.json` sudah ditambahkan:
```json
{
  "type": "module"
}
```

Ini membuat semua `.js` files menggunakan ES Modules (import/export) instead of CommonJS (require).

### Jika Masih Error

1. Pastikan `package.json` memiliki `"type": "module"`
2. Restart dev server:
   ```bash
   # Ctrl+C untuk stop
   pnpm dev
   ```

---

## ⚠️ Port Already in Use

### Error Message
```
Port 3000 is already in use
```

### Solusi 1: Kill Process di Port 3000

**Windows:**
```bash
# Cari process di port 3000
netstat -ano | findstr :3000

# Kill process (ganti PID dengan nomor yang muncul)
taskkill /PID [PID] /F
```

**Mac/Linux:**
```bash
# Cari dan kill process
lsof -ti:3000 | xargs kill -9
```

### Solusi 2: Ubah Port

Edit `vite.config.js`:
```javascript
export default defineConfig({
  plugins: [vue()],
  server: {
    port: 3001,  // Ubah ke port lain
    open: true
  }
})
```

---

## ⚠️ Avatar/Image Tidak Muncul

### Masalah: Gambar tidak load

### Solusi

1. **Pastikan URL valid dan accessible**
   - Test URL di browser
   - Pastikan bukan private/protected link

2. **Gunakan Imgur untuk hosting gambar**
   ```
   1. Upload ke https://imgur.com
   2. Klik kanan gambar → Copy image address
   3. Paste URL ke profile.js
   ```

3. **CORS Issue**
   - Beberapa hosting block hotlinking
   - Solusi: Upload ke Imgur, Cloudinary, atau hosting lain

4. **Fallback Avatar**
   - Jika gambar gagal load, akan otomatis pakai placeholder

---

## ⚠️ CSS Changes Tidak Terlihat

### Masalah: Warna atau style tidak berubah

### Solusi

1. **Hard Refresh Browser**
   ```
   Chrome/Edge: Ctrl + F5
   Firefox: Ctrl + Shift + R
   Mac: Cmd + Shift + R
   ```

2. **Clear Browser Cache**
   ```
   1. F12 → Network tab
   2. Check "Disable cache"
   3. Refresh page
   ```

3. **Restart Dev Server**
   ```bash
   # Ctrl+C untuk stop
   pnpm dev
   ```

4. **Check CSS Syntax**
   - Pastikan tidak ada typo
   - Check closing brackets
   - Validate di DevTools (F12)

---

## ⚠️ Build Error

### Error Message
```
Error: Build failed
```

### Solusi

1. **Clean Install**
   ```bash
   rm -rf node_modules pnpm-lock.yaml dist
   pnpm install
   pnpm build
   ```

2. **Check for Errors**
   - Baca error message dengan teliti
   - Fix syntax errors di components
   - Check imports/exports

3. **Verify All Files**
   ```bash
   # Pastikan tidak ada file yang corrupt
   # Re-download atau restore dari backup
   ```

---

## ⚠️ pnpm Command Not Found

### Error Message
```
bash: pnpm: command not found
```

### Solusi

**Install pnpm:**

**Option 1: NPM**
```bash
npm install -g pnpm
```

**Option 2: PowerShell (Windows)**
```powershell
iwr https://get.pnpm.io/install.ps1 -useb | iex
```

**Option 3: Bash (Mac/Linux)**
```bash
curl -fsSL https://get.pnpm.io/install.sh | sh -
```

**Verify Installation:**
```bash
pnpm --version
```

---

## ⚠️ Module Not Found

### Error Message
```
Cannot find module 'vue' or '@vitejs/plugin-vue'
```

### Solusi

```bash
# Reinstall dependencies
pnpm install

# Atau install specific package
pnpm add vue
pnpm add -D @vitejs/plugin-vue vite
```

---

## ⚠️ Hot Reload Tidak Berfungsi

### Masalah: Perubahan tidak auto-refresh

### Solusi

1. **Check Vite Config**
   ```javascript
   // vite.config.js
   export default defineConfig({
     plugins: [vue()],
     server: {
       watch: {
         usePolling: true  // Tambahkan ini jika di Windows
       }
     }
   })
   ```

2. **Restart Dev Server**
   ```bash
   Ctrl+C
   pnpm dev
   ```

3. **Check File Watcher Limit (Linux)**
   ```bash
   echo fs.inotify.max_user_watches=524288 | sudo tee -a /etc/sysctl.conf
   sudo sysctl -p
   ```

---

## ⚠️ Slow Performance

### Masalah: Dev server lambat

### Solusi

1. **Close Unnecessary Programs**
   - Browser tabs
   - Heavy applications
   - Background processes

2. **Optimize Vite Config**
   ```javascript
   export default defineConfig({
     plugins: [vue()],
     optimizeDeps: {
       include: ['vue']
     }
   })
   ```

3. **Check RAM Usage**
   - Minimal 4GB RAM
   - Close Chrome DevTools when not debugging

---

## ⚠️ Deploy Issues

### Vercel Deployment Failed

**Check Build:**
```bash
# Local test build
pnpm build

# If success, check dist folder
ls dist/
```

**Common Issues:**
- Build command: `pnpm build`
- Output directory: `dist`
- Framework: Vite

### Netlify Deployment Failed

**Manual Deploy:**
1. Build locally: `pnpm build`
2. Drag & drop `dist/` folder to Netlify
3. Check build logs for errors

---

## ⚠️ Links Tidak Berfungsi

### Masalah: Click link tidak redirect

### Solusi

1. **Check URL Format**
   ```javascript
   // ✅ Correct
   url: 'https://example.com'
   
   // ❌ Wrong
   url: 'example.com'  // Missing protocol
   ```

2. **Test URL di Browser**
   - Copy paste URL
   - Verify it works

3. **Check DevTools Console**
   - F12 → Console
   - Look for errors

---

## ⚠️ Mobile View Issues

### Masalah: Tampilan rusak di mobile

### Solusi

1. **Test di DevTools**
   ```
   F12 → Click device icon
   Select device (iPhone, Android)
   Check all breakpoints
   ```

2. **Check Viewport Meta Tag**
   ```html
   <!-- index.html should have: -->
   <meta name="viewport" content="width=device-width, initial-scale=1.0">
   ```

3. **Test di Real Device**
   ```bash
   # Get your IP
   ipconfig  # Windows
   ifconfig  # Mac/Linux
   
   # Access from phone (same WiFi):
   http://YOUR-IP:3000
   ```

---

## ⚠️ Git Issues

### Masalah: Git command errors

### Setup Git

```bash
# Configure Git
git config --global user.name "Your Name"
git config --global user.email "your@email.com"

# Initialize repo
git init
git add .
git commit -m "Initial commit"

# Push to GitHub
git remote add origin https://github.com/username/repo.git
git push -u origin main
```

---

## 🆘 Still Having Issues?

### Debug Checklist

- [ ] Node.js version >= 20.12.2
- [ ] pnpm installed correctly
- [ ] All dependencies installed
- [ ] No syntax errors
- [ ] Browser cache cleared
- [ ] Dev server restarted
- [ ] Check DevTools console (F12)

### Get Help

1. **Read Error Message Carefully**
   - Copy full error text
   - Google the error

2. **Check Documentation**
   - README.md
   - QUICK_START.md
   - CUSTOMIZATION_GUIDE.md

3. **Common Resources**
   - Vue.js Docs: https://vuejs.org
   - Vite Docs: https://vitejs.dev
   - Stack Overflow

### Reset Everything

Last resort - start fresh:

```bash
# Delete everything except src/
rm -rf node_modules pnpm-lock.yaml dist

# Reinstall
pnpm install

# Try again
pnpm dev
```

---

## 💡 Prevention Tips

1. **Always commit before major changes**
   ```bash
   git add .
   git commit -m "Working version"
   ```

2. **Keep dependencies updated**
   ```bash
   pnpm update
   ```

3. **Use version control**
   - Commit regularly
   - Create branches for experiments

4. **Test before deploy**
   ```bash
   pnpm build
   pnpm preview
   ```

5. **Document your changes**
   - Comment complex code
   - Update README if needed

---

## ✅ Verification Commands

Run these to verify everything works:

```bash
# 1. Check Node.js
node --version

# 2. Check pnpm
pnpm --version

# 3. Check dependencies
pnpm list

# 4. Try dev server
pnpm dev

# 5. Try build
pnpm build

# 6. Try preview
pnpm preview
```

If all commands work, you're good to go! 🎉

---

**Last Updated:** After fixing Node.js compatibility issue with Vite 5.x


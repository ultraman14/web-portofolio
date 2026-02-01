# Portfolio Website - Kamilus Aditya

Portfolio website profesional dengan desain modern, dark/light theme, dan struktur kode modular.

## ✨ Fitur Utama

### 🎨 Design & UI
- ✅ Desain responsive (mobile-friendly)
- ✅ Dark/Light mode toggle dengan localStorage
- ✅ Smooth transitions dan animations
- ✅ Modern card hover effects
- ✅ Blur navbar effect
- ✅ Professional color scheme

### 🧩 Functionality
- ✅ Navigasi smooth scroll
- ✅ Active navigation indicator
- ✅ Mobile menu responsive
- ✅ Scroll to top button
- ✅ Scroll progress indicator
- ✅ Form validation
- ✅ Error handling

### 💻 Technology Stack
- ✅ HTML5 (Semantic)
- ✅ CSS3 (Modular & organized)
- ✅ JavaScript (ES6+)
- ✅ Tailwind CSS
- ✅ Font Awesome icons

### 🗂️ Code Quality
- ✅ **Modular structure** - Separation of concerns
- ✅ **Clean code** - Well organized and commented
- ✅ **CSS Variables** - Easy theme customization
- ✅ **Error handling** - Robust JavaScript
- ✅ **Best practices** - Industry standards

---

## 📁 Project Structure

```
web-port/
├── index.html          # Main HTML (clean, no inline styles)
├── styles.css          # All CSS (modular & organized)
├── script.js           # All JavaScript (modular & organized)
├── foto.png            # Profile image
├── README.md           # This file
├── OPTIMIZATION.md     # Optimization details
└── STRUCTURE.md        # Project structure guide
```

---

## 🚀 Quick Start

### 1. Clone atau Download
```bash
git clone [your-repo-url]
# atau download ZIP
```

### 2. Buka di Browser
- Buka file `index.html` di browser favorit Anda
- Atau gunakan Live Server di VS Code

### 3. Customize
Lihat section **Customization Guide** di bawah

---

## 🎨 Customization Guide

### 1. **Informasi Pribadi** (index.html)

#### Hero Section
```html
<!-- Line ~40-80 -->
<h1>Kamilus Aditya Catur Putra Widianto</h1>
<span>Junior Web Developer</span>
<p>Deskripsi singkat tentang Anda...</p>
```

#### About Section
```html
<!-- Line ~90-120 -->
<p>Background, skills, dan passion Anda...</p>
```

### 2. **Portfolio Projects** (index.html)
```html
<!-- Line ~130-200 -->
<!-- 4 Project Cards -->
- Update gambar project
- Nama project
- Deskripsi project  
- Link project
```

### 3. **Skills Section** (index.html)
```html
<!-- Line ~210-400 -->
<!-- 8 Technology Skills dengan logo -->
- VS Code, HTML, CSS, JavaScript
- Git, React.js, Node.js, Hapi.js
```

### 4. **Color Theme** (styles.css)

#### Light Mode Colors:
```css
:root {
  --bg-primary: #ffffff;
  --text-primary: #111827;
  --accent-primary: #06b6d4;
}
```

#### Dark Mode Colors:
```css
html.dark {
  --bg-primary: #0f172a;
  --text-primary: #f1f5f9;
  --accent-primary: #06b6d4;
}
```

### 5. **JavaScript Behavior** (script.js)
Sudah terorganisir dengan sections:
- Mobile menu toggle
- Smooth scroll
- Theme toggle
- Form validation
- Scroll effects

---

## 🎯 Features Breakdown

### Dark/Light Mode 🌓
```javascript
// Automatic theme detection
// LocalStorage persistence
// Smooth transitions
// All elements styled properly
```

### Responsive Design 📱
```css
/* Mobile-first approach */
/* Breakpoints: sm, md, lg, xl */
/* Flexible grid system */
/* Touch-friendly UI */
```

### Performance Optimized ⚡
```
✅ External CSS (cacheable)
✅ Optimized images
✅ Minimal dependencies
✅ Fast load times
```

---

## 📚 Documentation Files

- **README.md** - This file (Overview & Quick Start)
- **STRUCTURE.md** - Detailed project structure
- **OPTIMIZATION.md** - Optimization details & bug fixes

---

## 🛠️ Development Tools

### Recommended:
- **VS Code** - Code editor
- **Live Server** - Local development server
- **Chrome DevTools** - Debugging
- **Git** - Version control

### VS Code Extensions:
- Live Server
- Prettier
- Auto Rename Tag
- HTML CSS Support

---

## 🎓 Code Structure

### HTML (index.html)
```html
<!-- Clean semantic HTML5 -->
<!-- No inline styles -->
<!-- Proper comments -->
<!-- Accessibility ready -->
```

### CSS (styles.css)
```css
/* Modular organization */
/* CSS Variables for theming */
/* Mobile-first responsive */
/* Dark mode support */
```

### JavaScript (script.js)
```javascript
// ES6+ syntax
// Error handling
// Modular functions
// Clean code principles
```

---

## 🚀 Deployment

### Option 1: GitHub Pages
```bash
1. Push to GitHub
2. Settings → Pages
3. Select branch
4. Done!
```

### Option 2: Netlify
```bash
1. Drag & drop folder
2. Auto deploy
3. Custom domain (optional)
```

### Option 3: Vercel
```bash
1. Import from Git
2. Auto deploy
3. Instant preview
```

---

## 📝 Customization Tips

### Adding New Sections:
1. Add HTML structure in `index.html`
2. Add styles in `styles.css`
3. Add functionality in `script.js`
4. Update navigation links

### Changing Colors:
1. Edit CSS variables in `styles.css`
2. Update both `:root` and `html.dark`
3. Test in both themes

### Adding Animations:
1. Define keyframes in `styles.css`
2. Apply animation classes
3. Test performance

---

## 🐛 Troubleshooting

### Dark mode not working?
- Check browser localStorage support
- Clear browser cache
- Check console for errors

### CSS not loading?
- Verify file path in `<link>` tag
- Check file name spelling
- Clear browser cache

### JavaScript errors?
- Open browser console (F12)
- Check script.js path
- Verify DOM elements exist

---

## 📞 Support & Contact

Jika ada pertanyaan atau butuh bantuan:
- Open an issue on GitHub
- Email: [your-email]
- LinkedIn: [your-linkedin]

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

## 🙏 Acknowledgments

- **Tailwind CSS** - Utility-first CSS framework
- **Font Awesome** - Icon library
- **Google Fonts** - Poppins font family

---

## 🎉 Version History

### v2.0.0 (Current)
- ✅ Modular code structure
- ✅ External CSS file
- ✅ Optimized JavaScript
- ✅ Dark mode implementation
- ✅ Bug fixes & improvements

### v1.0.0 (Previous)
- Basic portfolio structure
- Inline styles
- Basic functionality

---

**Made with ❤️ by Kamilus Aditya**

Untuk mengubah warna tema dari cyan ke warna lain, cari dan ganti:
- `cyan-500` menjadi `blue-500`, `purple-500`, `green-500`, dll
- `cyan-600` menjadi `blue-600`, `purple-600`, `green-600`, dll

Warna Tailwind yang tersedia:
- `blue`, `purple`, `green`, `red`, `yellow`, `pink`, `indigo`, dll

## 🎨 Kustomisasi Lanjutan

### Mengubah Font
Edit baris 11-15 di `<style>` untuk menggunakan font Google Fonts lainnya.

### Menambah Section
Tambahkan section baru dengan struktur yang sama, misalnya section "Skills" atau "Testimoni".

### Mengubah Animasi
Edit file `script.js` untuk mengubah behavior animasi atau menambah efek baru.

## 📱 Test Responsive

Buka website di berbagai ukuran layar:
- Desktop (1920px)
- Laptop (1366px)
- Tablet (768px)
- Mobile (375px)

## 🔧 Teknologi yang Digunakan

- **HTML5** - Struktur website
- **Tailwind CSS** - Styling modern dan responsive
- **JavaScript** - Interaktivitas dan animasi
- **Font Awesome** - Icons

## 📄 Struktur File

```
web-port/
├── index.html      # File HTML utama
├── script.js       # File JavaScript
└── README.md       # Dokumentasi
```

## 🌐 Cara Membuka Website

1. **Lokal**: Double-click file `index.html` untuk membuka di browser
2. **Live Server**: Gunakan VS Code extension "Live Server" untuk auto-reload

## 🚀 Deploy Website

### GitHub Pages (Gratis)
1. Upload project ke GitHub repository
2. Ke Settings > Pages
3. Pilih branch `main` dan folder `root`
4. Klik Save
5. Website akan live di `https://username.github.io/repo-name`

### Netlify (Gratis)
1. Drag & drop folder project ke [netlify.com/drop](https://app.netlify.com/drop)
2. Website langsung live dengan URL gratis

### Vercel (Gratis)
1. Install Vercel CLI: `npm i -g vercel`
2. Jalankan `vercel` di folder project
3. Follow instruksi untuk deploy

## 💡 Tips

1. **Foto Berkualitas**: Gunakan foto dengan resolusi tinggi dan pencahayaan baik
2. **Deskripsi Menarik**: Tulis deskripsi yang jelas dan engaging
3. **Portfolio Terbaik**: Tampilkan 6-8 project terbaik Anda
4. **Update Berkala**: Update portfolio secara regular dengan project baru
5. **Optimasi SEO**: Tambahkan meta tags untuk SEO
6. **Testing**: Test di berbagai browser (Chrome, Firefox, Safari)

## 📞 Support

Jika ada pertanyaan atau butuh bantuan, silakan hubungi atau buat issue di repository.

## 📝 License

Template ini gratis untuk digunakan untuk keperluan pribadi maupun komersial.

---

**Selamat membuat portfolio! 🎉**

# 🚀 Fundora Solution - Premium Payment Portal

**Sistem Pembayaran Balik Pinjaman Digital yang Selamat dan Moden**

---

## 📋 Tentang Portal

Fundora Solution adalah platform pembayaran balik pinjaman digital yang dirancang khusus untuk pelanggan Malaysia. Platform ini menawarkan pengalaman pengguna yang premium dengan keamanan tingkat enterprise.

### ✨ Ciri-Ciri Utama

- ✅ **Preloader Animation** - Animasi pemuatan moden
- ✅ **Safety Warning** - Amaran keselamatan anti-scam pada halaman pertama
- ✅ **Premium Design** - Tema hijau gelap + neon hijau dengan glassmorphism
- ✅ **Multi-Step Form** - 3 langkah mudah untuk pembayaran balik
- ✅ **QR DuitNow Integration** - Scan QR untuk pembayaran instant
- ✅ **Live Timer** - Countdown timer 2 minit dengan warning
- ✅ **File Upload** - Muat naik resit dengan validation
- ✅ **Success Animation** - Animasi tahniah dengan glow effect
- ✅ **Responsive Design** - Optimal untuk semua device
- ✅ **FAQ Accordion** - 5 soalan lazim dengan dropdown
- ✅ **Live Chat Ready** - Placeholder untuk Crisp chat

---

## 🎯 Langkah-Langkah Pembayaran

### Langkah 1: Maklumat Pelanggan
- Nama penuh (seperti IC)
- Nombor kad pengenalan
- Nombor telefon
- Jumlah bayaran balik (RM)

### Langkah 2: Imbas QR DuitNow
- QR code yang mudah ditukar
- Countdown timer 2 minit
- Warning ketika masa hampir tamat

### Langkah 3: Muat Naik Resit
- Format: PNG, JPG, JPEG, PDF
- Maksimum: 5MB
- Drag & drop support

### Langkah 4: Pengesahan Berjaya
- Skrin tahniah dengan animasi
- Info pelanggan terotomasi
- Status pemeriksaan (Maks 24 jam)

---

## 📁 Struktur File

```
fundora-payment-portal/
├── index.html          # Semua-dalam-satu file
├── assets/
│   ├── logo.png        # Logo Fundora (800x800px)
│   └── duitnow-qr.png  # QR Code DuitNow (mudah ditukar)
└── README.md           # Dokumentasi
```

---

## 🛠️ Teknologi

- **HTML5** - Semantic markup
- **CSS3** - Glassmorphism, animations, responsive
- **JavaScript ES6** - All functions working
- **Font Awesome** - Icons
- **Google Fonts** - Poppins

---

## 📱 Responsive

✅ Desktop (1920px+)
✅ Tablet (768px - 1024px)
✅ Mobile (320px - 767px)
✅ iPhone dan Android optimized

---

## 🎨 Design Highlights

### Warna
- **Primary Dark**: #0a472a
- **Primary Green**: #1a6b4a
- **Neon Green**: #00ff88
- **Text Light**: #f0f0f0
- **Background**: Gradient

### Animasi
- Preloader spinner
- Float effects
- Slide-in transitions
- Success bounce
- Hover animations
- Timer blinking

### Typography
- Font: Poppins
- Weights: 300, 400, 500, 600, 700, 800

---

## 🔧 Cara Menggunakan

### 1. Setup Logo
Ganti `assets/logo.png` dengan logo Fundora anda (800x800px)

### 2. Setup QR Code
Ganti `assets/duitnow-qr.png` dengan QR DuitNow anda

### 3. Setup Live Chat (Optional)
Temui placeholder `<!-- CRISP CHAT -->` di file dan paste script Crisp:
```html
<script async src="https://client.crisp.chat/l.js"></script>
<script>
  window.$crisp=[];
  window.CRISP_WEBSITE_ID="xxxxx";
</script>
```

### 4. Customize Content
- Ubah teks dalam sections
- Update footer information
- Modify FAQ questions
- Change redirect URLs

---

## 💾 Data Storage

Semua data disimpan di **localStorage** dengan key:
- `fullName` - Nama pelanggan
- `icNumber` - Nombor IC
- `phoneNumber` - Telefon
- `repaymentAmount` - Jumlah bayaran
- `uploadedFile` - File resit (base64)
- `fileName` - Nama file

---

## 🔐 Security Features

✅ Input validation (IC, Telefon, Nama)
✅ File type checking
✅ File size limit (5MB)
✅ Anti-scam warning popup
✅ No sensitive data in URL
✅ LocalStorage encryption ready

---

## 🚀 Deployment

### GitHub Pages
1. Push ke GitHub
2. Settings > Pages
3. Select `main` branch
4. Access di: `https://username.github.io/fundora.custcare`

### Domain Kustom
1. Add CNAME file
2. Configure DNS
3. Access di: `https://fundora.com`

---

## 📞 Support

**Alamat Kantor:**
1982, Jalan PK 30, Kawasan Perindustrian Krubong, 40100 Shah Alam, Selangor

**Nombor Syarikat:**
200701015888

---

## 📝 License

Copyright © 2024 Fundora Solution. Semua hak terpelihara.

---

## 🎉 Terima Kasih!

Terima kasih telah menggunakan Fundora Solution Payment Portal.

**Dibuat dengan ❤️ menggunakan HTML, CSS & JavaScript**

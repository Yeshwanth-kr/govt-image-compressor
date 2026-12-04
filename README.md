# 🪪 GovtPhotoResizer (`govt-image-compressor`)

**100% Client-Side Passport Photo & Signature Resizer for Indian Government Portals**

[![Live Demo](https://img.shields.io/badge/Live_Demo-resizer.yeshwanth.net-4f46e5?style=flat-square)](https://resizer.yeshwanth.net)
[![React](https://img.shields.io/badge/React-19-61dafb?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-646cff?style=flat-square&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38bdf8?style=flat-square&logo=tailwindcss&logoColor=black)](https://tailwindcss.com/)
[![Lighthouse](https://img.shields.io/badge/Lighthouse-4x100-10b981?style=flat-square&logo=lighthouse&logoColor=white)](https://pagespeed.web.dev/)

GovtPhotoResizer is a zero-backend browser utility built to resize and compress passport photographs and signatures to exact pixel dimensions and strict kilobyte (KB) limits required by Indian government examination and recruitment portals. All image decoding, scaling, and JPEG compression run locally in browser memory via the HTML5 Canvas API—ensuring sensitive identity documents never leave your device.

---

## ✨ Key Features

- **100% Private & Client-Side:** Files are processed entirely in local browser RAM. Zero server uploads, zero cloud storage, and zero third-party tracking.
- **One-Click Standard & Portal Presets:**
  - **Passport Photo Preset:** Automatically configures dimensions to `200 × 230 px` and compresses output to meet a `50 KB` target.
  - **Signature Preset:** Automatically configures dimensions to `140 × 60 px` and compresses output to meet a `20 KB` target.
  - **Portal-Specific Presets:** Pre-configured dimension and file-size profiles tailored for major portals including **SSC**, **UPSC**, **IBPS**, and **State PSCs**.
  - **Custom Mode:** Granular manual inputs for custom pixel width, pixel height, and target file size in KB.
- **Iterative Canvas Compression Engine:** Dynamically steps down JPEG encoding quality to hit strict upper KB ceilings without corrupting legibility or breaking portal upload validators.
- **4x100 Lighthouse Score:** Built with semantic HTML, WCAG AA contrast compliance, fast First Contentful Paint, and embedded JSON-LD structured data for rich search snippets.

---

## 🛠️ Tech Stack

- **Frontend:** React, Tailwind CSS
- **Build Tool:** Vite
- **Image Processing:** Native HTML5 Canvas API
- **Hosting & CI/CD:** Vercel via GitHub Actions

---

## 📂 Project Structure

```text
govt-image-compressor/
├── .github/                # GitHub Actions CI/CD deployment workflows
├── public/                 # Static assets & high-resolution favicons
├── src/
│   ├── App.jsx             # Preset state, dimension controls, & live preview UI
│   ├── App.css             # Component styles
│   ├── index.css           # Tailwind CSS entry point
│   └── main.jsx            # React DOM root
├── eslint.config.js        # ESLint configuration
├── index.html              # SEO metadata & JSON-LD schema markup
├── vite.config.js          # Vite bundler configuration
└── package.json
```

---

## 🚀 Local Development

### 1. Clone the repository
```bash
git clone [https://github.com/Yeshwanth-kr/govt-image-compressor.git](https://github.com/Yeshwanth-kr/govt-image-compressor.git)
cd govt-image-compressor
```

### 2. Install dependencies
```bash
npm install
```

### 3. Configure environment variables (Optional)
Create a `.env` file in the project root if you want to enable the optional UPI support link:
```env
VITE_UPI_ID=your-upi-id@bank
VITE_PAYEE_NAME=Your Name
```

### 4. Start the development server
```bash
npm run dev
```

### 5. Lint and build for production
```bash
npm run lint
npm run build
```

---

## 👤 Author

**V Yeshwanth Krishna**  
- Portfolio: [yeshwanth.net](https://yeshwanth.net)  
- GitHub: [@Yeshwanth-kr](https://github.com/Yeshwanth-kr)  
- LinkedIn: [linkedin.com/in/yeshwanth-kr](https://linkedin.com/in/yeshwanth-kr)

# 🪪 GovtPhotoResizer (`govt-image-compressor`)

**100% Client-Side Passport Photo & Signature Resizer for Indian Government Portals**

[![Live Demo](https://img.shields.io/badge/Live_Demo-resizer.yeshwanth.net-4f46e5?style=flat-square&logo=vercel&logoColor=white)](https://resizer.yeshwanth.net/)
[![React](https://img.shields.io/badge/React_19-61dafb?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite_8-646cff?style=flat-square&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_v4-38bdf8?style=flat-square&logo=tailwindcss&logoColor=black)](https://tailwindcss.com/)
[![Docker](https://img.shields.io/badge/Docker-2496ed?style=flat-square&logo=docker&logoColor=white)](https://www.docker.com/)
[![GitHub Actions](https://img.shields.io/badge/CI%2FCD-GitHub_Actions-2088ff?style=flat-square&logo=githubactions&logoColor=white)](https://github.com/Yeshwanth-kr/govt-image-compressor/actions)
[![Lighthouse](https://img.shields.io/badge/Lighthouse-4x100-10b981?style=flat-square&logo=lighthouse&logoColor=white)](https://pagespeed.web.dev/)

GovtPhotoResizer is a zero-backend browser utility built to resize and compress passport photographs and signatures to exact pixel dimensions and strict kilobyte (KB) limits required by Indian government examination and recruitment portals. All image decoding, scaling, and JPEG compression run locally in browser memory via the HTML5 Canvas API—ensuring sensitive identity documents never leave your device.

🔗 **Live Application:** [resizer.yeshwanth.net](https://resizer.yeshwanth.net/)

---

## ✨ Key Features

- **100% Private & Client-Side:** Files are processed entirely in local browser RAM. Zero server uploads, zero cloud storage, and zero third-party tracking.
- **One-Click Standard & Portal Presets:**
  - **Passport Photo Preset:** Automatically configures dimensions to `200 × 230 px` and compresses output to meet a `50 KB` target.
  - **Signature Preset:** Automatically configures dimensions to `140 × 60 px` and compresses output to meet a `20 KB` target.
  - **Portal-Specific Presets:** Pre-configured dimension and file-size profiles tailored for major portals including **SSC**, **UPSC**, **IBPS**, and **State PSCs**.
  - **Custom Mode:** Granular manual inputs for custom pixel width, pixel height, and target file size in KB.
- **Iterative Canvas Compression Engine (`src/utils/compressor.js`):** Dynamically steps down JPEG encoding quality to hit strict upper KB ceilings without corrupting legibility or breaking portal upload validators.
- **SEO & Agentic Discovery Ready:** Configured with `WebApplication` and `FAQPage` JSON-LD schemas, Open Graph/Twitter cards, `sitemap.xml`, `robots.txt`, `llms.txt`, and an ARD v0.91 `.well-known/ard.json` manifest.

---

## 🛠️ Tech Stack & DevOps

- **Frontend:** React 19, Tailwind CSS v4, Native HTML5 Canvas API
- **Build & Tooling:** Vite 8, ESLint 10 (Flat Config)
- **Containerization:** Multi-stage Docker build (`node:22-alpine` -> hardened `nginx:stable-alpine`) & Docker Compose
- **CI/CD & Quality Gates:** GitHub Actions (ESLint `--max-warnings 0`, Vite build, Trivy vulnerability scan, Vercel CLI deploy, Lighthouse CI) & weekly Dependabot auto-merge

---

## 📂 Project Structure

```text
govt-image-compressor/
├── .github/
│   ├── workflows/                      # CI/CD, security checks, Vercel deploy & Lighthouse CI
│   └── dependabot.yml                  # Automated weekly dependency & Docker image updates
├── public/
│   ├── .well-known/
│   │   └── ard.json                    # Agentic Resource Discovery (ARD v0.91) manifest
│   ├── apple-touch-icon.png            # iOS home screen icon (180x180)
│   ├── favicon-96x96.png               # High-DPI PNG favicon
│   ├── favicon.ico                     # Multi-size legacy ICO favicon
│   ├── llms.txt                        # LLM & AI agent documentation
│   ├── robots.txt                      # Crawler directives
│   ├── site.webmanifest                # Web App Manifest
│   ├── sitemap.xml                     # XML sitemap
│   ├── web-app-manifest-192x192.png    # PWA maskable icon (192x192)
│   └── web-app-manifest-512x512.png    # PWA maskable icon (512x512)
├── src/
│   ├── utils/
│   │   ├── compressor.js               # Iterative HTML5 Canvas JPEG compression engine
│   │   └── portalPresets.js            # SSC, UPSC, IBPS & State PSC dimension/KB presets
│   ├── App.css                         # Component styles
│   ├── App.jsx                         # Preset state, dimension controls & live preview UI
│   ├── index.css                       # Tailwind CSS v4 entry point
│   └── main.jsx                        # React 19 DOM entry point
├── docker-compose.yml                  # Local container orchestration with healthcheck
├── Dockerfile                          # Multi-stage Node + Nginx production container build
├── eslint.config.js                    # ESLint 10 flat configuration
├── index.html                          # SEO metadata, PWA links & JSON-LD schemas
├── package.json
├── vercel.json                         # SPA routing rewrites & security/cache headers
└── vite.config.js                      # Vite 8 bundler configuration
```

---

## 🚀 Local Development

### 1. Clone the repository
```bash
git clone https://github.com/Yeshwanth-kr/govt-image-compressor.git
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

## 🐳 Docker Deployment

Build and run the production Nginx container locally via Docker or Docker Compose:

```bash
# Using Docker Compose
docker compose up -d --build

# Or using Docker CLI directly
docker build -t govt-image-compressor:latest .
docker run -d -p 8080:80 --name govt-image-compressor govt-image-compressor:latest
```

The application will be available at `http://localhost:8080`.

---

## ⚙️ CI/CD & Quality Automation

- **Pull Request & Push Checks:** Every commit runs `npm ci`, ESLint (`--max-warnings 0`), a Vite production build, and a Trivy vulnerability scan.
- **Production Pipeline:** Merges to `main` deploy to Vercel via CLI and run automated **Lighthouse CI** audits against `https://resizer.yeshwanth.net/`.
- **Branch Protection:** `main` is protected by a strict ruleset requiring up-to-date branches and passing status checks before merging.

---

## 👤 Author

**V Yeshwanth Krishna**  
- Portfolio: [yeshwanth.net](https://yeshwanth.net)  
- GitHub: [@Yeshwanth-kr](https://github.com/Yeshwanth-kr)  
- LinkedIn: [linkedin.com/in/yeshwanth-kr](https://linkedin.com/in/yeshwanth-kr)
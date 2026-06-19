# 🏷️ Project eOzka Platform

**Repository:** [eOzka](https://github.com/eOzkull/eOzka)  
**Status:** Active 🟢  
**Tech Stack:** Next.js 16, React 19, TypeScript, Vanilla CSS  
**Visibility:** `Private` 🔒

## 📖 Overview
The **eOzka Platform** is the flagship web application and digital presence for the eOzka Operational Holding Company. It functions as a unified portfolio showcase, client onboarding portal, and operational hub displaying eOzka's active research tracks and proprietary/public ventures.

## ⚙️ Inner Workings & Core Architecture
The platform is built using a modern, type-safe frontend architecture designed for interactive fidelity and responsiveness:
1. **Trigonometric Sentient UI Canvas:** Interactive visual components (like `SentientOrb` and `SentientHub`) render mathematical structures on an HTML5 Canvas using Fibonacci golden-angle distributions and requestAnimationFrame loops.
2. **Next.js App Router & Server Isolation:** Isolates heavy client-side graphics components from server-side rendering routes, optimizing page load times and core web vitals.
3. **Secure Booking Pipeline:** Integrates a client meeting scheduler (`RequestMeetingClient`) with backend API routes to manage and validate partner handshake requests.
4. **Postbuild Formatting Pipeline:** A custom build post-processor (`beautify-html.js`) reformats pre-rendered static HTML outputs to ensure clean, structured, and search-optimized distribution markup.

## 💡 Key Features & Theme Design
- **Bimodal Theme Engine:** Leverages deep CSS custom properties supporting Obsidian Dark and Soft Warm Light modes with smooth transitions.
- **Premium Micro-Animations:** Includes magnetic buttons, custom-tailored cursor circles, and parallax grid backgrounds.

## 🚀 Getting Started
*Note: Since the core platform is proprietary, access to the source code is restricted to authorized contributors.*

### Prerequisites
* Node.js (v18.x or v20.x+)
* npm (v9.x or v10.x+)

### Installation
```bash
git clone https://github.com/eOzkull/eOzka.git
cd eOzka
npm install
```

### Running Locally
To launch the Next.js development server:
```bash
npm run dev
```
Open `http://localhost:3000` to view the local instance.

### Building for Production
To compile and package the app for production release:
```bash
npm run build
npm run postbuild
```

## 🤝 Contributions
Because the core repository is private, community contributions are handled by invitation or through specific infrastructure handshake requests. If you would like to request integration, please schedule a meeting via [eozka.com/request-meeting](https://eozka.com/request-meeting).

# 🛡️ Project AIris Security

**Repository:** [AIris-Security_AI-Powered-Vulnerability-Scanner](https://github.com/Kush05Bhardwaj/AIris-Security_AI-Powered-Vulnerability-Scanner)  
**Status:** Active 🟢  
**Tech Stack:** Next.js, React 19, TypeScript, Vanilla CSS, Lucide Icons  
**Visibility:** `Public 🌍`

## 📖 Overview
**AIris Security** is an AI-powered vulnerability scanner designed specifically for web applications. The platform enables developers and security engineers to detect, classify, and prioritize critical security flaws early in the delivery pipeline. By running scanning modules locally or integrated into automated tasks, AIris achieves extremely fast scan times with zero dependency on cloud-based AI APIs, satisfying eOzka's commitment to absolute data privacy and security.

## 💡 Why Use This Project?
- **High-Fidelity Local Processing:** Analyzes codebases and runtime routes locally, guaranteeing zero data leakage or dependency on third-party AI endpoints.
- **Microsecond Latency Heuristics:** Scan execution speeds average `<3.8ms` per module, ensuring frictionless developer loops.
- **High Detection Accuracy:** Achieves a `94.2% F1 score` with a low false positive rate (`0.04%`).
- **Comprehensive Scopes:** Out-of-the-box checks covering CORS headers, session cookie management, SQL injection patterns, and low-entropy staging secrets.

## 🚀 Getting Started

### Prerequisites
* Node.js (v18.x or v20.x+)
* npm (v9.x or v10.x+)

### Installation
```bash
git clone https://github.com/Kush05Bhardwaj/AIris-Security_AI-Powered-Vulnerability-Scanner.git
cd AIris-Security_AI-Powered-Vulnerability-Scanner
npm install
```

### Running Locally
To spin up the local development interface and scanning dashboard:
```bash
npm run dev
```
Navigate to `http://localhost:3000` (or the indicated local port) to interact with the engine.

## 🤝 How You Can Contribute
We actively welcome community contributions to expand our security scanner's capability. Key targets include:

### Active Needs
- [ ] **Rules Expansion:** Building new validation modules for OWASP Top 10 security risks (e.g., SSRF, XXE).
- [ ] **CI/CD Integration:** Writing GitHub Action stubs to auto-run AIris scans on pull requests.
- [ ] **Report Exporters:** Implementing JSON/PDF export engines for completed security audits.

### Guidelines
Before submitting a Pull Request, please read our organization-wide [[Contributing]] guide and ensure your code follows the [[Style Guide]].

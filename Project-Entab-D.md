# 🗂️ Project Entab-D

**Repository:** [entab-D](https://github.com/eOzkull/entab-D)  
**Status:** Active 🟢  
**Tech Stack:** JavaScript, HTML, CSS, Chrome Extensions API  
**Visibility:** `Public` 🌍

## 📖 Overview
**Project Entab-D** is a lightweight, high-performance browser extension built to optimize workspace efficiency by eliminating tab overload. It operates as a productivity utility under eOzka's developer-focused tooling track, offering automated tab organization, grouping heuristics, and resource cleanup algorithms.

## ⚙️ Inner Workings & Core Architecture
Entab-D is designed with a lightweight footprint to minimize browser resource consumption:
1. **Dynamic Heuristics Engine:** Scans browser tab metadata (URLs, page titles, active state) to automatically categorize tabs into clean, logical groups.
2. **Context-Aware Grouping:** Leverages the Chrome Extensions Manifest V3 API to programmatically group matching tabs, keeping the tab bar clean without user intervention.
3. **Tab Suspension & Optimization:** Temporarily suspends background tabs to release memory, lowering the browser's overall footprint during long research sessions.
4. **Local Data Isolation:** Operates without external API calls or telemetry, keeping browser history and session data strictly private on the host machine.

## 💡 Why Use This Project?
- **Zero-Dependency Footprint:** Written in pure, vanilla JavaScript to guarantee maximum execution speed and zero overhead.
- **Privacy-Centric Model:** Session data is handled strictly locally, with zero data exfiltration or analytics trackers.
- **Seamless System Integration:** Deep integration into Chrome/Chromium browsers via standard tab control interfaces.

## 🚀 Getting Started
To run this project locally for extension development:

### Prerequisites
* Google Chrome or any Chromium-compatible browser (Brave, Edge, Opera)
* Basic familiarity with Chrome Extensions Manifest V3 conventions

### Installation
```bash
git clone https://github.com/eOzkull/entab-D.git
cd entab-D
```

### Loading the Extension
1. Open your browser and navigate to `chrome://extensions/`.
2. Toggle **Developer mode** in the top-right corner.
3. Click **Load unpacked** and select the root directory of the cloned `entab-D` repository.
4. The extension icon will now appear in your browser toolbar, fully active.

## 🤝 How You Can Contribute
We invite contributors to collaborate on expanding this open-source utility:
- [ ] **Custom Rule Engine:** Building an interface for users to define regex-based grouping rules.
- [ ] **UI Modernization:** Redesigning the extension popup using eOzka's aesthetic style tokens.
- [ ] **Cross-Browser Portability:** Adapting the extension architecture for Firefox (Mozilla WebExtensions API).

All pull requests must follow the [[Contributing]] guide and comply with the conventions in the [[Style Guide]].

# 🌐 DevPanel Web — Cyberpunk Edition

> A browser-based alternative to [devpanel](https://github.com/varunsukumar060/devpanel) — rebuilt as a localhost webpage with full cyberpunk aesthetics and animations.

![Preview](https://img.shields.io/badge/theme-cyberpunk-00f5ff?style=for-the-badge&logo=linux&logoColor=white)
![Status](https://img.shields.io/badge/status-active-39ff14?style=for-the-badge)
![Pure HTML](https://img.shields.io/badge/stack-pure%20HTML%2FCSS%2FJS-ff00ff?style=for-the-badge)

## ✨ Features

- **🖥️ System Overview** — Real-time CPU, memory, disk KPIs with sparkline history charts
- **💻 Terminal Emulator** — Interactive bash-like terminal with 15+ commands (`help`, `ls`, `neofetch`, `git status`, `pip list`, etc.)
- **📦 Package Manager** — View, search, update, add, and remove PyPI & npm packages
- **⚡ Process Monitor** — Live process table with CPU/MEM usage and KILL support
- **🌿 Git Status Panel** — Working tree, recent commits, branch status
- **🌐 Network Monitor** — Download/upload speeds, ping, open ports
- **⚙️ Settings** — Server config, appearance, matrix opacity tuning

## 🎨 Design

- Cyberpunk dark theme (neon cyan `#00f5ff` + magenta `#ff00ff`)
- Matrix rain background (HTML5 Canvas)
- Scanline overlay effect
- Glitch title animation
- Animated sparklines, pulse dots, progress bars
- Toast notification system
- Smooth panel transitions

## 🚀 Quick Start

```bash
git clone https://github.com/varunsukumar060/devpanel-web
cd devpanel-web

# Option 1 — Python server (recommended)
python3 -m http.server 8000
# Open http://localhost:8000/devpanel-web.html

# Option 2 — Just open the file directly
xdg-open devpanel-web.html
```

## 🗺️ Roadmap

- [ ] WebSocket bridge to real system metrics via `psutil`
- [ ] Web Serial API for ESP32/Arduino serial monitor integration
- [ ] File manager panel
- [ ] Docker container status panel
- [ ] Real `git` commands via backend bridge
- [ ] PWA support (offline, installable)

## 🔗 Related Projects

- [devpanel](https://github.com/varunsukumar060/devpanel) — Original Python TUI version
- [edge-bridge](https://github.com/varunsukumar060) — Local IoT REST API server

---

> Built by [Varun Sukumar](https://github.com/varunsukumar060) · ECE student · Embedded Systems & Linux enthusiast

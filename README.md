<p align="center">
  <img src="screenshots/icon.png" width="92" alt="DevPhone icon">
</p>

<h1 align="center">DevPhone</h1>

<p align="center">
  <b>A real phone on your desktop — for testing mobile websites.</b><br>
  Preview any site (even your own <code>localhost</code>) on a pixel-accurate iPhone or Galaxy<br>you can hold, tap, scroll, and screenshot.
</p>

<p align="center">
  <img src="screenshots/home.png" width="228" alt="iPhone home screen">
  &nbsp;
  <img src="screenshots/preview.png" width="228" alt="Rendering a live site">
  &nbsp;
  <img src="screenshots/android.png" width="228" alt="Galaxy S25 Ultra">
</p>

<p align="center">
  <a href="https://github.com/flodisterhoft-ops/devphone-releases/releases/latest"><b>⬇&nbsp; Download the latest version</b></a>
</p>

---

## What it is

DevPhone is a Windows app that turns any website into a **realistic mobile preview** — a frameless, draggable phone that floats over your desktop like the real thing. It renders with two real browser engines, wears accurate device bodies (Dynamic Island, punch-holes, status bars and all), and lets you touch, scroll, inspect, and screenshot exactly what your users see.

Point it at your live site or your own `localhost` and check your responsive layout without ever reaching for a real phone.

## Features

- 📱 **Realistic devices** — iPhone 16 Pro Max, Galaxy S25 Ultra and more, at true size with the correct viewport, pixel density, and safe areas.
- ⚡ **Two engines** — instant Chromium emulation, or **true WebKit** for faithful Safari rendering (great for catching iOS-only bugs).
- 👆 **Real touch** — swipe, flick-scroll with momentum, and pinch-to-zoom, driven like an actual finger.
- 🎯 **Element inspector** — tap any element to copy its selector, size, and styles.
- 📸 **Screenshots** — capture the page or the whole phone, straight to your clipboard.
- 🏠 **Home screen & “Add to Home Screen”** — try your PWA’s install flow and standalone mode.
- 📌 **Always-on-top & draggable** — keep the phone beside your editor while you work.
- 🔄 **Self-updating** — new versions install themselves (see below).

<p align="center">
  <img src="screenshots/app.png" width="520" alt="DevPhone with its control rail beside the phone">
</p>

## Install

1. **[Download the latest `DevPhone Setup` installer.](https://github.com/flodisterhoft-ops/devphone-releases/releases/latest)**
2. Run it. Windows may warn that it’s from an unknown publisher (it isn’t code-signed yet) — click **More info → Run anyway**.
3. It installs just for you — no admin needed — and opens. That’s it.

## Updates are automatic

When a new version ships, DevPhone notices on launch, shows you what’s new, and updates itself. No re-downloading, no reinstalling.

<p align="center">
  <img src="screenshots/update.png" width="430" alt="In-app update with changelog and progress">
</p>

---

<sub>This repository hosts DevPhone’s downloads and update feed. Built with Electron + Playwright.</sub>

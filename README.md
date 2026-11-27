# Kompres Video

A lightweight **web-based video compression tool** built with Node.js and FFmpeg. It lets users upload a video, select a compression quality, and download a smaller file instantly—all from the browser.

---

## 📋 Table of Contents
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Running the App](#running-the-app)
- [Usage Guide](#usage-guide)
- [Screenshots](#screenshots)
- [Testing](#testing)
- [Contributing](#contributing)
- [License](#license)
- [Acknowledgements](#acknowledgements)

---

## ✨ Features
- **Drag‑and‑drop** video upload
- Choose **compression quality** (Low / Medium / High)
- Real‑time **progress bar** while compressing
- **FFmpeg‑powered** reduction of file size without noticeable quality loss
- One‑click **download** of the compressed video
- Responsive UI that works on desktop and mobile browsers

---

## 🛠️ Prerequisites
- **Node.js** (>= 18.x) – for the server and tooling
- **npm** or **yarn** – package manager
- **FFmpeg** installed and available in your system `PATH`
  - Windows: download from https://ffmpeg.org/download.html and add the `bin` folder to your `PATH`

---

## 📦 Installation
```bash
# Clone the repository
git clone https://github.com/Balhaa/kompres-video.git
cd kompres-video

# Install dependencies
npm install   # or `yarn install`
```

---

## ▶️ Running the App
```bash
# Start the development server
npm start   # defaults to http://localhost:3000
```
Open your browser and navigate to the printed address.

---

## 📖 Usage Guide
1. Click **Upload** and select a video file (MP4, MOV, AVI, etc.)
2. Choose the desired compression level:
   - **Low** – maximum size reduction, lower quality
   - **Medium** – balanced size & quality (default)
   - **High** – minimal size reduction, highest quality
3. Press **Compress** – a progress bar shows the FFmpeg operation
4. Once finished, click **Download** to save the compressed file

---

## 📸 Screenshots
*(Add screenshots to the `assets/` folder and reference them below)*

![Upload screen](assets/upload.png)
![Compression progress](assets/progress.png)
![Result download](assets/download.png)

---

## 🧪 Testing
```bash
# Run unit / integration tests (if any)
npm test
```
> No test suite is currently provided; feel free to add Jest or Mocha tests and submit a PR.

---

## 🤝 Contributing
Contributions are welcome! Please follow these steps:
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes with clear messages
4. Push to your fork and open a Pull Request
5. Ensure the project builds locally before submitting

Read the full [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on code style, commit messages, and issue reporting.

---

## 📄 License
This project is licensed under the **MIT License** – see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgements
- **FFmpeg** – the core engine for video processing
- **Express.js** – lightweight server framework
- Community contributors for bug reports and feature ideas

---

*Happy compressing!*
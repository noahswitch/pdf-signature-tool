# 📄 PDF Signature Tool

A **free, open-source, client-side PDF signature tool** that runs entirely in your browser. Add your name and date signature to any PDF without uploading it to a server.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![No Dependencies](https://img.shields.io/badge/dependencies-none-green.svg)
![Pure JavaScript](https://img.shields.io/badge/pure-JavaScript-yellow.svg)

## ✨ Features

- ✅ **100% Client-Side** - Your PDF never leaves your device
- ✅ **No Installation** - Works directly in any modern browser
- ✅ **Live Preview** - See exactly where your signature will appear
- ✅ **Multi-Page Support** - Navigate and sign any page
- ✅ **Customizable** - Add your name and custom date
- ✅ **Free & Open Source** - MIT Licensed

## 🚀 Live Demo

Try it now: **[https://noahswitch.github.io/pdf-signature-tool](https://noahswitch.github.io/pdf-signature-tool)**

## 📸 Screenshots

![PDF Signature Tool Screenshot](assets/screenshot.png)

## 🎯 How to Use

1. **Load your PDF** - Click "Load PDF" and select your file
2. **Enter your name** - Type your full name in the input field
3. **Set the date** - Pick a date (defaults to today)
4. **Click to place** - Click anywhere on the PDF to position your signature
5. **Download** - Click "Download Signed PDF" to save

## 🛠️ Technology Stack

- **[PDF.js](https://mozilla.github.io/pdf.js/)** - Render PDF pages to canvas
- **[pdf-lib](https://pdf-lib.js.org/)** - Modify and stamp PDFs
- **Pure HTML/CSS/JS** - No build tools, no frameworks

## 💻 Running Locally

### Option 1: Direct Open
Simply download `index.html` and open it in your browser. That's it!

### Option 2: Local Server (Recommended)
```bash
# Clone the repository
git clone https://github.com/slimaninino/pdf-signature-tool.git
cd pdf-signature-tool

# Serve with Python
python3 -m http.server 8080

# Or with Node.js
npx serve .


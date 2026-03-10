# Handwriting → Text Converter 🖋️💻

A futuristic, aesthetic web application that extracts handwritten text from images using Tesseract OCR. Built with Flask and styled with a modern glassmorphism effect.

![Application Screenshot](screenshot.png)

## ✨ Features
- **Futuristic UI**: Dark gradient, neon accents, and glassmorphism.
- **OCR Engine**: Tesseract OCR for text extraction.
- **Image Preview**: Visual feedback before conversion.
- **Animations**: Smooth loading and hover effects.
- **Copy to Clipboard**: Quick extraction export.

## 🛠️ Tech Stack
- **Backend**: Python (Flask)
- **OCR**: Pytesseract + Tesseract OCR
- **Image Processing**: Pillow
- **Frontend**: HTML5, Vanilla CSS3, JavaScript

## 🚀 Setup & Installation

1. **Install Tesseract OCR**:
   - **Windows**: Download from [UB-Mannheim](https://github.com/UB-Mannheim/tesseract/wiki).
   - **Important**: Add `C:\Program Files\Tesseract-OCR` to your system PATH or ensure `app.py` points to the correct path.

2. **Clone the repository**:
   ```bash
   git clone https://github.com/Soutikkk/Hand2Text.git
   cd Hand2Text
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the application**:
   ```bash
   python app.py
   ```
   Visit `http://127.0.0.1:5000` in your browser.

## 📸 Screenshots
The application features a sleek dark mode with neon purple and cyan accents.

---
Developed with ❤️ by Soutik

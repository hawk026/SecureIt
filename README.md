# 🔒 SecureIt – AI-Powered Multimedia Steganography

![Node.js](https://img.shields.io/badge/Node.js-Express-green)
![Gemini AI](https://img.shields.io/badge/AI-Google%20Gemini-blue)
![FFmpeg](https://img.shields.io/badge/Multimedia-FFmpeg-red)

---

## 📌 Project Overview

**SecureIt** is a full-stack web application that allows users to securely hide secret messages inside **images** and **videos**.

It features a modern dark-mode user interface and integrates **Google Gemini AI** to automatically convert uploaded audio voice notes into text before embedding them into media.

The system uses:

* **Least Significant Bit (LSB)** steganography for images
* A **custom frame-injection technique** for videos

Both methods ensure that the hidden information is visually undetectable.

---

## ✨ Key Features

* **Multi-media support**
  Hide secret data inside **PNG images** and **MKV videos**.

* **AI Speech-to-Text**
  Uses the **Google Gemini API** to convert uploaded audio files into text payloads automatically.

* **Video steganography with lossless processing**
  Uses **FFmpeg** with the **FFV1 lossless codec** to embed data into video frames without corruption caused by compression.

* **Secure authentication system**
  User signup and login to protect encoding and decoding history.

* **Smart optimization**
  Automatically selects the smallest possible resolution that can safely fit the message size.

---

## 🛠️ Tech Stack

### Frontend

* HTML
* CSS
* JavaScript (browser-based)

### Backend

* Node.js
* Express.js

### AI Service

* Google Gemini API (Speech-to-Text)

### Media Processing

* FFmpeg (via fluent-ffmpeg)
* Jimp

### Storage / Authentication (Prototype)

* JSON-based local storage

---

## 📸 Screenshots

* Home page
  <img width="1859" height="928" alt="image" src="https://github.com/user-attachments/assets/edc7ce25-687f-4a74-9404-97f3dadbce77" />

* Encode page
  <img width="1700" height="851" alt="image" src="https://github.com/user-attachments/assets/33a99abe-c671-4fc6-b75e-df0dda6d395a" />

* Decode page
  <img width="1700" height="851" alt="image" src="https://github.com/user-attachments/assets/cc842446-9641-49fa-9649-4c77c17af106" />


---

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/yourusername/SecureIt.git
cd SecureIt
```

---

### 2. Install dependencies

```bash
npm install
```

---

### 3. Configure environment variables

Create a `.env` file in the root directory:

```env
GEMINI_API_KEY=your_api_key_here
```

---

### 4. Install FFmpeg

Make sure FFmpeg is installed and available in your system PATH.

**Windows**

```bash
winget install ffmpeg
```

**Linux**

```bash
sudo apt install ffmpeg
```

---

### 5. Run the server

```bash
node server.js
```

---

### 6. Open the application

```
http://localhost:3000
```


## 🎯 Use-Cases

* Secure private communication through multimedia
* Academic demonstrations of steganography
* AI-assisted message embedding from voice notes
* Multimedia security research projects

---

This project is intended for educational and research purposes.

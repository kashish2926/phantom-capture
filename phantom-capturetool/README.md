# ☠ PhantomCapture v2.0
### Advanced Security Awareness & Social Engineering Assessment Suite

---

## 📋 Project Overview

**PhantomCapture** is a next-generation social engineering simulation framework designed for **cybersecurity education** and **authorized penetration testing**. This project demonstrates how modern phishing campaigns operate, helping security professionals understand attack vectors to build better defenses.

### 🎯 Features

| Feature | Description |
|---------|-------------|
| **4 Platform Templates** | Instagram, Snapchat, Amazon, Flipkart — pixel-perfect login clones |
| **Smart URL Generation** | Masked phishing URLs with custom display domains |
| **QR Code Generator** | Dynamic QR codes for each campaign — downloadable as PNG |
| **Real-Time Dashboard** | Live credential capture monitoring with forensic data |
| **Multi-Tunnel Support** | Ngrok, Cloudflared, Serveo, or Localhost |
| **Python Capture Engine** | Flask-based server with JSON export & REST API |
| **Hacker UI** | Dark theme with particle effects, terminal aesthetics, green-on-black design |
| **Professional About Page** | Certificate-style layout with student/institution details |

---

## 🚀 Quick Start Guide

### Option 1: Using the Static Website (Demo)

1. Open `index.html` in any browser
2. Navigate through Home → Launch Pad → Research → Team
3. Use the Launch Pad to simulate campaign generation
4. QR codes generate dynamically using QRServer API

### Option 2: Full Setup with Capture Server

#### Prerequisites
- Python 3.8+
- Ngrok / Cloudflared (for public URL)

#### Step 1: Start the Capture Server
```bash
cd server
pip install -r requirements.txt
python server.py 8080
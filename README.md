# CyberBullying Detection AI - Advanced Threat Detection System

![Banner](https://img.shields.io/badge/Status-Active-brightgreen)
![Language](https://img.shields.io/badge/Language-HTML/CSS/JS-blue)
![Theme](https://img.shields.io/badge/Theme-Dark/Light-purple)

**CyberBullying Detection AI** is a professional, responsive, and standalone web application designed to help users identify and analyze potential cyberbullying content in real-time. By leveraging a weighted detection algorithm, the system classifies threats, tracks analytics, and provides actionable recommendations to ensure online safety.

---

## 🚀 Key Features

- **🔍 Real-Time Content Analysis**: Instant scanning of social media comments, messages, or posts for harmful patterns.
- **⚖️ Weighted Detection Engine**: Categorizes threats into **Critical**, **High**, **Medium**, and **Low** severity levels based on keyword weight and frequency.
- **📊 Analytics Dashboard**: Comprehensive tracking of total scans, threat frequency, safety rate, and average confidence scores.
- **📁 Data History & Export**: Automatic local logging of recent analysis results, with the ability to export history to **CSV**.
- **🌗 Adaptive UI**: A premium, glassmorphic design that supports both **Dark Mode** and **Light Mode**.
- **🛡️ Actionable Insights**: Provides specific recommendations based on the detected severity of the content.
- **💾 Local Persistence**: All data is stored in the browser's local storage, ensuring your history and stats are saved between sessions.

---

## 🛠️ Technology Stack

- **Core**: HTML5, Vanilla JavaScript (ES6+), Vanilla CSS3.
- **Typography**: [Inter](https://fonts.google.com/specimen/Inter) via Google Fonts.
- **Iconography**: [Font Awesome](https://fontawesome.com/).
- **Animations**: CSS3 transitions and keyframe animations for a fluid user experience.

---

## 📂 Project Structure

```text
Cyberbulling/
├── Cyberbulling/
│   └── cyberbullying-detector.html  # Main Application File
└── README.md                        # Documentation
```

---

## 🚦 Getting Started

### 1. Prerequisites
Since this is a standalone web application, you only need a modern web browser (Google Chrome, Firefox, Safari, or Microsoft Edge).

### 2. Installation
No installation is required. Simply download the repository and locate the HTML file.

### 3. Execution
Double-click `cyberbullying-detector.html` within the `Cyberbulling` folder to launch the application in your browser.

---

## 🧠 How the Engine Works

The detection system uses a pre-weighted keyword dictionary to evaluate text:

- **Critical (5.0)**: Major threats (self-harm incitement, violent threats).
- **High (4.0)**: Hate speech and severe bigotry.
- **Medium (3.0)**: Harassment, insults, and personal attacks.
- **Low (2.0)**: Toxic language and minor derogatory terms.

The **Confidence Score** is calculated using:
`Confidence = MIN(100, (Total_Weighted_Score * 15) + 20)`

---

## 🤝 Contributing
Contributions are welcome! If you have suggestions for improving the detection algorithm or the UI, feel free to open a pull request.

## ⚖️ Disclaimer
*This tool is intended for educational purposes and ethical awareness. While it is highly capable of identifying common bullying patterns, no automated system is 100% accurate. Always use human judgment for final moderation decisions.*

---
Designed with ❤️ for Digital Safety.

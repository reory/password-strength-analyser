# 🔢 Password Strength Analyser

![Last Commit](https://img.shields.io/github/last-commit/reory/password-strength-analyser?cacheSeconds=60)
![Repo Size](https://img.shields.io/github/repo-size/reory/password-strength-analyser?cacheSeconds=60)
![License](https://img.shields.io/badge/License-MIT-green)

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![CustomTkinter](https://img.shields.io/badge/CustomTkinter-1E90FF?style=for-the-badge)

A lightweight password strength analysis tool built with Python, NumPy, and CustomTkinter. The project demonstrates password scoring techniques, real-time security feedback, and desktop application development.

---

## 📑 Table of Contents

- [Why This Project Exists](#-why-this-project-exists)
- [Key Features](#-key-features)
- [Screenshots](#️-screenshots)
- [Installation & Setup](#️-installation--setup)
- [Project Structure](#-project-structure)
- [Usage](#-usage)
- [Password Audit Logging](#️-password-audit-logging)
- [How It Works (The NumPy Logic)](#-how-it-works-the-numpy-logic)
- [Tech Stack](#-tech-stack)
- [Roadmap Features](#️-roadmap-features)

---

## 🎯 Why This Project Exists

Weak or reused passwords remain a common cause of security incidents.

This project demonstrates password strength analysis, basic security auditing concepts, and desktop application development using Python, NumPy, and CustomTkinter. Passwords are analysed locally and never stored.

---

## ✨ Key Features

- Real-time password strength analysis
- NumPy-assisted scoring engine
- Modern CustomTkinter user interface
- Colour-coded strength indicators
- Password audit logging
- Regex-based complexity checks
- Safe logging without storing passwords
- Lightweight desktop application

---

## 📸 Screenshots

**Weak Password**
- Short, predictable passwords receive a low security score and are flagged as high risk.
![App Screenshot](screenshots/weak.png)

**Moderate Password**
- Improved length and character variety result in a moderate security rating.
![App Screenshot](screenshots/moderate.png)

**Strong Password**
- Length, complexity, and character diversity combine to achieve a strong security rating.
![App Screenshot](screenshots/strong.png)

---

## 🛠️ Installation & Setup

### Clone the repository:

```Bash
git clone https://github.com/reory/password-strength-analyser.git
cd password-strength-sim
```
### Create a virtual environment

```bash
uv venv .venv
```
### Activate the environment

```bash
#Windows
.venv\Scripts\activate
```

```bash
# Linux / macOS
source .venv/bin/activate
```

### Install dependencies:

```Bash
uv sync
```

### Run the application:

```Bash
uv run python gui.py
```

---

## 📁 Project Notes

```plaintext
password-strength-analyser/
├── screenshots/          # Example application screenshots
│   ├── weak.png          # Weak password assessment
│   ├── moderate.png      # Moderate password assessment
│   └── strong.png        # Strong password assessment
├── gui.py                # Main application and scoring logic
├── pyproject.toml        # Project metadata and dependencies
├── uv.lock               # Locked dependency versions
├── password_log.log      # Password audit activity log
└── README.md             # Project documentation
```

---

## 🚀 Usage

1. Launch the application.
2. Enter a password in the input field.
3. The scoring engine evaluates:
   - Length
   - Uppercase characters
   - Digits
   - Special characters
4. A strength rating is displayed instantly.

---

## 🛡️ Password Audit Logging

The application records password assessment activity to a local log file while ensuring that raw password values are never stored. This demonstrates basic security auditing practices and provides a lightweight audit trail for analysis events.

Example:

```Plain Text
2026-12-03 10:22:01 - INFO - Audit performed | Score: 15 | Strength: Moderate 😁
```

---

## 🧠 How It Works (The NumPy Logic)

This project demonstrates how NumPy can be utilised outside traditional data science workflows.

By using vectorised operations such as `np.clip()` and `np.select()`, password metrics can be processed efficiently whilst keeping the scoring logic concise and maintainable.

---

## 👨🏽‍💻 Tech Stack

### Python
- Core application logic.

### NumPy
- Vectorised password scoring and categorisation.

### CustomTkinter
- Modern desktop user interface.

### Regex
- Character pattern detection and validation.

### Logging
- Audit trail generation and diagnostic output.

### UV
- Modern Python package and environment management.

---

## 🛣️ Roadmap Features

- [ ] Common password blacklist support
- [ ] Password policy compliance checks
- [ ] Shannon entropy-based password analysis
- [ ] Breached password detection
- [ ] Secure password generator
- [ ] Excel/docx audit report

---

* **Built By Roy Peters** 😁 [![LinkedIn](https://img.shields.io/badge/LinkedIn-Roy%20Peters-blue?logo=linkedin)](https://www.linkedin.com/in/roy-p-74980b382/)
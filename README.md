# PythonEncoder

*Publication date: 23/7/2026*

> [!NOTE]
> **Iker Marín López (IML15)**
>
> Cybersecurity Engineer (Universidad Rey Juan Carlos)
>
> **Links:** 🔗 [LinkedIn](https://www.linkedin.com/in/iker-marin-lopez-90791b379/) | 🐱 [GitHub](https://github.com/IML15) | 📥 [Telegram](https://t.me/hueco44)


This repository shows a Python-based Folder Encryption Tool designed to secure sensitive data locally.
Using industry-standard **AES-256 encryption** the application allows users to securely lock and protect
entire directories with a master password, preventing unauthorized access to private files.


> [!WARNING]
> This document has been created for educational purposes in a controlled 
environment. The author is not responsible for any misuse of the information presented herein.

---

## 👾 Setup & Installation

### 1. Tkinter (required by the graphical interface)

The window uses Tkinter, which some Python installations do not include. If you get
`ModuleNotFoundError: No module named '_tkinter'`, install it for your Python version:

```bash
# macOS (Python from Homebrew) — match your Python version, e.g. 3.14
brew install python-tk@3.14

# Debian / Ubuntu
sudo apt install python3-tk
```

The official installers from python.org (Windows / macOS) already include it.

### 2. Virtual environment and dependencies

```bash
# Create and activate a virtual environment
python3 -m venv .venv
source .venv/bin/activate    # Linux / macOS
# .venv\Scripts\activate     # Windows

# Install dependencies
pip install -r requirements.txt
```

## 💻 Usage

```bash
python src/PythonEncoder.py
```

The terminal shows the IML15 signature and then the encryption window opens.

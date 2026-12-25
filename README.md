# OSIENT-LOCATION-TRCKING


# BLACK-WOLF – OSINT & Location Toolkit

**Project Type:** Educational Cybersecurity Project  
**Programming Language:** Python  
**Supported Platforms:** Windows & Linux  
**Environment:** Kali Linux, Ubuntu, Windows 10/11

### Project Overview

BLACK-WOLF is a Python-based OSINT and reconnaissance toolkit developed for educational cybersecurity research.

The project demonstrates how different reconnaissance techniques and publicly available information sources can be integrated into a terminal-based interface.

### Features

- IP Intelligence
- Domain Information Lookup
- DNS and Subdomain Discovery
- Port Scanning for Authorized Lab Systems
- Phone Number Metadata Analysis
- Username Enumeration
- Password Breach Awareness
- Local Report and Log Management
- Geographic Data Visualization

### Technologies Used

- Python 3
- Requests
- PhoneNumbers
- Folium
- REST APIs
- Linux & Windows Terminal

### Installation

Clone or download the project, extract its files, create a Python virtual environment, and install the required dependencies using `requirements.txt`.

### Educational Objectives

1. Understand OSINT fundamentals.
2. Learn Python-based reconnaissance.
3. Understand network and domain information.
4. Practice authorized security testing.
5. Learn cross-platform Python environment setup.

### Disclaimer

This project is intended for educational purposes and authorized cybersecurity research only.

Use only systems, accounts, domains and information that you own or have explicit permission to examine.

Location, camera and device-data collection functionality is excluded from the educational setup unless implemented with clear, informed consent and appropriate privacy safeguards.

**Project: BLACK-WOLF**  
**Category: Educational Cybersecurity / OSINT Research**


Recommended project folder structure:

BLACK-WOLF/
│
├── blackwolf.py
├── requirements.txt
├── config.json
│
├── core/
│   ├── banner.py
│   ├── config.py
│   ├── notify.py
│   └── utils.py
│
├── modules/
│   ├── osint.py
│   └── recon.py
│
└── loot/
    └── reports/ 


    
Step 1 – Extract ZIP

ZIP file-ஐ Extract செய்து project folder-க்குள் செல்லவும்.

Step 2 – Open CMD / PowerShell
cd "C:\Path\To\OSINT and location"


Step 3 – Check Python
python --version


Python 3.12 பரிந்துரைக்கப்படுகிறது.

Step 4 – Create virtual environment
python -m venv .venv


Step 5 – Activate environment
.venv\Scripts\activate


Step 6 – Upgrade pip
python -m pip install --upgrade pip


Step 7 – Install dependencies
pip install -r requirements.txt


Step 8 – Verify packages
pip show requests phonenumbers folium


இந்த installation commands dependencies-ஐ நிறுவுவதற்கானவை; ZIP-ல் உள்ள பாதுகாப்பற்ற Trap functionality-ஐ பாதுகாப்பானதாக மாற்றுவதில்லை.\




3. Linux / Kali Linux installation commands
Ubuntu / Debian / Kali Linux
Step 1 – Update packages
sudo apt update


Step 2 – Install Python
sudo apt install python3 python3-pip python3-venv unzip -y


Step 3 – Extract project
unzip "OSINT and location(1).zip"


Step 4 – Enter project folder
cd "OSINT and location"


Step 5 – Create virtual environment
python3 -m venv .venv


Step 6 – Activate environment
source .venv/bin/activate


Step 7 – Upgrade pip
python -m pip install --upgrade pip


Step 8 – Install dependencies
pip install -r requirements.txt


Step 9 – Verify installation
pip list


4. Safe project execution
இந்த project-ஐ run செய்வதற்கு முன்பு:
1. Main menu-ல் உள்ள Trap & Fingerprint option 5-ஐ disable செய்யவும்.
2. bot.py-ஐ இயக்க வேண்டாம்; அதில் location/camera trap functionality உள்ளது.
3. Real passwords அல்லது பிறருடைய personal information பயன்படுத்த வேண்டாம்.
பாதுகாப்பான menu options மட்டும் வைத்த பிறகு:

Windows:
python blackwolf.py


Linux / Kali:
python3 blackwolf.py


5. Terminal menu descriptions
Option	Function	Description
1	IP Intelligence	IP address பற்றிய public information
2	Port Scanner	உன் சொந்த test server-ன் open ports
3	Phone Recon	Test phone number metadata
4	Domain Intel	உன் domain மற்றும் DNS தகவல்கள்
5	Trap & Fingerprint	Disabled – unsafe collection functionality
6	OSINT	Username மற்றும் test password breach checking
7	Settings	Configuration
8	Full Scan	Authorized lab target-க்கான combined scan
6. GitHub / Educational post description
கீழே நேரடியாகப் பயன்படுத்தக்கூடிய project description:

# TzCyberNinja-C2 Documentation

<div align="center">
  <img src="https://github.com/user-attachments/assets/d91a25ae-ab43-4ec6-9069-461a2887ddfc" alt="TzCyberNinja Logo" width="200"/>
  
  [![Python Version](https://img.shields.io/badge/Python-3.8%2B-blue)](https://www.python.org)
  [![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)
  [![Documentation](https://img.shields.io/badge/Documentation-Wiki-orange)](wiki.md)
</div>

## 📋 Table of Contents
- [Introduction](#introduction)
- [Features](#features)
- [Installation](#installation)
- [Configuration](#configuration)
- [Building Payloads](#building-payloads)
- [Payload Delivery](#payload-delivery)
- [Server Setup](#server-setup)
- [Security Considerations](#security-considerations)

## 🚀 Introduction

Welcome to **TzCyberNinja-C2**, a sophisticated Command and Control (C2) infrastructure designed for ethical security research and penetration testing. This powerful framework enables security professionals to conduct controlled and efficient security assessments while maintaining operational security.

### Key Benefits
- 🛡️ **Modular Architecture**: Easily extendable and customizable
- 🎯 **Stealth Operations**: Designed for covert security testing
- 🔄 **Automated Workflows**: Streamline post-exploitation activities
- 🏗️ **Flexible Deployment**: Adaptable to various testing scenarios

## ⚙️ Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/TzCyberNinja-C2.git
cd TzCyberNinja-C2
```

2. Install dependencies:
```bash
pip3 install -r requirements.txt
```

## 🔧 Configuration

### Client Configuration
1. Edit `cmdshell-spwaned-silent(FUD).c`:
   - Update server IP and PORT on lines 314-315
   ![Configuration Example](https://github.com/user-attachments/assets/d91a25ae-ab43-4ec6-9069-461a2887ddfc)

2. Edit `cmdshell-With-CMD-POPUP.c`:
   - Update server IP and PORT on lines 85-86
   ![Configuration Example](https://github.com/user-attachments/assets/5205ed3d-05fa-49e4-80c1-06e7ffa6f26e)

## 🛠️ Building Payloads

1. Run the build script:
```bash
python3 buildPayload.py
```
![Build Process](https://github.com/user-attachments/assets/78690fd3-eaad-454a-af33-c03b41d99827)

2. Select payload type:
   - Choose option 1 to view and build available payloads
   ![Payload Selection](https://github.com/user-attachments/assets/747458c2-cc58-4066-9dd6-21be00464975)
   ![Payload Options](https://github.com/user-attachments/assets/62db0bb5-3bfd-4ef1-bf57-c1a6e63412a0)

## 📦 Payload Delivery

TzCyberNinja-C2 includes a built-in FUD (Fully Undetectable) engine for silent payload delivery:

1. Host your payload on a web server
2. Use the direct URL for delivery (e.g., `https://example.com/payload.exe`)
![Delivery Method](https://github.com/user-attachments/assets/5adf2e28-065a-42d1-85c8-07c7db9b660f)

## 🖥️ Server Setup

Start the C2 server:
```bash
python3 server2.py
```

## ⚠️ Security Considerations

- Always obtain proper authorization before testing
- Use in controlled environments only
- Follow responsible disclosure practices
- Maintain operational security
- Document all testing activities

---

<div align="center">
  <sub>Built with ❤️ by AuxGrep</sub>
</div>



# TzCyberNinja-C2 Documentation

<div align="center">
  <img src="https://github.com/user-attachments/assets/b258696e-3fb1-464d-93ca-b0eeb91b8c9e" alt="TzCyberNinja Logo" width="300"/>
  
  [![Python Version](https://img.shields.io/badge/Python-3.8%2B-blue)](https://www.python.org)
  [![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)
  [![Documentation](https://img.shields.io/badge/Documentation-Wiki-orange)](wiki.md)
  [![Security](https://img.shields.io/badge/Security-Advanced-red)](SECURITY.md)
</div>

## 📋 Table of Contents
- [Introduction](#introduction)
- [Features](#features)
- [Installation](#installation)
- [Configuration](#configuration)
- [Building Payloads](#building-payloads)
- [Payload Delivery](#payload-delivery)
- [Server Setup](#server-setup)
- [Command Reference](#command-reference)
- [Security Considerations](#security-considerations)
- [Troubleshooting](#troubleshooting)

## 🚀 Introduction

Welcome to **TzCyberNinja-C2**, a sophisticated Command and Control (C2) infrastructure designed for ethical security research and penetration testing. This powerful framework enables security professionals to conduct controlled and efficient security assessments while maintaining operational security.

### Key Benefits
- 🛡️ **Modular Architecture**: Easily extendable and customizable
- 🎯 **Stealth Operations**: Designed for covert security testing
- 🔄 **Automated Workflows**: Streamline post-exploitation activities
- 🏗️ **Flexible Deployment**: Adaptable to various testing scenarios
- 🔒 **Advanced Security**: Built-in encryption and obfuscation
- 📊 **Real-time Monitoring**: Comprehensive session management

## ⚙️ Installation

1. Clone the repository:
```bash
git clone https://github.com/AuxGrep/TzCyberNinja-C2
cd TzCyberNinja-C2
```

2. Install dependencies:
```bash
pip3 install -r requirements.txt
sudo apt install mingw-w64
```

3. Verify installation:
```bash
python3 --version
pip3 list | grep -E "required-package-1|required-package-2"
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

1. Start the C2 server:
```bash
python3 server2.py
```
![Server Interface](https://github.com/user-attachments/assets/8f7a518c-d6c1-48d8-9a6b-a5fced86434d)

## 📝 Command Reference

Use `HELP` to see available commands:

| Command | Description | Example |
|---------|-------------|---------|
| `lhost` | Set listener IP | `lhost 192.168.1.100` |
| `lport` | Set listener port | `lport 4444` |
| `iflag` | Agent verification flag | `iflag index.html (this is recommended)` |

![Command Interface](https://github.com/user-attachments/assets/0eb3b6dd-1994-4e67-9134-a80c31cfb098)

### Additional Commands
- `session` - List active sessions
- `interact` - Interact with a specific session
- `background` - Send session to background
- `exit` - Exit current session

## ⚠️ Security Considerations

- Always obtain proper authorization before testing
- Use in controlled environments only
- Follow responsible disclosure practices
- Maintain operational security
- Document all testing activities
- Regularly update dependencies
- Monitor system resources
- Implement proper logging

## 🔍 Troubleshooting

### Common Issues
1. **Connection Refused**
   - Verify IP and port configuration
   - Check firewall settings
   - Ensure server is running

2. **Payload Not Executing**
   - Verify payload compilation
   - Check antivirus exclusions
   - Validate delivery method

3. **Server Not Starting**
   - Check Python version
   - Verify dependencies
   - Check port availability

---

<div align="center">
  <sub>Built with ❤️ by AuxGrep</sub>
  <br>
  <sub>For support, please open an issue on GitHub</sub>
</div>



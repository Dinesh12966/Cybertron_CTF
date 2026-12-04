# 🤖 Cybertron — Boot2Root CTF

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Platform-VirtualBox-blue?style=for-the-badge](https://img.shields.io/badge/Platform-VirtualBox-blue?style=for-the-badge)">
&#x20; \<img src="[https://img.shields.io/badge/Difficulty-Medium-orange?style=for-the-badge](https://img.shields.io/badge/Difficulty-Medium-orange?style=for-the-badge)">
&#x20; \<img src="[https://img.shields.io/badge/OS-Ubuntu%2018.04.6-orange?style=for-the-badge](https://img.shields.io/badge/OS-Ubuntu%2018.04.6-orange?style=for-the-badge)">
&#x20; \<img src="[https://img.shields.io/badge/Type-Boot2Root-red?style=for-the-badge](https://img.shields.io/badge/Type-Boot2Root-red?style=for-the-badge)">
\</p>

## 📌 Overview

Cybertron is a custom Boot2Root Capture The Flag (CTF) virtual machine designed to provide hands-on experience in penetration testing, network enumeration, web application exploitation, and Linux privilege escalation.

The machine is inspired by the Transformers universe and includes multiple vulnerabilities and hidden clues that players must discover to obtain user-level access and ultimately root privileges.

This challenge is intended for beginner-to-intermediate cybersecurity enthusiasts.

## 📥 Download

\<p align="center">   \<a href="[https://drive.google.com/file/d/1r00uACU6RyHpibPhXWfHBYUunedo6ICt/view?usp=drive_link](https://drive.google.com/file/d/1r00uACU6RyHpibPhXWfHBYUunedo6ICt/view?usp=drive_link)">     \<img src="[https://img.shields.io/badge/Download-Cybertron%20OVA-success?style=for-the-badge&logo=google-drive](https://img.shields.io/badge/Download-Cybertron%20OVA-success?style=for-the-badge\&logo=google-drive)">   \</a> \</p>

**Virtual Machine:** Cybertron

**Format:** OVA (VirtualBox)

**Download:** [Google Drive — Cybertron Boot2Root](https://drive.google.com/file/d/1r00uACU6RyHpibPhXWfHBYUunedo6ICt/view?usp=drive_link)

## 🎯 Objectives

- Enumerate the target machine and identify exposed services.
- Discover hidden information and credentials.
- Obtain initial access to the target system.
- Capture the User Flag.
- Identify and exploit a Linux privilege escalation vulnerability.
- Obtain root access and capture the Root Flag.

## 🛠️ Requirements

- Oracle VirtualBox
- Kali Linux or another penetration testing distribution
- Nmap
- Burp Suite
- DIRB
- SMBMap
- ExifTool
- Steghide
- Netcat

## 🚀 Setup Instructions

1. Download the Cybertron OVA file using the link above.
2. Open Oracle VirtualBox.
3. Navigate to **File → Import Appliance**.
4. Select the downloaded Cybertron OVA.
5. Import the virtual machine.
6. Configure the attacker and target machines on the same isolated lab network.
7. Start the Cybertron VM.
8. Begin enumeration from your Kali Linux machine.

## 🔍 Skills Practiced

- Network Enumeration
- FTP Enumeration
- SMB Enumeration
- Web Application Security Testing
- Credential Discovery
- Metadata Analysis
- Steganography
- SSH Access
- Linux Privilege Escalation
- Sudo Misconfiguration Exploitation
- Penetration Testing Methodology

## 🧩 Attack Path

```text
Reconnaissance
      ↓
Service Enumeration
      ↓
FTP Information Disclosure
      ↓
Web Application Enumeration
      ↓
Credential Discovery
      ↓
Metadata & Steganography Analysis
      ↓
SSH Initial Access
      ↓
User Flag
      ↓
Sudo Privilege Escalation
      ↓
Root Access
      ↓
Root Flag
```

## 🏁 Flags

- User Flag: `userflag.txt`
- Root Flag: `rootflag.txt`

\<details> \<summary>⚠️ Spoiler Warning — View Walkthrough\</summary>

The detailed penetration testing methodology, exploitation steps, screenshots, and remediation recommendations are documented in the Cybertron Boot2Root penetration testing report.

\</details>

## 📄 Documentation

The project includes a technical penetration testing report covering:

- Reconnaissance and enumeration
- Exploitation methodology
- Initial access
- Privilege escalation
- Flag retrieval
- Security findings
- Remediation recommendations

## ⚠️ Disclaimer

Cybertron is intended for educational purposes and authorized cybersecurity testing only.

Do not attempt to use the techniques demonstrated in this machine against systems without explicit permission.

The virtual machine should be deployed in an isolated lab environment.

## 👨‍💻 Author

**Jillala Dinesh**

Cybersecurity Enthusiast | VAPT | Offensive Security

- GitHub: [Dinesh12966](https://github.com/Dinesh12966)
- LinkedIn: [Dinesh Jillala](https://www.linkedin.com/in/dinesh-jillala-b0a180297/)

---

\<p align="center">
&#x20; \<b>Think like an attacker. Secure like a defender.\</b>
\</p>

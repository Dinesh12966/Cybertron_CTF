# 🤖 Cybertron | Boot2Root CTF

\<p align="center">   \<img src="[https://img.shields.io/badge/CTF-Boot2Root-red?style=flat-square](https://img.shields.io/badge/CTF-Boot2Root-red?style=flat-square)">   \<img src="[https://img.shields.io/badge/Difficulty-Medium-orange?style=flat-square](https://img.shields.io/badge/Difficulty-Medium-orange?style=flat-square)">   \<img src="[https://img.shields.io/badge/Platform-VirtualBox-blue?style=flat-square](https://img.shields.io/badge/Platform-VirtualBox-blue?style=flat-square)">   \<img src="[https://img.shields.io/badge/OS-Ubuntu-lightgrey?style=flat-square](https://img.shields.io/badge/OS-Ubuntu-lightgrey?style=flat-square)"> \</p>

## About

**Cybertron** is a custom Boot2Root Capture The Flag machine inspired by the Transformers universe.

The machine is designed to provide hands-on experience in penetration testing through a series of vulnerabilities, hidden clues, and privilege escalation challenges.

The objective is to gain initial access, capture the user flag, and ultimately obtain root access.

## Download

### [⬇️ Download Cybertron OVA](https://drive.google.com/file/d/1r00uACU6RyHpibPhXWfHBYUunedo6ICt/view?usp=drive_link)

| Details          | Information        |
| ---------------- | ------------------ |
| Machine          | Cybertron          |
| Format           | OVA                |
| Platform         | VirtualBox         |
| Operating System | Ubuntu 18.04.6 LTS |
| Difficulty       | Medium             |
| Category         | Boot2Root          |
| Flags            | User + Root        |

## Objectives

- Enumerate exposed services and attack surfaces.
- Discover hidden credentials and information.
- Exploit web application vulnerabilities.
- Gain initial SSH access.
- Capture the User Flag.
- Exploit a Linux privilege escalation misconfiguration.
- Obtain root access.

## Skills & Tools

**Tools:** Nmap · Burp Suite · DIRB · SMBMap · ExifTool · Steghide · Netcat

**Skills:**

- Network Enumeration
- FTP & SMB Enumeration
- Web Application Penetration Testing
- Credential Discovery
- Metadata Analysis
- Steganography
- SSH Initial Access
- Linux Privilege Escalation

## Attack Path

```text
Reconnaissance
    ↓
Service Enumeration
    ↓
FTP & Web Enumeration
    ↓
Credential Discovery
    ↓
Metadata & Steganography
    ↓
SSH Initial Access
    ↓
User Flag
    ↓
Sudo Misconfiguration
    ↓
Root Access
    ↓
Root Flag
```

## Setup

1. Download the Cybertron OVA.
2. Open VirtualBox.
3. Select **File → Import Appliance**.
4. Import the OVA file.
5. Configure an isolated lab network.
6. Start the VM.
7. Begin enumeration from Kali Linux.

## Documentation

A detailed penetration testing report covers:

- Enumeration methodology
- Exploitation steps
- Initial access
- Privilege escalation
- Flag capture
- Security findings
- Remediation recommendations

## Disclaimer

Cybertron is developed for educational purposes and authorized security testing only.

Deploy the machine in an isolated lab environment. Do not target systems without explicit permission.

## Author

**Jillala Dinesh**

Cybersecurity | VAPT | Offensive Security

[GitHub](https://github.com/Dinesh12966) · [LinkedIn](https://www.linkedin.com/in/dinesh-jillala-b0a180297/)

---

\<p align="center">
&#x20; \<i>Think like an attacker. Secure like a defender.\</i>
\</p>

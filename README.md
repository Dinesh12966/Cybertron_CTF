<div align="center">

# 🤖 Cybertron — Boot2Root CTF Machine

**A custom-built vulnerable Linux virtual machine simulating a realistic multi-stage penetration test from black-box reconnaissance to root compromise.**

[![Platform](https://img.shields.io/badge/Platform-VirtualBox%20(.ova)-183A61?style=for-the-badge&logo=virtualbox&logoColor=white)](https://drive.google.com/file/d/1r00uACU6RyHpibPhXWfHBYUunedo6ICt/view?usp=sharing)
[![OS](https://img.shields.io/badge/OS-Ubuntu%2018.04.6%20LTS-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)](#machine-specifications)
[![Difficulty](https://img.shields.io/badge/Difficulty-Easy%20%E2%80%93%20Medium-2ea44f?style=for-the-badge)](#machine-specifications)
[![Methodology](https://img.shields.io/badge/Report-PTES%20%2F%20NIST%20SP%20800--115-0078D4?style=for-the-badge)](./walkthrough/Cybertron_Boot2Root_CTF_Writeup.pdf)

[⬇️ Download VM (`cybertron.ova`)](https://drive.google.com/file/d/1r00uACU6RyHpibPhXWfHBYUunedo6ICt/view?usp=sharing) • [📄 Official Pentest Walkthrough (PDF)](./walkthrough/Cybertron_Boot2Root_CTF_Writeup.pdf) • [🚀 Setup Guide](#lab-setup--installation) • [💡 Progressive Hints](#progressive-hints-spoiler-protected)

</div>

---

## 📌 Project Overview

**Cybertron** is a standalone, Transformers-themed **Boot2Root Capture The Flag (CTF)** virtual machine engineered from scratch to demonstrate end-to-end offensive security engineering, vulnerability chaining, and defensive remediation.

Rather than relying on obscure zero-days, Cybertron models five real-world misconfigurations commonly encountered in internal network assessments—chained together so an attacker must correlate evidence across network services, web authentication, file metadata, steganography, and Linux privilege boundaries to achieve full system compromise.

---

## 🖥️ Machine Specifications

| Parameter | Specification |
| :--- | :--- |
| **Machine Name** | `Cybertron` (Hostname: `cybertron`) |
| **Operating System** | Ubuntu 18.04.6 LTS (Linux Kernel 4.15–5.19) |
| **Image Format / Size** | VirtualBox Appliance (`cybertron.ova`, ~1.3 GB) |
| **Difficulty** | Beginner to Intermediate (Easy–Medium) |
| **Networking** | DHCP enabled (Tested on isolated VirtualBox lab subnet) |
| **Starting State** | Fully black-box (no credentials provided) |
| **Objectives** | Capture `userflag.txt` and `rootflag.txt` |

---

## 🎯 Skills & Security Concepts Demonstrated

This lab was designed and documented to reflect practical **Vulnerability Assessment and Penetration Testing (VAPT)** workflows:

* **Network & Service Reconnaissance:** Host discovery, full 65,535-port TCP scanning, service fingerprinting, and non-standard port identification (`nmap`).
* **Unauthenticated Service Auditing:** Enumerating misconfigured FTP (`vsftpd`) anonymous access and SMB (`Samba`) null sessions (`smbclient`, `smbmap`).
* **Web Application Security:** Directory brute-forcing (`dirb`), REST/JSON authentication analysis, and automated credential testing without rate limiting (`Burp Suite Intruder`).
* **Digital Forensics & OSINT Clues:** Image EXIF metadata inspection (`exiftool`) and steganographic payload extraction (`steghide`).
* **Linux Privilege Escalation:** Auditing `sudo` policies (`sudo -l`) and exploiting overly permissive `NOPASSWD` rules via GTFOBins (`nmap` NSE Lua scripting).
* **Defensive Remediation Reporting:** Full root-cause and hardening documentation mapped to every exploited misconfiguration.

---

## ⬇️ Download

Download the pre-configured VirtualBox image directly from Google Drive:

* **File:** `cybertron.ova` (~1.3 GB)
* **Direct Link:** [Download `cybertron.ova` via Google Drive](https://drive.google.com/file/d/1r00uACU6RyHpibPhXWfHBYUunedo6ICt/view?usp=sharing)

> **⚠️ Safety Notice:** This machine is intentionally vulnerable. Deploy it **only** inside an isolated virtual network (Host-Only Adapter or VirtualBox NAT Network). Never expose it to a public or production network.

---

## 🚀 Lab Setup & Installation

### Prerequisites
* [Oracle VirtualBox](https://www.virtualbox.org/) (recommended hypervisor)
* An attacking VM on the same isolated virtual network (e.g., **Kali Linux**)
* At least **2 GB RAM** and **10 GB free disk space**

### Deployment Steps
1. **Download** `cybertron.ova` from the Google Drive link above.
2. Open **Oracle VirtualBox** and select **File → Import Appliance** (`Ctrl + I`).
3. Browse to `cybertron.ova` and click **Next → Finish** to import the VM.
4. Open **Settings → Network** for the imported **Cybertron** VM:
   * Set **Attached to** to **Host-Only Adapter** or **NAT Network** (matching your Kali Linux attacking host).
5. **Start** the Cybertron VM (no login is required on the VM console—let it boot to the login prompt).
6. From your attacking host, discover the VM's IP address on your lab subnet:
   ```bash
   sudo nmap -sn <your-lab-subnet>/24
   ```
7. Begin full enumeration against the discovered target IP.

---

## 🧩 Attack Surface Overview

Without spoiling the solution, players will interact with the following exposed services:

| Service | Protocol | Notes |
| :--- | :--- | :--- |
| **FTP** | TCP | Check for unauthenticated file exposure |
| **SMB** | TCP | Enumerate shares and anonymous/null-session permissions |
| **HTTP** | TCP (Alt Port) | Web application with hidden authentication endpoints |
| **SSH** | TCP (Non-Standard Port) | Requires full port scanning to discover |

---

## 💡 Progressive Hints (Spoiler-Protected)

Stuck on a stage? Expand one hint at a time:

<details>
<summary><b>Hint 1 — Initial Enumeration</b></summary>

Don't stop at the top 1,000 ports. Run a full TCP port scan (`-p-`) to uncover a non-standard SSH port and an alternate HTTP port, and inspect anonymous FTP right away.

</details>

<details>
<summary><b>Hint 2 — Web Portal Access</b></summary>

Enumerate directories on port `8080` to find a hidden portal. Notice how the login endpoint accepts JSON via `POST`—and pair it with the wordlists discovered earlier.

</details>

<details>
<summary><b>Hint 3 — Finding the SSH Credentials</b></summary>

Two separate clues give you the username and password: inspect the metadata of the image unlocked on the web portal, and check the readable SMB share for a file hiding a steganographic clue.

</details>

<details>
<summary><b>Hint 4 — Privilege Escalation to Root</b></summary>

Once logged in as the low-privileged user, check what commands you can execute with `sudo -l` and inspect hidden files in the home directory. Think GTFOBins + NSE.

</details>

---

## 📄 Official Walkthrough & Penetration Test Report

A complete, engagement-style penetration testing report—covering scope, terminal outputs, screenshots, flag verification, and an executive remediation table—is available here:

👉 **[Read the Full Cybertron Boot2Root Penetration Test Report (PDF)](./walkthrough/Cybertron_Boot2Root_CTF_Writeup.pdf)**

### Defensive Remediation Highlights
For blue-team reviewers and hiring managers, the accompanying report maps every attack step to concrete security controls:
1. **Disable Anonymous FTP** and remove credential artifacts from shared storage.
2. **Enforce Rate Limiting & Account Lockout** (WAF / `fail2ban`) on authentication APIs.
3. **Strip EXIF Metadata** automatically before serving user-facing media assets.
4. **Disable SMB Null/Guest Sessions** and apply least-privilege share ACLs.
5. **Eliminate GTFOBins from `NOPASSWD` Sudoers Rules** (specifically restricting `/usr/bin/nmap` scripting access).

---

## 👨‍💻 Author & Contact

**Dinesh Jillala** — *Cybersecurity & VAPT Enthusiast*

[![Portfolio](https://img.shields.io/badge/Portfolio-dineshjillala.com-0A66C2?style=flat-square&logo=google-chrome&logoColor=white)](https://dineshjillala.com)
[![GitHub](https://img.shields.io/badge/GitHub-Dinesh12966-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Dinesh12966)
[![TryHackMe](https://img.shields.io/badge/TryHackMe-dineshjillala-212C42?style=flat-square&logo=tryhackme&logoColor=white)](https://tryhackme.com/p/dineshjillala)
[![Email](https://img.shields.io/badge/Email-dineshjillala%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:dineshjillala@gmail.com)

---

*Built for educational and authorized local lab practice only.*

Cybertron_CTF/
├── README.md                              # Executive overview, download, setup, & skills matrix
├── LICENSE                                # MIT License
├── .gitignore                             # Ignore local VM files (*.ova, *.vmdk) & OS artifacts
├── docs/
│   ├── HINTS.md                           # Progressive, spoiler-free hints (<details> blocks)
│   └── ARCHITECTURE.md                    # Optional: lab network diagram & vulnerability design notes
├── writeup/
│   ├── Cybertron_Boot2Root_Writeup.md     # Full Markdown walkthrough (GitHub-native rendering)
│   ├── Cybertron_Boot2Root_CTF.pdf        # Your polished PDF report for downloadable viewing
│   └── screenshots/                       # Exported PNG screenshots referenced by the Markdown write-up
│       ├── 01_host_discovery.png
│       ├── 02_nmap_full_scan.png
│       ├── 03_ftp_anonymous.png
│       ├── 04_dirb_scan.png
│       ├── 05_burp_intruder.png
│       ├── 06_portal_access_granted.png
│       ├── 07_exiftool_prime.png
│       ├── 08_smb_enumeration.png
│       ├── 09_steghide_extract.png
│       ├── 10_ssh_initial_access.png
│       ├── 11_sudo_l_userflag.png
│       ├── 12_nmap_nse_exploit.png
│       └── 13_root_shell_flag.png
└── remediation/
    └── SECURITY_ADVISORY.md               # VAPT findings, CWE/MITRE mapping, & hardening guide

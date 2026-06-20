# Recon Toolkit

**Author:** Galvin
**Date:** June 20, 2026
**Version:** 1.0
**Language:** Python 3

---

# Overview

Recon Toolkit is a Python-based reconnaissance utility that combines multiple information-gathering techniques into a single interactive menu-driven application.

The toolkit currently supports:

* Subdomain Enumeration
* Directory Enumeration
* TCP Port Scanning

The goal of this project is to automate common reconnaissance tasks used during authorized security assessments and penetration testing engagements.

---

# Features

### Subdomain Enumeration

* Enumerates potential subdomains from a supplied wordlist
* Sends HTTP requests to verify existence
* Displays discovered subdomains

### Directory Enumeration

* Tests common files and directories
* Supports custom file extensions
* Identifies accessible paths using HTTP response codes

### Port Scanning

* Resolves hostnames automatically
* Scans TCP ports
* Identifies common services running on discovered ports
* Supports configurable port ranges

### Interactive Menu

* User-friendly menu system
* Centralized toolkit interface
* Easy navigation between modules

---

# Requirements

## Python Version

* Python 3.x

## Required Libraries

Install dependencies:

```bash
pip install requests
```

The following modules are included in Python by default:

```text
socket
sys
```

---

# Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/recon-toolkit.git
cd recon-toolkit
```

Install required packages:

```bash
pip install -r requirements.txt
```

or

```bash
pip install requests
```

---

# Usage

Run the toolkit:

```bash
python3 recon_toolkit.py
```

---

# Main Menu

```text
========================================
   Python Pentester Toolkit
========================================
  1. Subdomain Enumeration
  2. Directory Enumeration
  3. Port Scan
  4. Exit
========================================
```

---

# Module 1: Subdomain Enumeration

### Description

Tests potential subdomains against a target domain using a wordlist.

### Example

```text
Target Domain:
example.com

Wordlist:
subdomains.txt
```

### Sample Output

```text
[*] Loaded 500 entries from subdomains.txt

[+] Found: http://www.example.com
[+] Found: http://mail.example.com
[+] Found: http://dev.example.com
```

---

# Module 2: Directory Enumeration

### Description

Tests common files and directories against a target web application.

### Example

```text
Target URL:
http://10.10.10.5

Wordlist:
directories.txt

Extension:
.html
```

### Sample Output

```text
[+] 200 - http://10.10.10.5/admin.html
[+] 403 - http://10.10.10.5/private.html
[+] 301 - http://10.10.10.5/uploads.html
```

---

# Module 3: Port Scanner

### Description

Performs TCP connect scans against a target host.

### Example

```text
Target:
10.10.10.5

Maximum Port:
1024
```

### Sample Output

```text
[*] Scanning 10.10.10.5 (ports 1-1024)

[+] Port 22 is open
[+] Port 80 is open
[+] Port 443 is open

Port      Likely Service
------------------------------
22        SSH
80        HTTP
443       HTTPS
```

---

# Project Structure

```text
recon-toolkit/
│
├── recon_toolkit.py
├── README.md
├── requirements.txt
│
├── wordlists/
│   ├── subdomains.txt
│   └── directories.txt
```

---

# Supported Services

The port scanner identifies common services:

| Port | Service    |
| ---- | ---------- |
| 21   | FTP        |
| 22   | SSH        |
| 23   | Telnet     |
| 25   | SMTP       |
| 53   | DNS        |
| 80   | HTTP       |
| 443  | HTTPS      |
| 445  | SMB        |
| 3306 | MySQL      |
| 3389 | RDP        |
| 8080 | HTTP Proxy |

---

# Learning Objectives

This project demonstrates:

* Python networking fundamentals
* HTTP requests using Requests
* Socket programming
* DNS resolution
* File handling
* Menu-driven applications
* Modular programming
* Reconnaissance automation

---

# Future Improvements

Planned enhancements:

* Multithreaded port scanning
* HTTPS support for subdomain enumeration
* Recursive directory discovery
* Banner grabbing
* Service fingerprinting
* DNS record enumeration
* WHOIS lookups
* Export results to CSV/JSON
* Colored terminal output
* Logging support

---

# Security Notes

* Use only on systems you own or have explicit authorization to assess.
* Unauthorized scanning may violate laws, regulations, or organizational policies.
* Always obtain written permission before performing reconnaissance activities.

---

# Disclaimer

This toolkit is intended for educational purposes, cybersecurity research, lab environments, and authorized penetration testing engagements only.

The author assumes no responsibility for misuse of this software or any damages resulting from its use.

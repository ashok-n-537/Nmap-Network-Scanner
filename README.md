# Basic Network Scanning with Nmap

## Project Overview

This project demonstrates basic network scanning using Nmap (Network Mapper) to identify open ports, running services, service versions and operating system information on a locally owned or authorised virtual machine.

## Objective

- Identify open ports on a target machine.
- Detect running network services.
- Identify service versions.
- Perform operating system detection.
- Analyse potential security risks.
- Understand the importance of network security.

## Tools and Technologies

- Nmap – Network scanning tool.
- Kali Linux / Ubuntu – Operating system.
- Linux Terminal – Command execution.
- VirtualBox – Virtual machine environment.

## Installation

Update the package repository:

```bash
sudo apt update
```

Install Nmap:

```bash
sudo apt install nmap -y
```

Verify installation:

```bash
nmap --version
```

## Scanning Commands

### 1. Basic Network Scan

```bash
nmap TARGET_IP
```

Identifies open ports and their associated services.

### 2. Service Version Detection

```bash
sudo nmap -sV TARGET_IP
```

Identifies running services and attempts to determine their versions.

### 3. Operating System Detection

```bash
sudo nmap -O TARGET_IP
```

Attempts to identify the operating system of the target machine.

## Results

The scan results are documented in:

`nmap_scan_results.txt`

Individual scan outputs:

- basic_scan.txt
- service_scan.txt
- os_scan.txt

## Security Analysis

Open ports can expose network services to potential attacks.

Some common security concerns include:

- SSH: Weak passwords and outdated software.
- FTP: Unencrypted communication.
- HTTP: Unencrypted data transmission.
- MySQL: Unauthorised database access.
- SMB: Vulnerable file-sharing services.

An open port does not necessarily indicate a vulnerability. Proper configuration, authentication and regular updates are important.

## Why Network Scanning Matters

Network scanning helps security professionals:

1. Discover active network services.
2. Identify unnecessary open ports.
3. Detect outdated software.
4. Understand network exposure.
5. Improve overall system security.

## Ethical Guidelines

- Scan only systems you own or have explicit permission to test.
- Use a local virtual machine for practical exercises.
- Never scan external or production systems without authorisation.
- Do not attempt unauthorised access.
- Use scanning tools responsibly.

## Project Structure

```text
Nmap-Network-Scanner/
│
├── README.md
├── nmap_scan_results.txt
├── basic_scan.txt
├── service_scan.txt
├── os_scan.txt
│
└── screenshots/
    ├── 01_nmap_installation.png
    ├── 02_basic_scan.png
    ├── 03_service_detection.png
    ├── 04_os_detection.png
    └── 05_port_analysis.png
```

## Conclusion

This project provided practical experience with Nmap and basic network reconnaissance. It demonstrated how to identify open ports, detect services, determine service versions and attempt operating system detection.

Network scanning is an important first step in understanding and improving network security.

## References

- Official Nmap Documentation: https://nmap.org/docs.html
- Kali Linux Downloads: https://www.kali.org/get-kali/

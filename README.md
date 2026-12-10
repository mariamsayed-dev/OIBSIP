# Basic Network Scanning with Nmap

## Project Overview
This project demonstrates how to use **Nmap** to perform a basic network scan on a local virtual machine. The objective is to identify active hosts, discover open ports, detect running services, and identify the operating system.

## Objective
- Perform a basic network scan.
- Identify open TCP ports.
- Detect service versions.
- Perform operating system detection.
- Analyze the scan results and provide security recommendations.

## Environment
- Operating System: Kali Linux
- Virtual Machine: VirtualBox
- Tool: Nmap 7.95
- Target IP Address: 10.0.2.15

## Commands Used

### 1. Basic Scan
```bash
nmap 10.0.2.15
```

### 2. Service Version Detection
```bash
nmap -sV 10.0.2.15
```

### 3. Operating System Detection
```bash
sudo nmap -O 10.0.2.15
```

## Scan Results

### Basic Scan
- Host Status: Up
- Open Port: 22/TCP
- Service: SSH

### Service Version Detection
- Service: OpenSSH
- Version: OpenSSH 10.0p2 Debian 5
- Protocol: SSH Protocol 2.0

### Operating System Detection
- Operating System: Linux
- Network Distance: 0 hops

## Security Analysis

### Open Port 22 (SSH)

SSH (Secure Shell) is a secure network protocol used for remote administration and encrypted communication between systems.

### Potential Risks
- Brute-force login attacks.
- Weak passwords.
- Outdated SSH versions may contain security vulnerabilities.

### Security Recommendations
- Use strong passwords or SSH key authentication.
- Disable root login if not required.
- Keep OpenSSH updated.
- Restrict SSH access using firewall rules.
- Monitor SSH login attempts regularly.

## Conclusion

The network scan successfully identified an active Linux host with SSH running on TCP port 22. No additional open ports were detected, indicating a minimal attack surface. Following security best practices can further improve the system's security.

## Tools Used
- Nmap
- Kali Linux
- VirtualBox

## Author

**Mariam Sayed Ewis**

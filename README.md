# 🔐 VAPT Project – Metasploitable2 & DVWA

![Kali Linux](https://img.shields.io/badge/Kali-Linux-blue?logo=linux)
![Nmap](https://img.shields.io/badge/Tool-Nmap-red)
![Status](https://img.shields.io/badge/Project-Completed-brightgreen)
![Security](https://img.shields.io/badge/Domain-Cybersecurity-black)# 🔐 VAPT Project - Metasploitable 2

## 📌 Overview
This project demonstrates a complete Vulnerability Assessment and Penetration Testing (VAPT) process performed on the Metasploitable 2 virtual machine.

## 🎯 Objectives
- Identify open ports and services
- Detect vulnerabilities
- Exploit critical vulnerabilities
- Document findings

## 🛠 Tools Used
- Nmap
- Kali Linux
- DVWA
- VirtualBox

## 🔍 Methodology
1. Reconnaissance (Nmap Scan)
2. Vulnerability Analysis
3. Exploitation

## 🚨 Vulnerabilities Exploited

### 1. SQL Injection (Critical)
Payload:
```
1' OR '1'='1
```

### 2. Command Injection (Critical)
Payload:
```
127.0.0.1; ls
```

### 3. Cross-Site Scripting (XSS)
Payload:
```
<script>alert('XSS')</script>
```

## 📂 Project Structure
- report → Final VAPT report
- scans → Nmap output
- screenshots → Proof images
- notes → Commands used


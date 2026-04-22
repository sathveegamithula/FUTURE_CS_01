# FUTURE_CS_01
# 🔐 Vulnerability Assessment Report

## 📌 Project Overview

This project presents a **security vulnerability assessment** conducted on a public web application:
👉 `zero.webappsecurity.com`

The assessment was performed using **Nmap** and **NSE vulnerability scripts** in a **Kali Linux 2026.1** environment.
This was a **passive, read-only security audit**, ensuring no harm or exploitation to the target system.

---

## 🎯 Objectives

* Identify open ports and running services
* Detect security vulnerabilities
* Analyze risks in web applications
* Provide remediation strategies

---

## 🛠️ Tools & Technologies

* Kali Linux 2026.1
* Nmap (Network Scanner)
* NSE (Nmap Scripting Engine)
* AWS EC2 (Target Hosting)

---

## 🔍 Methodology

### Phase 1: Port & Service Discovery

```bash
nmap zero.webappsecurity.com
```

### Phase 2: Vulnerability Scanning

```bash
nmap -sV --script vuln -p [ports] zero.webappsecurity.com
```

---

## 🌐 Open Ports & Services Identified

* FTP (21)
* SMTP (25)
* HTTP (80)
* HTTPS (443)
* POP3 (110)
* IMAP (143)
* SMB (445)
* HTTP Proxy (8080)

---

## ⚠️ Key Vulnerabilities

### 🔴 High Risk

* **Logjam Attack (CVE-2015-4000)**
  Weak TLS encryption allowing downgrade attacks

* **POODLE Attack (CVE-2014-3566)**
  SSL 3.0 vulnerability exposing encrypted data

---

### 🟠 Medium Risk

* **CSRF (Cross-Site Request Forgery)**
  Missing security tokens in web forms

* **Weak Diffie-Hellman Key Exchange**
  1024-bit encryption (insufficient security)

---

### 🟡 Low Risk

* Multiple unnecessary exposed services
* Use of outdated protocols (FTP, POP3, etc.)

---

## 📊 Risk Summary

| Risk Level | Count |
| ---------- | ----- |
| High       | 2     |
| Medium     | 3     |
| Low        | 4     |

---

## 🛡️ Remediation Recommendations

### Immediate Actions

* Disable SSL 3.0 and TLS 1.0
* Upgrade OpenSSL to latest version
* Remove weak cipher suites

### Short-Term Actions

* Implement CSRF protection
* Use 2048-bit+ encryption keys
* Enable HTTPS security headers (HSTS)

### Long-Term Actions

* Close unnecessary ports
* Replace legacy protocols (FTP → SFTP)
* Implement firewall & WAF

---

## 📈 Conclusion

The system is currently at **HIGH RISK** due to outdated software and insecure encryption protocols.
Immediate upgrades and security configurations are required to prevent potential attacks.

---

## ⚖️ Disclaimer

This project was conducted strictly for **educational and ethical purposes**.
No exploitation, brute-force, or harmful activities were performed.

---

## 👨‍💻 Author

**Sathveega mithula**
Cybersecurity Enthusiast 🚀

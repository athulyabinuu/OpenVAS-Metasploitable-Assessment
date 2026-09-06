# OpenVAS Metasploitable Vulnerability Assessment

![Security Assessment](https://img.shields.io/badge/Security-Vulnerability%20Assessment-red)
![Tool](https://img.shields.io/badge/Tool-OpenVAS%20%7C%20Greenbone-blue)
![Platform](https://img.shields.io/badge/Platform-Kali%20Linux-purple)

---

# Project Overview

This project demonstrates a complete vulnerability assessment performed on a deliberately vulnerable **Metasploitable virtual machine** using **OpenVAS (Greenbone Vulnerability Management)**.

The objective of this assessment was to identify security weaknesses, analyze vulnerability severity, evaluate risks, and provide recommendations to improve the security posture of the system.

---

# Lab Architecture

```
                +----------------+
                |   Kali Linux   |
                |  OpenVAS/Nmap  |
                +--------+-------+
                         |
                         |
                  Virtual Network
                         |
                         |
                +--------+-------+
                | Metasploitable |
                |      VM        |
                | Vulnerable Host|
                +----------------+
```

---

# Tools Used

| Tool | Purpose |
|------|---------|
| Kali Linux | Security testing platform |
| Metasploitable | Vulnerable target machine |
| OpenVAS / Greenbone | Vulnerability scanning and reporting |
| Nmap | Network reconnaissance and service discovery |
| VirtualBox | Virtual lab environment |

---

# Methodology

## 1. Lab Environment Setup

- Installed Kali Linux and Metasploitable virtual machines in VirtualBox.
- Configured both systems on the same virtual network.
- Verified communication between attacker and target systems.

---

## 2. Network Reconnaissance

Nmap was used to perform network reconnaissance and identify:

- Open ports
- Running services
- Service versions
- Potential attack surfaces

Example:

```bash
nmap -Pn -sV <target-ip>
```

Identified services included:

- FTP
- SSH
- Telnet
- HTTP
- Database services

---

## 3. OpenVAS Configuration

OpenVAS (Greenbone) was configured for vulnerability scanning.

Steps performed:

- Created a scan target
- Added the Metasploitable IP address
- Configured scan settings
- Created a vulnerability scan task
- Started the assessment

---

## 4. Vulnerability Assessment

OpenVAS performed automated security checks against the Metasploitable machine.

The scan analyzed:

- Known CVE vulnerabilities
- Weak authentication settings
- Outdated software
- Insecure services
- System misconfigurations

---

# Vulnerability Findings

## Remote Code Execution Vulnerabilities

**Severity: Critical**

Vulnerable services may allow attackers to execute unauthorized commands remotely.

### Impact:

- Complete system compromise
- Unauthorized access
- Data exposure

---

## Default and Weak Credentials

**Severity: High**

Weak authentication configurations were identified.

### Impact:

- Unauthorized account access
- Credential compromise
- Possible privilege escalation

---

## Insecure Services

**Severity: High**

Legacy services increased the attack surface.

Examples:

- Telnet
- Vulnerable FTP services
- Outdated network services

### Impact:

- Credential interception
- Unauthorized remote access

---

## Outdated Software

**Severity: High**

The target system contained outdated software components with known vulnerabilities.

### Impact:

- Exploitation using known vulnerabilities
- Increased security risk

---

# Risk Assessment

| Vulnerability | Severity | Impact |
|---|---|---|
| Remote Code Execution | Critical | Full system compromise |
| Weak Credentials | High | Unauthorized access |
| Insecure Services | High | Credential exposure |
| Outdated Software | High | Exploitation risk |

---

# Recommendations

## Software Updates

- Apply security patches regularly.
- Replace outdated software.
- Remove unsupported services.

## Service Hardening

- Disable unnecessary services.
- Use secure alternatives.

Examples:

```
Telnet → SSH
FTP → SFTP
```

## Authentication Improvements

- Remove default credentials.
- Implement strong password policies.
- Enable multi-factor authentication where applicable.

## Continuous Monitoring

- Perform regular vulnerability assessments.
- Monitor system changes.
- Maintain secure configurations.

---

# Assessment Screenshots

The following screenshots document the complete vulnerability assessment workflow.

## VirtualBox Setup

![VirtualBox Setup](Screenshots/01_VirtualBox_Setup.png)

## Kali Linux Environment

![Kali Linux](Screenshots/02_Kali_Linux_Home.png)

## Metasploitable Virtual Machine

![Metasploitable](Screenshots/03_Metasploitable_VM.png)

## Ping Connectivity Test

![Ping Test](Screenshots/04_Ping_Test.png)

## Nmap Service Scan

![Nmap Scan](Screenshots/05_Nmap_Service_Scan.png)

## OpenVAS Dashboard

![OpenVAS Dashboard](Screenshots/06_OpenVAS_Dashboard.png)

## Target Configuration

![Target Configuration](Screenshots/07_Target_Configuration.png)

## Scan Task Creation

![Task Creation](Screenshots/08_Scan_Task_Creation.png)

## OpenVAS Scan Progress

![Scan Progress](Screenshots/09_OpenVAS_Scan_In_Progress.png)

## Scan Completed

![Scan Completed](Screenshots/10_Scan_Completed.png)

## Vulnerability Summary

![Vulnerability Summary](Screenshots/11_Vulnerability_Summary.png)

## Severity Chart

![Severity Chart](Screenshots/12_Severity_Chart.png)

## Top Vulnerabilities

![Top Vulnerabilities](Screenshots/13_Top_Vulnerabilities.png)

---

# Project Report

The exported OpenVAS vulnerability assessment report is included in the project repository.

```
Report/
└── OpenVAS_Vulnerability_Assessment_Report.pdf
```

---

# Skills Demonstrated

- Vulnerability Assessment
- Network Reconnaissance
- Nmap Service Enumeration
- OpenVAS Configuration
- Vulnerability Analysis
- CVE Identification
- Risk Assessment
- Security Reporting
- Technical Documentation

---

# Conclusion

This project provided hands-on experience in performing vulnerability assessment within a controlled security laboratory environment.

The assessment demonstrated how tools such as **Nmap** and **OpenVAS** can identify security weaknesses, analyze risks, and support security professionals in recommending effective remediation strategies.

---

# Author

**Athulya Binu**

Cybersecurity Analyst Student  
ICT Academy of Kerala, Thiruvananthapuram

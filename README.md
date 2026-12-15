# 🖥️ Hack The Box - Security Research & Writeups

---

## 📌 Overview

This repository serves as a **professional portfolio** demonstrating my penetration testing and security research capabilities through detailed writeups of retired Hack The Box machines.

Each document showcases:
- **Methodical approach** to security assessments
- **Technical proficiency** across multiple domains (Web, Network, etc.)

---

## 🎯 Key Competencies Demonstrated

| Domain | Skills |
|:-------|:-------|
| **Network Security** | Port scanning, service enumeration, protocol analysis, firewall evasion |
| **Web Application Security** | OWASP Top 10, SQL injection, XSS, SSRF, IDOR, file inclusion |
| **Privilege Escalation** | Linux/Windows privilege escalation techniques, kernel exploits |
| **Exploitation** | Custom exploit development, Metasploit framework |
| **Scripting & Automation** | Python, Bash, PHP |

---

## 📊 Machine Portfolio

| Machine | OS | Difficulty | Key Techniques | Date Completed | Writeup |
|:--------|:--:|:----------:|:---------------|:--------------:|:--------|
| Alert | Linux | Easy | `XSS - Injection Via Markdown`, `Discovering LFI accessible from XSS`, `Cracking Hashes`, `Exploiting Web Service Executed by Root`, `Creating a Malicious php File in Writable Path [Privilege Escalation]` | 2026-08-28 | [View →](./machines/easy/alert.md/) |
| Antique | Linux | Easy | `SNMP Enumeration`, `Network Printer Abuse`, `CUPS Administration Exploitation (ErrorLog)`, `EXTRA -> (DirtyPipe) [CVE-2022-0847]` | 2026-08-29 | [View →](./machines/easy/antique.md/) |
| Bashed | Linux | Easy | `Web Enumeration`, `Abusing WebShell Utility (RCE)`, `Abusing Sudoers Privilege (User Pivoting)`, `Detecting Cron Jobs Running on the System`, `Exploiting Cron Job Through File Manipulation in Python Executed by Root [Privilege Escalation]` | 2026-08-31 | [View →](./machines/easy/bashed.md) |
| Blocky | Linux | Easy | `WordPress Enumeration`, `Information Leakage`, `Analyzing a jar file - JD-Gui + SSH Access`, `Abusing Sudoers Privilege [Privilege Escalation]` | 2026-08-31 | [View →](./machines/easy/blocky.md/) |
| BoardLight | Linux | Easy | `Subdomain Enumeration`, `Dolibarr 17.0.0 Exploitation - CVE-2023-30253`, `Information Leakage (User Pivoting)`, `Enlightenment SUID Binary Exploitation [Privilege Escalation]` | 2026-09-01 | [View →](./machines/easy/boardlight.md/) |
| Cap | Linux | Easy | `Insecure Directory Object Reference (IDOR)`, `Information Leakage`, `Abusing Capabilities (Python3.8) [Privilege Escalation]` | 2026-09-02 | [View →](./machines/easy/cap.md/) |
| Chemistry | Linux | Easy | `Malicious CIF File (RCE)`, `SQLite Database File Enumeration`, `Cracking Hashes`, `aiohttp/3.9.1 Exploitation (CVE-2024-23334) [Privilege Escalation]` | 2026-09-03 | [View →](./machines/easy/chemistry.md/) |
| Code | Linux | Easy | `Web Enumeration`, `Python Reverse Shell Restriction Bypass`, `Database SQLite File Enumeration`, `Cracking Hashes`, `Directory Path Traversal Restriction Bypass + Abusing Sudoers Privilege [Privilege Escalation]` | 2026-09-04 | [View →](./machines/easy/code.md/) |
| CozyHosting | Linux | Easy | `Spring Boote Web Page Enumeration`, `Information Leakage`, `Cookie Hijacking`, `Command Injection + Filter Bypass`, `JAR archive inspection with JD-GUI + Information Leakage`, `PostgreSQL Database Enumeration`, `Cracking Hashes`, `Abusing Sudoers Privilege (ssh) [Privilege Escalation]` | 2026-09-05 | [View →](./machines/easy/cozyhosting.md/) |
| Delivery | Linux | Easy | `Virtual Hosting Enumeration`, `Abusing Support Ticket System`, `Access to MatterMost`, `Information Leakage`, `Database Enumeration - MYSQL`, `Cracking Hashes`, `Playing with hashcat rules in order to create passwords`, `Playing with sucrack to find out a user's password` | 2026-09-09 | [View →](./machines/easy/delivery.md/) |
| Devel | Windows | Easy | `Abusing FTP + IIS Services`, `Microsoft Windows (x86) – ‘afd.sys’ (MS11-046) [Privilege Escalation]` | 2026-09-10 | [View →](./machines/easy/devel.md/) |
| Driver | Windows | Easy | `Password Guessing`, `SCF Malicious File`, `Print Spooler Local Privilege Escalation (PrintNightmare) [CVE-2021-1675]` | 2026-09-11 | [View →](./machines/easy/driver.md/) |
| Editorial | Linux | Easy | `Virtual Hosting`, `Abusing File Upload`, `Server Side Request Forgery (SSRF) Exploitation + Internal Port Discovery`, `API enumeration through SSRF`, `Private Github Project Enumeration + Information Leakage`, `Abusing sudoers [Privilege Escalation] - GitPython Exploitation (CVE-2022-24439)` | 2026-09-14 | [View →](./machines/easy/editorial.md/) |
| GoodGames | Linux | Easy | `SQLI (Error Based)`, `Hash Cracking Weak Algorithms`, `Password Reuse`, `Server Side Template Injection (SSTI)`, `Docker Breakout (Privilege Escalation) [PIVOTING]` | 2026-09-15 | [View →](./machines/easy/goodgames.md/) |
| Grandpa | Windows | Easy | `Microsoft IIS 6.0 - WebDAV 'ScStoragePathFromUrl' Remote Buffer Overflow [RCE]`, `Token Kidnapping - Churrasco [Privilege Escalation]` | 2026-09-17 | [View →](./machines/easy/grandpa.md/) |
| Granny | Windows | Easy | `Microsoft IIS 6.0 - WebDAV 'ScStoragePathFromUrl' Remote Buffer Overflow [RCE]`, `Token Kidnapping - Churrasco [Privilege Escalation]` | 2026-09-18 | [View →](./machines/easy/granny.md/) |
| Horizontall | Linux | Easy | `Information Leakage`, `Port Forwarding`, `Strapi CMS Exploitation`, `Laravel Exploitation` | 2026-09-23 | [View →](./machines/easy/horizontall.md/) |
| Irked | Linux | Easy | `UnrealIRCd 3.2.8.1 Exploitation (RCE)`, `Steganography Challenge`, `Abusing SUID Binary`, `SUID Binary Exploitation [Privilege Escalation]` | 2026-09-24 | [View →](./machines/easy/irked.md/) |
| Jerry | Windows | Easy | `Information Leakage`, `Abusing Tomcat [Intrusion & Privilege Escalation]` | 2026-09-25 | [View →](./machines/easy/jerry.md/) 
| Keeper | Linux | Easy | `Abusing Request Tracker`, `Information Leakage`, `Obtaining KeePass password through memory dump [Privilege Escalation]` | 2026-09-28 | [View →](./machines/easy/keeper.md/) 
| Knife | Linux | Easy | `PHP 8.1.0-dev - 'User-Agent' Remote Code Execution [RCE]`, `Abusing Sudoers Privilege (Knife Binary) [Privilege Escalation]` | 2026-09-29 | [View →](./machines/easy/knife.md/) 
| Lame | Linux | Easy | `Samba 3.0.20 < 3.0.25rc3 - Username Map Script [Command Execution]` | 2026-09-30 | [View →](./machines/easy/lame.md/)
| Legacy | Windows | Easy | `SMB Enumeration`, `Eternalblue Exploitation (MS17-010) [Triple Z Exploit]` | 2026-10-01 | [View →](./machines/easy/legacy.md/)
| Love | Windows | Easy | `Server Side Request Forgery (SSRF)`, `Exploiting Voting System`, `Abusing AlwaysInstallElevated (msiexec/msi file)` | 2026-10-02 | [View →](./machines/easy/love.md/)
| Mirai | Linux | Easy | `Gaining SSH Access Using Default Raspberry Credentials`, `Abusing Sudo Group [Privilege Escalation]`, `Recovering Deleted root.txt File through a Connected External Device` | 2026-10-12 | [View →](./machines/easy/mirai.md/)
| Netmon | Windows | Easy | `FTP Enumeration`, `Information Leakage`, `Abusing PRTG Network Monitor - Command Injection [RCE]` | 2026-10-15 | [View →](./machines/easy/netmon.md/)
| Networked | Linux | Medium | `Information Leakage`, `PHP Source Code Analysis`, `Abusing File Upload (AddHandler Exploitation) [RCE]`, `Abusing Cron Job [Command Injection] (User Pivoting)`, `Bash Source Code Analysis`, `Abusing Sudoers Privilege (Custom Script Exploitation) [Privilege Escalation]` | 2026-10-16 | [View →](./machines/medium/networked.md/)
| Nibbles | Linux | Easy | `Abusing Nibbleblog - Remote Code Execution via File Upload`, `Abusing Sudoers Privilege [Privilege Escalation]` | 2026-10-20 | [View →](./machines/easy/nibbles.md/)
| NodeBlog | Linux | Medium | `NoSQL Injection (Authentication Bypass)`, `XXE File Read`, `NodeJS Deserialization Attack (IIFE Abusing)`, `Mongo Database Enumeration` | 2026-10-21 | [View →](./machines/medium/nodeblog.md/)
| Nunchucks | Linux | Easy | `NodeJS SSTI (Server Side Template Injection)`, `AppArmor Profile Bypass (Privilege Escalation)` | 2026-10-23 | [View →](./machines/easy/nunchucks.md/)
| PermX | Linux | Easy | `Subdomain Enumeration`, `Chamilo LMS Exploitation - Unauthenticated Command Injection [CVE-2023-31803] (RCE)`, `Information Leakage`, `Abusing Sudoers - Custom Bash Script (playing with setfacl) [Privilege Escalation]` | 2026-10-27 | [View →](./machines/easy/permx.md/)
| Pilgrimage | Linux | Easy | `Web Enumeration`, `File Upload Enumeration`, `Abusing .git - Git-Dumper (Information Leakage)`, `ImageMagick 7.1.0-40 beta Exploitation (Arbitrary File Read) [CVE-2022-44268]`, `SQLite Database File Enumeration via CVE-2022-44268`, `Abusing an Active Service through a Script that is Run by Root`, `Binwalk 2.3.2 Exploitation - CVE-2022-4510 (RCE) [Privilege Escalation]` | 2026-11-2 | [View →](./machines/easy/pilgrimage.md/)
| Previse | Linux | Easy | `Web Enumeration`, `Execution After Redirect (EAR) Vulnerability - Skipping Redirects`, `PHP Source Code Analysis`, `Command Injection (RCE)`, `Information Leakage`, `Database Enumeration`, `Cracking Hashes`, `Abusing Sudoers Privilege + PATH Hijacking [Privilege Escalation]` | 2026-11-4 | [View →](./machines/easy/previse.md/)
| Return | Windows | Easy | `Abusing Printer`, `Abusing Server Operators Group`, `Service Configuration Manipulation` | 2026-11-10 | [View →](./machines/easy/return.md/)
| ScriptKiddie | Linux | Medium | `Msfvenom Exploitation [CVE-2020-7384] [RCE]`, `Abusing Logs + Cron Job [Command Injection / User Pivoting]`, `Abusing Sudoers Privilege [Msfconsole Privilege Escalation]` | 2026-11-12 | [View →](./machines/medium/scriptkiddie.md/)
| Shocker | Linux | Easy | `ShellShock Attack (User-Agent)`, `Abusing Sudoers Privilege (Perl)` | 2026-11-17 | [View →](./machines/easy/shocker.md/)
| Spectra | Linux | Easy | `Web Enumeration`, `Virtual Hosting`, `Information Leakage (wp-config.php.save)`, `Gaining Administrator Access to the WordPress Dashboard`, `Modifying an Existing Akismet Plugin to Obtain RCE`, `Python Reverse Shell`, `Information Leakage (passwd file)`, `Abusing Sudoers Privilege (/sbin/initctl) [Privilege Escalation]` | 2026-11-24 | [View →](./machines/easy/spectra.md/)
| Apocalyst | Linux | Medium | `Wordpress Enumeration`, `Image Stego Challenge - Steghide`, `Information Leakage - User Enumeration`, `WordPress Exploitation - Theme Editor [RCE]`, `Abusing misconfigured permissions [Privilege Escalation]` | 2026-12-9 | [View →](./machines/medium/apocalyst.md/)
| Bolt | Linux | Medium | `Information Leakage`, `Subdomain Enumeration`, `SSTI (Server Side Template Injection)`, `Abusing PassBolt`, `Abusing GPG` | 2026-12-9 | [View →](./machines/medium/bolt.md/)
| Chaos | Linux | Medium | `Password Guessing`, `Abusing e-mail service (claws-mail)`, `Crypto Challenge (Decrypt Secret Message - AES Encrypted)`, `LaTeX Injection (RCE)`, `Bypassing rbash (Restricted Bash)`, `Extracting Credentials from Firefox Profile` | 2026-12-10 | [View →](./machines/medium/chaos.md/)
| Devzat | Linux | Medium | `Fuzzing Directory .git (GIT Project Recomposition)`, `Web Injection (RCE)`, `Abusing InfluxDB (CVE-2019-20933)`, `Abusing Devzat Chat /file command (Privilege Escalation)` | 2026-12-11 | [View →](./machines/medium/devzat.md/)
| Flustered | Linux | Medium | `Abusing Squid Proxy`, `Abusing GlusterFS`, `Information Leakage`, `Server Side Template Injection (SSTI)[RCE]`, `Abusing Azure Storage` | 2026-12-11 | [View →](./machines/medium/flustered.md/)
| Hawk | Linux | Medium | `OpenSSL Cipher Brute Force and Decryption`, `Drupal Enumeration/Exploitation`, `H2 Database Exploitation` | 2026-12-14 | [View →](./machines/medium/hawk.md/)
| Instant | Linux | Medium | `APK Analysis (apktool)`, `Information Leakage`, `API Enumeration (Swagger)`, `Directory Traversal + File Read (id_rsa)`, `Abusing SolarPutty Session Backup File (Brute Force) [Privilege Escalation]` | 2026-12-15 | [View →](./machines/medium/instant.md/)

> *All machines are retired from Hack The Box and are used for educational and portfolio purposes only.*

---

## 🏆 Certifications & Training

| **Certifications:** | **Academy** | **Status** |
|:--------------------|:------------|:-----------|
| **eJPT** (eLearnSecurity Junior Penetration Tester) | INE Security | 🔄 In Progress |

| **Training:** | **Academy** | **Status** | **Certification Check** |
|:--------------|:------------|:-----------|:------------------------|
| **Introduction to Linux** | Hack4u Academy | ✅ Certified | [Verify →](https://hack4u.io/certificate/5808-6641-7043-7957) | 
| **Introduction to Hacking** | Hack4u Academy | ✅ Certified | [Verify →](https://hack4u.io/certificate/4241-5464-7670-9227) |
| **Offensive Python** | Hack4u Academy | ✅ Certified | [Verify →](https://hack4u.io/certificate/4806-1915-1773-0256) |
| **Cybersecurity Basics** | Ekoparty Hackademy | ✅ Certified |
| **Offensive Security and Red Teaming** | Ekoparty Hackademy | ✅ Certified |
| **Hacking Web** | Hack4u Academy | ✅ Certified  | [Verify →](https://hack4u.io/certificate/7608-1242-2332-6880) |

---

## 🛠️ Technical Toolkit

| Category | Tools |
|:---------|:------|
| **Reconnaissance** | Nmap, Masscan, RustScan |
| **Web Testing** | Burp Suite, wfuzz, ffuf, Gobuster |
| **Exploitation** | Metasploit, custom scripts, Searchsploit |
| **Privilege Escalation** | LinPEAS, WinPEAS, pspy, evil-winrm |
| **Cracking** | John the Ripper, Hashcat, hydra |
| **Networking** | Wireshark, tcpdump |
| **Scripting** | Python, Bash, PHP|

---

## 📬 Connect With Me

I'm actively seeking opportunities in:

- **Penetration Testing**
- **Red Teaming**

| Platform | Link |
|:---------|:-----|
| **GitHub** | [github.com/DanielCabreraL](https://github.com/DanielCabreraL) |
| **LinkedIn** | [https://www.linkedin.com/in/daniel-cabrera-luque-7187a5232/](https://www.linkedin.com/in/daniel-cabrera-luque-7187a5232/) |
| **Hack The Box** | [https://profile.hackthebox.com/profile/019e8889-3002-71f6-b82b-d61de6398925](https://profile.hackthebox.com/profile/019e8889-3002-71f6-b82b-d61de6398925) |
| **Email** | danielcabreraluque@gmail.com |

---

## DISCLAIMER
This repository is currently under construction. Over time, new write-ups and solutions for the new machines I work on will be added, so the content will gradually expand.

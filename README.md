# SQL Injection Exploitation Lab – DVWA & SQLMap

## 📌 Project Overview
This project demonstrates identification and exploitation of a SQL Injection vulnerability in a controlled lab environment using DVWA and SQLMap.

The goal was to simulate a real-world web application penetration test and document the full attack workflow.

---

## 🧪 Lab Environment
**Attacker Machine:** Kali Linux  
**Target Machine:** Ubuntu Server (DVWA)  
**Web Server:** Apache2  
**Database:** MariaDB  
**Tools Used:** SQLMap, DVWA, Git  

---

## 🔍 Steps Performed
1. Installed DVWA on Ubuntu server  
2. Configured Apache and MariaDB  
3. Set DVWA security level to LOW  
4. Confirmed SQL Injection manually  
5. Captured authenticated session cookie  
6. Used SQLMap to:
   - Detect SQL injection
   - Enumerate databases
   - List tables
   - Dump user credentials  

---

## 🧨 Exploitation Result
SQLMap successfully extracted user data from the DVWA database, demonstrating the impact of improper input validation and insecure coding practices.

---

## 🛡 Mitigation Techniques
- Prepared statements (parameterized queries)
- Input validation
- Least privilege database users
- Web Application Firewall (WAF)

---

## 📸 Screenshots
See `/screenshots` folder for full attack workflow.

---

## ⚠️ Disclaimer
This project was conducted in a controlled lab environment for educational and ethical hacking practice only.

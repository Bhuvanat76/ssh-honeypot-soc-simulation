# SOC Simulation: Monitoring Live SSH Attacks Using Honeypot & SIEM

## 📌 Project Overview
This project simulates a real-world SOC (Security Operations Center) monitoring scenario by deploying an SSH honeypot to capture and analyze unauthorized access attempts. The honeypot is exposed on the default SSH port to attract attackers, while the real SSH service is secured on a non-default port.

The project focuses on understanding attacker behavior through authentication attempts, session tracking, and command-level telemetry captured in structured JSON logs.

---

## 🛠 Architecture
Attacker → SSH Honeypot (Cowrie) → JSON Logs → (Planned) SIEM Analysis

- Ubuntu Linux Server
- Cowrie SSH Honeypot
- Structured JSON event logs
- SIEM integration planned for centralized analysis

---

## 🔍 What the Logs Contain
Each event in the honeypot generates a JSON record including:
- Source IP address
- Username and password attempts
- Event type (login failure, session start/close)
- Session ID for correlation
- Timestamps for timeline analysis
- SSH client fingerprint metadata

These logs replicate the type of telemetry analyzed in real SOC environments.

---

## 🧠 Key Security Events Observed
- Repeated SSH authentication failures (brute-force behavior)
- Multiple password attempts within a single session
- Session duration tracking
- SSH client fingerprinting using cryptographic algorithms

---

## 🎯 Skills & Concepts Demonstrated
- SSH security hardening
- Honeypot deployment and management
- Log-based threat analysis
- Session correlation
- SOC-style monitoring workflow
- SIEM integration planning

---

## 🚀 Future Enhancements
- Forward Cowrie JSON logs to Splunk SIEM
- Build SPL queries for brute-force detection
- Create dashboards for attacker IPs and activity timelines
- Perform geographic analysis of attack sources

---

## ⚠️ Disclaimer
This project is for educational and research purposes only. All captured data is handled responsibly, and sensitive information is not shared publicly.

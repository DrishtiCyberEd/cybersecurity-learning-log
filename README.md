<!-- Header Banner (Vice City Neon Sunset) -->
<p align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:ff4d8d,100:ff9e2c&height=200&section=header&text=Cybersecurity%20Learning%20Log&fontSize=38&fontColor=ffffff&animation=fadeIn&fontAlignY=35" alt="Cybersecurity Learning Log Header"/>
</p>

<h3 align="center">🌴 VICE CITY LAB ARCHIVES // Hands-On Hacking, SOC Triage & Digital Forensics 🌴</h3>

<p align="center">
<img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=600&size=20&pause=1000&color=ff4d8d&center=true&vCenter=true&width=680&lines=Documenting+Every+Room+Before+GTA+6+Drops;Red+Team+Recon+%E2%80%A2+Blue+Team+Defense+%E2%80%A2+Forensics;5+TryHackMe+Rooms+Cleared+(Zero+Skips);BCA+Cloud+%26+Security+Grind+In+Progress" alt="Typing SVG" />
</p>

<!-- GTA 6 Mission HUD -->
<p align="center">
<img src="https://img.shields.io/badge/ROOMS_CLEARED-5_%2F_5_MISSIONS_PASSED-00f0ff?style=for-the-badge&logo=tryhackme&logoColor=120428&labelColor=120428" alt="Rooms Cleared" />
<img src="https://img.shields.io/badge/ALIGNMENT-RED_TEAM_LEANING_%2F_BLUE_READY-ff4d8d?style=for-the-badge&logo=shield&logoColor=ffffff&labelColor=120428" alt="Alignment" />
<img src="https://img.shields.io/badge/STATUS-ETHICAL_LABS_ONLY-ff9e2c?style=for-the-badge&logo=linux&logoColor=120428&labelColor=120428" alt="Ethical Labs Only" />
</p>

---

## 🌴 Welcome to the Lab Vault

Welcome to my hands-on cybersecurity field log!

This repository is where I keep receipts for everything I break, fix, and investigate—including **TryHackMe rooms, terminal walkthroughs, SIEM alert investigations, digital forensics cases, and tool write-ups** across offensive and defensive security.

As a **BCA student specialising in Cloud & Security**, I use this log to turn theory into muscle memory through authorised, hands-on cyber labs.

---

## 🎯 Main Storyline // Learning Goals

- Master core cybersecurity fundamentals without relying on pure memorization.
- Speedrun Linux and command-line fluency.
- Explore networking, web application vulnerabilities, and packet behavior.
- Practise both **Red Team** (offensive) and **Blue Team** (defensive) mindsets in authorised labs.
- Sharpen SIEM monitoring, threat hunting, and incident response instincts.
- Ship practical cybersecurity scripts and automation projects.

---

## 🕹️ TryHackMe Mission Board

| Mission / Room | Class & Focus Area | Status |
| :--- | :--- | :--- |
| [Offensive Security Intro](./TryHackMe/Offensive-Security-Intro) | 🔴 Red Ops • Web Enumeration & Fundamentals | ✅ Mission Passed |
| [Defensive Security Intro](./TryHackMe/Defensive-Security-Intro) | 🔵 Blue Ops • SOC Triage & Incident Containment | ✅ Mission Passed |
| [Careers in Cyber](./TryHackMe/Careers%20in%20Cyber) | 🧭 Strategy • Security Roles & Red Team Profiling | ✅ Mission Passed |
| [Inside a Computer System](./TryHackMe/Inside-a-Computer-System) | 🔍 Forensics • Hardware Architecture & Cold Boot | ✅ Mission Passed |
| [Mystery Chest](./TryHackMe/Mystery-Chest) | 📡 Recon • Proximity Attacks & Phishing Analysis | ✅ Mission Passed |

---

## 📂 Mission Debriefs & Field Receipts

### 1. Offensive Security Intro
**Platform:** TryHackMe | **Cleared:** 26 November 2026 | **Status:** ✅ Mission Passed

- **The Plot:** Stepped into an attacker's shoes to hunt down exposed endpoints on a simulated banking app (`FakeBank`).
- **What Went Down:**
  - Navigated the Linux terminal and ran directory brute-forcing with **DIRB**.
  - Uncovered hidden web routes (`/bank-transfer`) and accessed an unguarded administrative interface inside the controlled lab.
- **Takeaway:** If a sensitive endpoint isn't properly locked down, automated enumeration will find it in seconds.

📁 [Open Mission Folder & Screenshots](./TryHackMe/Offensive-Security-Intro)

---

### 2. Defensive Security Intro
**Platform:** TryHackMe | **Cleared:** 26 November 2026 | **Status:** ✅ Mission Passed

- **The Plot:** Switched to the **SOC Analyst** chair to stop an active attack hitting `https://fakebank.thm/admin`.
- **What Went Down:**
  - Spotted suspicious traffic spikes on the SIEM dashboard and traced the culprit to IP `32.122.195.63`.
  - Deployed three defensive countermeasures to shut the attack down:
    1. Blocked the malicious source IP (`32.122.195.63`).
    2. Enabled rate limiting to throttle automated brute-force requests.
    3. Activated additional anti-probing protections.
- **Takeaway:** Fast log triage + layered containment turns a noisy breach attempt into a non-event.

📁 [Open Mission Folder & Screenshots](./TryHackMe/Defensive-Security-Intro)

---

### 3. Careers in Cyber
**Platform:** TryHackMe | **Cleared:** 27 November 2026 | **Status:** ✅ Mission Passed

- **The Plot:** Mapped out the real-world cybersecurity ecosystem across offensive (Red Team) and defensive (Blue Team) career tracks.
- **What Went Down:**
  - Broke down day-to-day workflows for Security Analysts, Incident Responders, Security Engineers, Penetration Testers, and Red Teamers.
  - Completed the interactive career profiling assessment and unlocked the **Red Teamer** archetype.

📁 [Open Mission Folder & Screenshots](./TryHackMe/Careers%20in%20Cyber)

---

### 4. Inside a Computer System
**Platform:** TryHackMe | **Cleared:** 28 November 2026 | **Status:** ✅ Mission Passed

- **The Plot:** Tackled **Case CB-0047 (Cold Boot)**—a digital forensics hardware recovery operation.
- **What Went Down:**
  - Audited core hardware components (CPU, RAM, Motherboard, Storage, PSU, GPU, and Cooling) and filtered out decoy parts planted to stall the investigation.
  - Rebuilt a working 7-component forensic workstation, restored boot sequence functionality, and extracted the target flag: `THM{c01d_b00t_c0mpl3t3}`.

📁 [Open Mission Folder & Walkthrough Videos](./TryHackMe/Inside-a-Computer-System)

---

### 5. Mystery Chest (Within Range)
**Platform:** TryHackMe | **Cleared:** 28 November 2026 | **Status:** ✅ Mission Passed

- **The Plot:** Operated in the **Within Range** simulation covering passive wireless telemetry interception and social engineering defense.
- **What Went Down:**
  - Intercepted **5/5** nearby device telemetry broadcasts to understand passive proximity exposure.
  - Dissected a spoofed security alert email (`no-reply@account-alerts.co`), catching all **3/3** phishing red flags before taking the **Red Team** path.

📁 [Open Mission Folder & Screenshots](./TryHackMe/Mystery-Chest)

---

<details>
<summary>⚡ <b>Quick-Scan Loot Table: Flags, IPs & Endpoints Recovered</b> (Click to Expand)</summary>
<br/>

| Room | Target / Artifact | Technical Takeaway |
| :--- | :--- | :--- |
| **Offensive Security Intro** | `/bank-transfer` & Admin Panel | Directory enumeration (`DIRB`) exposes unlinked routes |
| **Defensive Security Intro** | Attacker IP `32.122.195.63` | SIEM correlation + IP block & rate-limiting stops `/admin` probes |
| **Inside a Computer System** | `THM{c01d_b00t_c0mpl3t3}` | Hardware verification & POST/boot troubleshooting in forensics |
| **Mystery Chest** | `no-reply@account-alerts.co` | Domain spoofing detection & wireless telemetry awareness |

</details>

---

## 🛠️ Weapon Wheel // Tools & Technologies

| Tool / Tech | Role in My Grind |
| :--- | :--- |
| **Linux & Bash CLI** | Daily driver for navigation, permissions, and terminal ops |
| **DIRB** | Web directory & hidden resource enumeration |
| **SIEM / Security Dashboards** | Threat monitoring, IP investigation, and alert mitigation |
| **Digital Forensics & Hardware** | Component verification, system assembly, and evidence recovery |
| **TryHackMe** | Authorised offensive & defensive cyber lab range |
| **Python** | Scripting & security automation (currently leveling up) |

---

## 📈 XP & Progression

Right now, my grind covers:
- Offensive security fundamentals and web directory enumeration.
- Defensive security fundamentals, SIEM triage, and active mitigation.
- Cybersecurity career architecture across Red and Blue teams.
- Computer hardware internals and cold-boot forensics recovery.
- Phishing header analysis and passive proximity attack concepts.

More TryHackMe paths, write-ups, scripts, and mini-projects dropping soon.

---

## ⚖️ Rules of Engagement (Ethical Learning)

Every single technique, scan, and investigation documented in this repository was executed strictly inside **authorised learning environments and isolated labs**.

Cybersecurity skills exist to protect systems, respect privacy, and keep digital spaces safe.

<p align="center">
  <b>🌴 Learning. Practising. Building. Improving. 🚀</b>
</p>

<!-- Footer Banner -->
<p align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:ff9e2c,100:ff4d8d&height=120&section=footer" alt="footer"/>
</p>

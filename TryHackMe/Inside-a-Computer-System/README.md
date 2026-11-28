# 🛡️ TryHackMe – Inside a Computer System

## 📌 About the Room

Completed the *Inside a Computer System* practical room and the **Cold Boot** digital forensics hardware lab on TryHackMe.  
This lab focused on identifying core computer hardware components, filtering out decoy parts from a breach scene, assembling a working desktop workstation, and recovering forensic evidence after booting the system.

## 🎯 What I Learned

- Identifying the primary functions and motherboard slots of core PC components (CPU, RAM, GPU, SSD, PSU, Network Adapter, and I/O Panel).
- Distinguishing between desktop components and incompatible decoy hardware (such as laptop GPUs, laptop chargers, and external Wi-Fi dongles).
- Understanding the physical PC assembly process and how hardware components communicate via the motherboard.
- Tracing the system boot sequence (`POST` / firmware check $\rightarrow$ OS located on SSD $\rightarrow$ OS loaded into RAM).
- Verifying hardware architecture knowledge to unlock and extract forensic evidence (`THM{c01d_b00t_c0mpl3t3}`).

## 🔍 Practical Tasks Completed

### Lab Briefing – Case CB-0047 (Cold Boot)
Reviewed the incident briefing from the TryHackMe Forensics Lab: a suspect disassembled a workstation at a breach scene and planted decoy components among the real hardware. Objective: rebuild the 7-piece machine, boot it, and email the recovered flag to the Senior Analyst.

### Hardware Identification & Filtering
Inspected all recovered parts on the workbench and separated the 7 valid desktop components from the planted impostors:
- **Installed (7/7):** CPU, Input/Output (I/O) Panel, Desktop GPU, M.2 SSD, RAM, PCIe Network Adapter, and Power Supply Unit (PSU).
- **Filtered Out (Decoys):** Laptop GPU, Laptop Power Charger, Hard Disk Drive (HDD), and USB Wi-Fi Dongle.

### Workstation Assembly & Boot Sequence
Mounted each component into its designated chassis or motherboard slot (CPU socket, DIMM slots, PCIe x16, PCIe x1, and M.2 slot) and powered on the system to load the forensic desktop environment.

### Evidence Verification & Reporting
Opened the `Evidence` folder on the recovered desktop, answered 4 hardware verification questions (covering GPU, PSU, CPU, and Motherboard roles), extracted the flag from `evidence_cb0047.txt`, and transmitted the final forensic report to `senior.analyst@tryhackme.com`.

## 🎥 Practical Lab Video Walkthroughs

### 1. Case Briefing & Workbench Overview
<video src="01-Lab-Briefing.mp4" controls width="100%"></video>

### 2. Inspecting Hardware Components
<video src="02-Parts-Overview.mp4" controls width="100%"></video>

### 3. Case File & Component Specifications
<video src="03-Case-File-Checklist.mp4" controls width="100%"></video>

### 4. Installing CPU & I/O Panel
<video src="04-Installing-CPU-and-IO.mp4" controls width="100%"></video>

### 5. Installing Desktop GPU & M.2 SSD
<video src="05-Installing-GPU-and-SSD.mp4" controls width="100%"></video>

### 6. Installing RAM & PCIe Network Adapter
<video src="06-Installing-RAM-and-Network.mp4" controls width="100%"></video>

### 7. Installing PSU & Powering On (7/7 Parts)
<video src="07-Installing-PSU-and-Boot.mp4" controls width="100%"></video>

### 8. System Boot & Hardware Verification Quiz
<video src="08-System-Boot-and-Quiz.mp4" controls width="100%"></video>

### 9. Flag Recovery & Forensic Email Report
<video src="09-Flag-Recovery-and-Report.mp4" controls width="100%"></video>

### 10. Lab Completion Summary
<video src="10-Lab-Completion.mp4" controls width="100%"></video>

## 💡 Key Takeaway

Understanding the physical hardware layer is essential in cybersecurity and digital forensics. Knowing how components like the CPU, RAM, storage drives, and motherboard interact makes it much easier to troubleshoot systems, understand how volatile vs. non-volatile memory works during incident response, and reconstruct compromised machines.

## 🏁 Completion

*Room Progress: 100%*  
Completed on: 28 November 2026  

🔗 [View My TryHackMe Achievement](YOUR_TRYHACKME_ACHIEVEMENT_LINK_HERE)

*Continuing to build my cybersecurity foundations through hands-on labs and practical learning.*  
*Learning Area:* Cybersecurity | Computer Hardware Architecture | Digital Forensics Fundamentals

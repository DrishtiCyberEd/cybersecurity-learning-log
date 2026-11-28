# 🛡️ TryHackMe – Mystery Chest (Within Range)

## 📌 About the Room

Completed the interactive *Mystery Chest – Within Range* side quest on TryHackMe.  
This scenario simulated a passive proximity attack in a café environment, demonstrating how attackers can silently harvest device telemetry without physical access and weaponise that information into a targeted, convincing phishing lure.

## 🎯 What I Learned

- Understanding passive device fingerprinting and the metadata smartphones leak by default (device type, OS, browser, battery level, language, timezone, and approximate location).
- Recognising how harvested device profile details are used to craft tailored social engineering and phishing messages.
- Identifying key phishing red flags even when a message contains accurate personal or device details.
- Verifying sender email addresses, inspecting destination links, and recognising artificial urgency tactics ("Act within 30 minutes").
- Understanding the difference between **Red Team** (offensive security simulation) and **Blue Team** (defensive detection and response) methodologies.

## 🔍 Practical Simulation Steps Completed

### 1. Scenario Setup & Device Pairing
- Launched the *Within Range* simulation exploring what a nearby actor in a café can learn without ever touching or speaking to the target.
- Paired the desktop session with the simulated mobile device via QR code to monitor real-time exposure levels.

### 2. Passive Signal Interception
- Observed 5/5 passive signals intercepted from the simulated device in under a minute (`Windows` desktop/device profile, `Chrome` browser, `100%` battery, `en-US` language, `Asia/Kolkata` timezone, and `Pune, IN / MH` location).
- Saw how these seemingly harmless data points combine to form a working target profile.

### 3. Targeted Phishing & Red Flag Analysis
- Received a spoofed **Account Security** alert (`no-reply@account-alerts.co`) claiming an unrecognised device logged in near my location.
- Spotted all **3/3 red flags** that exposed the message as fake:
  1. **The Address:** Sent from an unofficial domain (`account-alerts.co`) rather than the legitimate service domain.
  2. **The Link:** Directed to an external verification URL (`account-alerts.co/verify`).
  3. **The Deadline:** Used manufactured panic (*"secure your account within 30 minutes or it will be suspended"*) to rush the victim into clicking without verifying.

### 4. Security Mindset & Team Alignment
- Reviewed how offensive and defensive security professionals use these exact techniques legally to protect users.
- Selected **Red Team** (breaking in first to uncover gaps before malicious actors exploit them) and completed the side quest with a 100% score.

## 📸 Practical Lab Evidence

### 1. Within Range – Scenario Introduction
![Within Range Intro](01-Within-Range-Intro.png)

### 2. Connecting Simulated Device
![Scanning QR Code](02-Scanning-QR-Code.png)

### 3. Starting Phone Exposure Simulation
![Starting Phone Simulation](03-Starting-Phone-Simulation.png)

### 4. Intercepted Device Profile & Telemetry (5/5 Signals)
![Intercepted Device Signals](04-Intercepted-Device-Signals.png)

### 5. Profile Weaponisation Alert
![Profile Exploitation Alert](05-Profile-Exploitation-Alert.png)

### 6. Spoofed Security Notification Triggered
![New Login Notification](06-New-Login-Notification.png)

### 7. Evaluating the Phishing Email
![Analyzing Phishing Email](07-Analyzing-Phishing-Email.png)

### 8. Identifying the Three Phishing Red Flags
![Identifying Red Flags](08-Identifying-Red-Flags.png)

### 9. Choosing a Side – Red Team vs. Blue Team
![Red Team vs Blue Team](09-Red-Team-vs-Blue-Team.png)

### 10. Side Quest Completion & Key Takeaways
![Side Quest Completed](10-Side-Quest-Completed.png)

## 💡 Key Takeaway

Phones and browsers leak significant metadata by default, and attackers use those familiar details to make phishing lures feel authentic. Never treat personalised details in an alert as proof of legitimacy—always pause, ignore artificial urgency, and verify the sender's domain before clicking any link.

## 🏁 Completion

*Side Quest Progress: 100% (3/3)*  
*Signals Found:* 5/5 | *Red Flags Spotted:* 3/3 | *Team Chosen:* Red Team  
Completed on: 28 November 2026  

🔗 [View My TryHackMe Profile](https://tryhackme.com/)

*Continuing to build my cybersecurity foundations through hands-on labs and practical learning.*  
*Learning Area:* Social Engineering | Phishing Analysis | Digital Privacy & Red Teaming

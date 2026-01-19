# CYBER SECURITY INTERNSHIP – TASK 3  
## Networking Basics for Cyber Security

### 📌 Objective
The objective of this task is to understand fundamental networking concepts and analyze real-time network traffic using packet capture tools. This task focuses on identifying network protocols, observing TCP connection behavior, analyzing DNS queries, and differentiating between encrypted and unencrypted traffic from a cybersecurity perspective.

---

### 🛠 Tools Used
- **Primary Tool:** Wireshark  
- **Operating System:** Kali Linux / Windows   

---

### 🔍 Networking Concepts Covered
- IP Addressing  
- MAC Addressing  
- TCP (Transmission Control Protocol)  
- UDP (User Datagram Protocol)  
- DNS (Domain Name System)  
- Packet Sniffing  
- HTTP vs HTTPS  

---

### ⚙️ Methodology
1. Launched Wireshark and selected the active network interface.  
2. Captured live network traffic during normal browsing activity.  
3. Applied protocol-based filters such as:
   - `tcp`
   - `dns`
   - `http`
   - `tls`
4. Observed the TCP three-way handshake (SYN, SYN-ACK, ACK).  
5. Captured and analyzed DNS queries generated while accessing websites.  
6. Compared plain-text HTTP traffic with encrypted HTTPS traffic.  
7. Saved the packet capture for analysis.

---

### 📊 Observations
- TCP establishes reliable connections using a three-way handshake.  
- UDP transmits data without connection establishment, making it faster but unreliable.  
- DNS resolves domain names into IP addresses before communication begins.  
- HTTP traffic exposes readable data and is vulnerable to sniffing.  
- HTTPS encrypts data using SSL/TLS, ensuring secure communication.  

---

### 🛡 Security Analysis
- Unencrypted protocols pose security risks, especially on public networks.  
- Encrypted traffic significantly reduces the risk of data interception.  
- Network traffic analysis is essential for detecting suspicious activity and potential cyber attacks.

---

### 📁 Deliverables
- `task3_network_capture.pcapng` – Network packet capture file  
- `README.md` – Technical analysis report  
- Screenshots of TCP handshake, and HTTP/HTTPS analysis  

---

### 🎯 Final Outcome
This task provided hands-on experience in network traffic analysis and strengthened foundational knowledge required for network security monitoring and threat detection.

# Week-3-PwnTillDawn-
Security Tools Lab

## 🎯 Objective
The objective of this lab is to perform penetration testing using the 6 stages of system hacking:
- Reconnaissance
- Scanning
- Gaining Access
- Privilege Escalation
- Maintain Access
- Clear Tracks

---

## 🌐 Step 1: VPN Connection
Connected to the PwnTillDawn VPN using OpenVPN.

```bash
sudo openvpn PwnTillDawn.ovpn

✅ Connection successful:
Initialization Sequence Completed

🔍 Step 2: Reconnaissance
Performed network discovery to identify active hosts.
nmap -sn 10.150.150.0/24

📌 Findings:
Multiple active hosts were identified in the network.

📌 Selected Target:
10.150.150.100

📡 Step 3: Scanning
Initial full scan was attempted but was slow due to VPN latency.
nmap -p- -sV -sC -Pn 10.150.150.100
To optimize, a faster scan was used:
nmap -Pn -F 10.150.150.100

📌 Observation:
Some hosts did not respond properly
Possible firewall or filtering in place

💥 Step 4: Gaining Access
Attempts were made to enumerate services and identify vulnerabilities.
Tools used:
Nmap
Basic enumeration techniques

📌 Issue:
Target system did not expose clear vulnerable services
Some hosts appeared filtered or unresponsive

📌 Result:
❌ Unable to gain initial access

🔐 Step 5: Privilege Escalation
This step could not be performed because:
No initial access was obtained

🔁 Step 6: Maintain Access
Not applicable due to lack of system access.

🧹 Step 7: Clear Tracks
Not performed.
However, in a real scenario:
history -c

🏁 Step 8: Flag Capture
❌ Flag was not obtained due to inability to gain access.

⚠️ Challenges Faced
VPN network latency causing slow scans
Some hosts not responding to scans
Difficulty identifying exploitable services
Possible firewall or intrusion prevention system

📚 Conclusion
Although full exploitation was not achieved, this lab provided valuable experience in:
VPN setup and usage
Network reconnaissance
Port scanning techniques
Understanding real-world challenges such as filtering and latency
This demonstrates the importance of persistence, enumeration, and adapting scanning strategies during penetration testing.

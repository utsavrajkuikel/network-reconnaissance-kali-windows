# Local Network Reconnaissance Using Kali Linux

## Overview

This project demonstrates a basic but realistic cybersecurity lab where a Kali Linux virtual machine performs network reconnaissance against a Windows system on the same local network. The goal is to understand host discovery, ICMP behavior, firewall filtering, and basic port scanning using industry-standard tools.

This lab was performed ethically on self-owned devices in a controlled home network.

---

## Lab Objective

* Verify network connectivity between Kali Linux and a Windows host
* Identify live hosts using ICMP (ping)
* Perform TCP port scanning using Nmap
* Analyze the effect of Windows Firewall on scan results
* Interpret scan output correctly (filtered vs open ports)

---

## Environment Setup

**Attacker Machine:**

* Kali Linux (Virtual Machine)
* Platform: macOS (UTM virtualization)

**Target Machine:**

* Windows Laptop (Physical)

**Network:**

* Same local Wi‑Fi network (192.168.1.0/24)

---

## Tools Used

* `ping`
* `nmap`
* Kali Linux terminal

---

## Step 1: Identify Target IP Address

The Windows machine IP address was identified using standard network settings.

Example:

```
Target IP: 192.168.1.8
```

---

## Step 2: Host Discovery Using Ping

Command executed from Kali Linux:

```
ping 192.168.1.8
```

![Ping Results](screenshots/ping-results.png)

### Observation

* ICMP replies received
* TTL value observed as 128, indicating a Windows-based system
* Some packet loss observed due to Wi‑Fi and VM networking

### Conclusion

The target host is reachable and online.

---

## Step 3: Port Scanning with Nmap

Command executed:

```
nmap 192.168.1.8
```
![Nmap Scan](screenshots/nmap-scan.png)


### Nmap Results Summary

* Host confirmed as up
* All 1000 common TCP ports reported as filtered
* No open ports displayed
* MAC address resolved, confirming same LAN

### Interpretation

* Windows Firewall is actively filtering inbound connections
* Ports are not closed, but silently dropped (secure configuration)

---

## Security Insight

* A lack of open ports does NOT indicate failure
* Filtered ports demonstrate a hardened system
* Understanding defensive controls is as important as finding vulnerabilities

---

## Ethical Considerations

* Scans performed only on self-owned devices
* Conducted in a private lab environment
* No exploitation or intrusive actions performed

---

## Skills Demonstrated

* Network reconnaissance fundamentals
* TCP/IP and subnet awareness
* Firewall behavior analysis
* Nmap output interpretation
* Ethical cybersecurity lab practices

---

## Future Enhancements

* Compare scans with Windows Firewall disabled
* Perform service/version detection (`nmap -sV`)
* Introduce a Windows VM for controlled service exposure
* Centralize logs using Splunk

---

## Disclaimer

This project is for educational purposes only. No unauthorized systems were targeted.

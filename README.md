# Wireshark Network Traffic Analysis Project

This project demonstrates practical network packet analysis using Wireshark on Parrot OS (running inside VMware Workstation).  
The objective is to capture and analyze fundamental network protocols including ARP, DNS, TCP 3-Way Handshake, and HTTP in order to understand how network communication works at the packet level.

---

## 1. Project Overview

Tasks performed during this project:

- Captured live packets on the virtual network interface (ens33)
- Applied protocol-specific Wireshark display filters
- Analyzed packets at header and payload level
- Identified communication flow for multiple protocols
- Saved PCAP files and documented findings with screenshots
- Prepared a structured report and repository for GitHub

Traffic Generated Using Following Commands:

```ping -c 3 google.com```
```ping -c 3 example.com```
```curl http://example.com```

**Screenshot Location**

`screenshots/wireshark_ping.png`


Protocols analyzed:

- ARP (Address Resolution Protocol)
- DNS (Domain Name System)
- TCP 3-Way Handshake (SYN, SYN-ACK, ACK)
- HTTP Request and Response

---

## 2. Lab Setup

| Component        | Details                     |
|------------------|-----------------------------|
| Host OS          | Windows                     |
| Virtual Machine  | VMware Workstation          |
| Guest OS         | Parrot OS                   |
| Analysis Tool    | Wireshark                   |
| Network Mode     | NAT                         |
| Interface Used   | ens33                       |

---

## 3. Protocol Analysis

### 3.1 ARP Analysis

**Display Filter**

**Observations**

- ARP Request was broadcast from the client system:  
  "Who has <gateway IP>? Tell <client IP>"
- Target MAC address was broadcast (ff:ff:ff:ff:ff:ff)
- ARP is used to resolve IP addresses to MAC addresses within a LAN.

**Screenshot Location**

`screenshots/arp.png`

---

### 3.2 DNS Analysis

**Display Filter**

**Observations**

- A DNS query was sent for a domain such as google.com.
- Query Type: A (IPv4 Address)
- DNS server responded with the resolved IP address.
- Demonstrates domain-to-IP address translation.

**Screenshot Location**

`screenshots/dns.png`

---

### 3.3 TCP 3-Way Handshake Analysis

**Display Filter**

**Observations**

- SYN initiated by client
- SYN-ACK from the server
- ACK from the client completing the handshake
- Demonstrates reliable connection establishment in TCP

**Screenshot Location**

`screenshots/tcp.png`

---

### 3.4 HTTP Request and Response Analysis

**Display Filter**

**Observations**

- HTTP GET request was captured, showing headers like Host, User-Agent, Accept, etc.
- Server responded with HTTP/1.1 200 OK
- Response headers included Server, Content-Type, Date, etc.
- HTML response body visible in the packet

**Screenshot Location**

`screenshots/http1.png`
`screenshots/http2.png`

---

## 4. File Structure
```
Wireshark-Network-Traffic-Analysis/
│
├── README.md
│
├── screenshots/
│ ├── arp.png
│ ├── dns.png
│ ├── tcp-handshake.png
│ └── http.png
├── Wireshark_Traffic_Analysis.pdf
```

---

## 5. What I Learned

- How to capture, filter, and analyze packets in Wireshark
- How ARP resolves IP-to-MAC mappings within a LAN
- How DNS resolves domain names to IP addresses
- How TCP establishes a reliable connection using the 3-way handshake
- How HTTP requests and responses work at the packet level
- Understanding of protocol headers, payloads, and traffic flow
- Improved ability to investigate and document network traffic
- Hands-on experience relevant to cybersecurity, SOC analysis, and networking fundamentals

---

## 6. Conclusion

This project provided hands-on understanding of core networking protocols and how communication takes place between client and server systems.  
It strengthened practical skills in packet capture, protocol analysis, and documentation — essential skills for cybersecurity and SOC Analyst roles.

---

## 7. Author

Yash Nishad

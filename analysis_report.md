# Wireshark Packet Analysis Report

**Classification:** Internal / Lab Report
**Platform:** Kali Linux VM | Interface: `eth0`
**Tool:** Wireshark
**Status:** Completed

---

## 1. Objective

Perform a live packet capture on the `eth0` network interface using Wireshark to observe, identify, and analyze real-world network protocol behavior across multiple layers of the OSI model.

---

## 2. Lab Environment

| Parameter         | Value              |
|-------------------|--------------------|
| Tool              | Wireshark          |
| Operating System  | Kali Linux VM      |
| Capture Interface | eth0               |
| Source IP         | 10.0.2.15          |
| DNS Server        | 192.168.29.1       |

---

## 3. Traffic Generation Methods

Network traffic was generated using the following techniques to produce a diverse capture sample:

- Browsing websites (HTTP/HTTPS)
- Accessing online services (Google, GitHub)
- DNS lookups for multiple domains
- Ping operations (ICMP Echo)

---

## 4. Protocol Analysis

### 4.1 DNS — Domain Name System

**OSI Layer:** Application (Layer 7)
**Purpose:** Translates human-readable domain names into IP addresses.

**Observed Domains:**

| Domain               | Direction |
|----------------------|-----------|
| github.com           | Query     |
| www.google.com       | Query     |
| fonts.gstatic.com    | Query     |

**Packet Details:**

| Field       | Value           |
|-------------|-----------------|
| Source IP   | 10.0.2.15       |
| Destination | 192.168.29.1    |
| Protocol    | UDP / DNS       |
| Port        | 53              |

**Security Relevance:**
DNS is foundational to all internet communication. Monitoring DNS traffic helps detect DNS tunneling, C2 beacon activity, and connections to known malicious domains.

---

### 4.2 ICMP — Internet Control Message Protocol

**OSI Layer:** Network (Layer 3)
**Purpose:** Provides network diagnostics and connectivity verification.

**Observed Activity:**

| Packet Type  | Description                          |
|--------------|--------------------------------------|
| Echo Request | Sent from local machine to remote host |
| Echo Reply   | Received from remote host            |

**Security Relevance:**
ICMP is widely used for reconnaissance (ping sweeps) and can be abused for covert data exfiltration (ICMP tunneling). No anomalies were observed in this capture.

---

### 4.3 TCP — Transmission Control Protocol

**OSI Layer:** Transport (Layer 4)
**Purpose:** Provides reliable, ordered, and error-checked delivery of data between hosts.

**Observed Packet Types:**

| Packet Type     | Description                        |
|-----------------|------------------------------------|
| TCP ACK         | Acknowledgement of received data   |
| TCP Keep-Alive  | Maintains idle session connections |

**Security Relevance:**
TCP session analysis allows identification of active connections, open ports, and persistent sessions that may indicate unauthorized services or long-running connections.

---

### 4.4 HTTP — HyperText Transfer Protocol

**OSI Layer:** Application (Layer 7)
**Purpose:** Transfers web content between client and server in plaintext.

**Observed Request:**

```
GET /success.txt?ipv6 HTTP/1.1
```

**Security Relevance:**
HTTP traffic is unencrypted and can expose sensitive data including cookies, credentials, and request parameters. Its presence alongside TLS traffic may indicate mixed-content or legacy service use.

---

### 4.5 TLS — Transport Layer Security (v1.2 & v1.3)

**OSI Layer:** Presentation (Layer 6)
**Purpose:** Encrypts communication between client and server to ensure confidentiality and integrity.

**Observed Activity:**

| Event                   | Description                              |
|-------------------------|------------------------------------------|
| TLS Handshake           | Negotiation of cipher suite and version  |
| Certificate Exchange    | Server identity verification             |
| Encrypted Application Data | Payload protected from inspection    |

**Versions Observed:** TLSv1.2, TLSv1.3

**Security Relevance:**
TLS prevents eavesdropping and man-in-the-middle attacks. TLSv1.3 is the current recommended standard; presence of TLSv1.2 should be noted for compliance auditing.

---

## 5. Findings Summary

| Protocol | OSI Layer     | Purpose                  | Observed |
|----------|---------------|--------------------------|----------|
| DNS      | Application   | Domain Name Resolution   | ✅ Yes   |
| ICMP     | Network       | Connectivity Testing     | ✅ Yes   |
| TCP      | Transport     | Reliable Communication   | ✅ Yes   |
| HTTP     | Application   | Web Content Transfer     | ✅ Yes   |
| TLSv1.2  | Presentation  | Encrypted Communication  | ✅ Yes   |
| TLSv1.3  | Presentation  | Encrypted Communication  | ✅ Yes   |

---

## 6. Captured Packet Summary

| Category              | Details                                    |
|-----------------------|--------------------------------------------|
| Source Host           | 10.0.2.15 (Kali Linux VM)                  |
| Destination Hosts     | Google Services, GitHub Services, DNS Server |
| DNS Packets           | Queries and Responses                      |
| ICMP Packets          | Echo Requests and Echo Replies             |
| TCP Packets           | ACK, Keep-Alive                            |
| HTTP Packets          | GET Requests                               |
| TLS Packets           | Handshake, Certificate, Application Data   |

---

## 7. Security Observations

- DNS queries resolved successfully with expected query/response pairs to `192.168.29.1`.
- ICMP Echo Request/Reply confirmed stable end-to-end connectivity with remote hosts.
- TCP sessions established and maintained with proper ACK sequencing.
- HTTP GET request captured in plaintext — indicates non-encrypted endpoint communication.
- TLS traffic confirmed encrypted sessions to Google and GitHub services.
- **No malformed, fragmented, or suspicious packets were observed during the capture period.**

---

## 8. Conclusion

The Wireshark packet capture on interface `eth0` successfully recorded and identified six distinct protocols: DNS, ICMP, TCP, HTTP, TLSv1.2, and TLSv1.3. The analysis demonstrates how these protocols operate across multiple OSI layers to enable domain resolution, connectivity testing, reliable transport, and secure web communication.

The capture confirmed normal and expected network behavior with no indicators of compromise or anomalous activity. Wireshark proved effective as a full-stack protocol analysis tool for network visibility and security monitoring in a lab environment.

---

*Report generated from live packet capture — Kali Linux VM, eth0 interface.*

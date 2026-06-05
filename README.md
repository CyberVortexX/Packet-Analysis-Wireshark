# 🦈 Packet Analysis Using Wireshark

A hands-on network traffic capture and protocol analysis lab performed on Kali Linux using Wireshark.

---

## 📌 Objective

Capture live network traffic on a Kali Linux virtual machine, identify active network protocols, and analyze how devices communicate across different OSI layers.

---

## 🛠️ Tool & Environment

| Parameter         | Value              |
|-------------------|--------------------|
| Tool              | Wireshark          |
| Operating System  | Kali Linux VM      |
| Network Interface | eth0               |

---

## 🚀 Procedure

1. Install and launch Wireshark on Kali Linux
2. Select the active network interface — `eth0`
3. Start packet capture
4. Generate traffic by browsing websites and running ping operations
5. Capture packets for approximately one minute
6. Stop the capture
7. Apply protocol filters (`dns`, `icmp`, `tcp`, `http`, `tls`) to isolate traffic
8. Identify and document protocols observed in the capture
9. Export the capture as a `.pcap` file

---

## 📡 Protocols Identified

### DNS — Domain Name System

Resolves human-readable domain names into IP addresses.

**Domains observed:**
- `github.com`
- `www.google.com`
- `fonts.gstatic.com`

**Wireshark filter:** `dns`

---

### ICMP — Internet Control Message Protocol

Used for network diagnostics and connectivity testing.

**Packets captured:**
- Echo Request (ping sent)
- Echo Reply (ping received)

**Wireshark filter:** `icmp`

---

### TCP — Transmission Control Protocol

Provides reliable, ordered delivery of data between hosts.

**Packets observed:**
- TCP ACK
- TCP Keep-Alive

**Wireshark filter:** `tcp`

---

### HTTP — HyperText Transfer Protocol

Transfers web content in plaintext between client and server.

**Wireshark filter:** `http`

---

### TLS — Transport Layer Security (v1.2 & v1.3)

Encrypts communication between client and server for secure web browsing.

**Wireshark filter:** `tls`

---

## 📋 Protocol Summary

| Protocol | Layer         | Purpose                 | Observed |
|----------|---------------|-------------------------|----------|
| DNS      | Application   | Domain Name Resolution  | ✅       |
| ICMP     | Network       | Connectivity Testing    | ✅       |
| TCP      | Transport     | Reliable Communication  | ✅       |
| HTTP     | Application   | Web Content Transfer    | ✅       |
| TLSv1.2  | Presentation  | Encrypted Communication | ✅       |
| TLSv1.3  | Presentation  | Encrypted Communication | ✅       |

---

## 📁 Deliverables

```
wireshark-analysis/
├── README.md                  # This file
├── analyst_report.md          # Detailed protocol analysis report
├── capture.pcap               # Raw Wireshark packet capture file
└── screenshots/
    ├── 01_capture_started.png
    ├── 02_capture_stopped.png
    ├── 03_dns_filter.png
    ├── 04_icmp_filter.png
    └── 05_tcp_filter.png
```

---

## 🖼️ Screenshots

| # | Screenshot            | Description                        |
|---|-----------------------|------------------------------------|
| 1 | Capture Started       | Wireshark live capture on eth0     |
| 2 | Capture Stopped       | Capture ended with packets listed  |
| 3 | DNS Filter Results    | `dns` filter applied               |
| 4 | ICMP Filter Results   | `icmp` filter applied              |
| 5 | TCP Filter Results    | `tcp` filter applied               |

---

## ✅ Conclusion

The Wireshark packet capture on `eth0` successfully identified DNS, ICMP, TCP, HTTP, and TLS traffic generated during normal web browsing and ping operations. The lab demonstrates how multiple protocols collaborate across OSI layers to enable domain resolution, transport reliability, connectivity testing, and encrypted communication.

---

*Lab performed on Kali Linux VM — Wireshark packet capture & protocol analysis.*

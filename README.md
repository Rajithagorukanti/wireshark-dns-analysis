# wireshark-dns-analysis
## Overview
This project demonstrates how DNS (Domain Name System) queries and responses can be captured and analysed using Wireshark. DNS is responsible for converting human‑readable domain names (like `www.bing.com`) into IP addresses that computers use to communicate.

By applying the `dns` filter in Wireshark and generating traffic through normal browsing, we can observe how devices request and receive DNS information in real time.

## What I Did
- Captured live DNS traffic on my system using Wireshark.
- Applied the `dns` display filter to isolate DNS packets.
- Triggered DNS lookups by visiting websites (e.g., WhatsApp Web, Bing, BBC).
- Observed both **DNS queries** (requests) and **DNS responses** (answers).
- Examined packet details including:
  - Query type (A / AAAA)
  - Domain names
  - Source and destination IPs
  - Transaction IDs
  - Response codes
## Key Findings
### **1. DNS Queries**
My device sent DNS queries asking for the IP addresses of domains such as:
- `web.whatsapp.com`
- `www.bing.com`
- `emp.bbc.co.uk`
- `a.nel.cloudflare.com`
These queries were visible in Wireshark as:
- **Standard query A <domain>**
- **Standard query AAAA <domain>**
### **2. DNS Responses**
DNS servers replied with IPv4 or IPv6 addresses.  
Responses appeared as:
- **Standard query response A <IP>**
- **Standard query response AAAA <IPv6>**

This confirms successful DNS resolution.

### **3. IPv4 vs IPv6**
My network uses IPv6 heavily (mobile hotspot), so many responses were AAAA records.

### **4. Background DNS Traffic**
Applications like Teams, Skype, and Copilot also generated DNS traffic.  
This is normal behaviour for modern systems.
## Screenshots
Screenshots included in this repository:
- `dns-query.png` — Example DNS query packet  
- `dns-response.png` — Example DNS response packet  
- `dns-details.png` — Full packet breakdown (middle + hex pane)
## What I Learned
- How DNS resolution works behind the scenes.
- How to filter and analyse DNS packets in Wireshark.
- How to identify query/response pairs using Transaction IDs.
- How applications constantly perform DNS lookups in the background.
- How IPv4 and IPv6 DNS records differ.
## Tools Used
- Wireshark (packet capture and analysis)
- Windows 11 (local system)
- Mobile hotspot (network source)



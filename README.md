# Network Traffic & Attack Analysis (Wireshark)

## 1. Incident Summary
Simulated and captured local network traffic (`soc_attack_lab.pcap`) to detect reconnaissance (TCP SYN Scan) and web authentication abuse (HTTP POST Brute-Force) targeting an internal HTTP service.

## 2. Key Findings & Evidence (5 Core SOC Indicators)
| Indicator | Observed Value |
| :--- | :--- |
| **Attacker IP** | `127.0.0.1` (Simulated Threat Actor) |
| **Target IP** | `127.0.0.1` (Local Web Server) |
| **Target Port / Service** | `8080/TCP` (HTTP) |
| **Attack Vectors** | TCP SYN Port Scan (`nmap -sS`) & HTTP POST Brute-Force (`/login.php`) |
| **Wireshark Filters Used** | `tcp.flags.syn == 1 && tcp.flags.ack == 0`, `http.request.method == "POST"` |

## 3. Packet Analysis & Screenshots
- **Port Scan Detection (`1-syn-scan.png`):** Identified rapid sequential TCP `SYN` probes targeting ports `8080`, `443`, `22`, and `80` without completing the 3-way handshake[cite: 1].
- **Brute-Force Detection (`2-http-bruteforce.png`):** Detected repeated automated `HTTP POST` requests sent to `/login.php` using `curl/8.20.0`[cite: 2, 3].
- **Stream Reconstruction (`3-follow-stream.png`):** Used **Follow HTTP Stream** to extract cleartext credential payloads (`username=admin&password=...`) and server `501` responses[cite: 2].

## 4. Mitigation & SOC Recommendations
1. Enforce rate-limiting and account lockout policies on authentication endpoints (`/login.php`).
2. Deploy WAF rules to block automated scripting user-agents (`curl`) targeting login forms.
3. Configure firewall/IPS thresholds to drop rapid half-open TCP `SYN` scans.

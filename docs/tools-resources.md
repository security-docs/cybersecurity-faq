# Cybersecurity Tools & Resources Compendium

A comprehensive, categorized reference of essential cybersecurity tools and resources.

---

## 🔍 Reconnaissance & OSINT

### Passive Reconnaissance

| Tool | Description | Platform |
|------|-------------|----------|
| [Shodan](https://www.shodan.io/) | Internet-wide device search engine | Web/API |
| [Censys](https://censys.io/) | Internet asset discovery | Web/API |
| [theHarvester](https://github.com/laramies/theHarvester) | Email, subdomain, IP gathering | CLI |
| [Maltego](https://www.maltego.com/) | Visual link analysis | GUI |
| [SpiderFoot](https://github.com/smicallef/spiderfoot) | Automated OSINT collection | CLI/Web |
| [Recon-ng](https://github.com/lanmaster53/recon-ng) | Modular reconnaissance framework | CLI |

### Subdomain Enumeration

| Tool | Description | Speed |
|------|-------------|-------|
| [Amass](https://github.com/OWASP/Amass) | Comprehensive subdomain mapping | Medium |
| [Subfinder](https://github.com/projectdiscovery/subfinder) | Fast passive subdomain discovery | Fast |
| [Assetfinder](https://github.com/tomnomnom/assetfinder) | Find related domains and subdomains | Fast |
| [Sublist3r](https://github.com/aboul3la/Sublist3r) | Classic subdomain enumeration | Medium |

### DNS Tools

| Tool | Description |
|------|-------------|
| [DNSRecon](https://github.com/darkoperator/dnsrecon) | DNS enumeration script |
| [Fierce](https://github.com/mschwager/fierce) | DNS reconnaissance |
| [dig](https://linux.die.net/man/1/dig) | DNS lookup utility |
| [DNSX](https://github.com/projectdiscovery/dnsx) | Fast DNS toolkit |

---

## 🌐 Web Application Testing

### Web Proxies

| Tool | Description | Cost |
|------|-------------|------|
| [Burp Suite Pro](https://portswigger.net/burp/pro) | Industry standard web proxy | $449/year |
| [Burp Suite Community](https://portswigger.net/burp/communitydownload) | Free version of Burp | Free |
| [OWASP ZAP](https://www.zaproxy.org/) | Open source web proxy | Free |
| [Caido](https://caido.io/) | Modern web security toolkit | Free/Paid |
| [mitmproxy](https://mitmproxy.org/) | Programmable HTTP/S proxy | Free |

### Web Scanners & Fuzzers

| Tool | Description |
|------|-------------|
| [Nuclei](https://github.com/projectdiscovery/nuclei) | Template-based vulnerability scanner |
| [ffuf](https://github.com/ffuf/ffuf) | Fast web fuzzer |
| [Gobuster](https://github.com/OJ/gobuster) | Directory/DNS brute forcer |
| [Feroxbuster](https://github.com/epi052/feroxbuster) | Recursive content discovery |
| [wfuzz](https://github.com/xmendez/wfuzz) | Web application fuzzer |
| [Nikto](https://github.com/sullo/nikto) | Web server scanner |

### SQL Injection

| Tool | Description |
|------|-------------|
| [SQLMap](https://github.com/sqlmapproject/sqlmap) | Automated SQL injection |
| [NoSQLMap](https://github.com/codingo/NoSQLMap) | NoSQL injection tool |
| [JSQL Injection](https://github.com/ron190/jsql-injection) | Java-based SQL injection |

### XSS & Client-Side

| Tool | Description |
|------|-------------|
| [XSStrike](https://github.com/s0md3v/XSStrike) | XSS detection suite |
| [Dalfox](https://github.com/hahwul/dalfox) | Parameter analysis for XSS |
| [XSSer](https://github.com/epsylon/xsser) | XSS testing framework |

---

## 🖥️ Network & Infrastructure

### Port Scanning

| Tool | Description | Use Case |
|------|-------------|----------|
| [Nmap](https://nmap.org/) | Network discovery and auditing | All-purpose |
| [Masscan](https://github.com/robertdavidgraham/masscan) | Internet-scale port scanning | Speed |
| [RustScan](https://github.com/RustScan/RustScan) | Fast port scanner with Nmap integration | Speed + detail |
| [Zmap](https://zmap.io/) | Internet-wide scanning | Research |

### Network Analysis

| Tool | Description |
|------|-------------|
| [Wireshark](https://www.wireshark.org/) | Packet capture and analysis |
| [tcpdump](https://www.tcpdump.org/) | CLI packet analyzer |
| [NetworkMiner](https://www.netresec.com/?page=NetworkMiner) | Network forensic analyzer |
| [Zeek/Bro](https://zeek.org/) | Network security monitoring |

### Vulnerability Scanners

| Tool | Description | Cost |
|------|-------------|------|
| [Nessus](https://www.tenable.com/products/nessus) | Comprehensive vuln scanner | Paid (limited free) |
| [OpenVAS](https://www.openvas.org/) | Open source vuln scanner | Free |
| [Qualys](https://www.qualys.com/) | Cloud-based vulnerability management | Paid |
| [Nexpose](https://www.rapid7.com/products/nexpose/) | Rapid7 vuln scanner | Paid |

---

## 💥 Exploitation Frameworks

| Tool | Description |
|------|-------------|
| [Metasploit Framework](https://www.metasploit.com/) | Penetration testing framework |
| [Cobalt Strike](https://www.cobaltstrike.com/) | Red team operations platform (Paid) |
| [Sliver](https://github.com/BishopFox/sliver) | Open source C2 framework |
| [Havoc](https://github.com/HavocFramework/Havoc) | Modern C2 framework |
| [Covenant](https://github.com/cobbr/Covenant) | .NET C2 framework |

### Payload Generation

| Tool | Description |
|------|-------------|
| [msfvenom](https://www.offensive-security.com/metasploit-unleashed/msfvenom/) | Metasploit payload generator |
| [Veil](https://github.com/Veil-Framework/Veil) | Payload generation framework |
| [Shellter](https://www.shellterproject.com/) | Dynamic PE infector |

---

## 🔐 Password & Credential Attacks

### Password Cracking

| Tool | Description | Best For |
|------|-------------|----------|
| [Hashcat](https://hashcat.net/hashcat/) | GPU-accelerated cracking | Speed, GPU use |
| [John the Ripper](https://www.openwall.com/john/) | CPU password cracker | Versatility |
| [Hydra](https://github.com/vanhauser-thc/thc-hydra) | Network login brute forcer | Online attacks |
| [Medusa](https://github.com/jmk-foofus/medusa) | Parallel login brute forcer | Online attacks |

### Wordlists

| Resource | Description |
|----------|-------------|
| [SecLists](https://github.com/danielmiessler/SecLists) | Comprehensive security wordlists |
| [RockYou](https://github.com/brannondorsey/naive-hashcat/releases) | Classic password wordlist |
| [CrackStation](https://crackstation.net/crackstation-wordlist-password-cracking-dictionary.htm) | Large dictionary |

---

## 🏢 Active Directory

| Tool | Description |
|------|-------------|
| [BloodHound](https://github.com/BloodHoundAD/BloodHound) | AD attack path mapping |
| [Mimikatz](https://github.com/gentilkiwi/mimikatz) | Credential extraction |
| [Rubeus](https://github.com/GhostPack/Rubeus) | Kerberos abuse toolkit |
| [Impacket](https://github.com/SecureAuthCorp/impacket) | Network protocol tools |
| [CrackMapExec](https://github.com/Porchetta-Industries/CrackMapExec) | Post-exploitation tool |
| [Evil-WinRM](https://github.com/Hackplayers/evil-winrm) | WinRM shell |
| [Responder](https://github.com/lgandx/Responder) | LLMNR/NBT-NS poisoner |
| [PowerView](https://github.com/PowerShellMafia/PowerSploit/tree/master/Recon) | AD reconnaissance |

---

## 📱 Mobile Security

### Android

| Tool | Description |
|------|-------------|
| [jadx](https://github.com/skylot/jadx) | APK decompiler |
| [Apktool](https://ibotpeaches.github.io/Apktool/) | APK reverse engineering |
| [Frida](https://frida.re/) | Dynamic instrumentation |
| [Objection](https://github.com/sensepost/objection) | Runtime mobile exploration |
| [MobSF](https://github.com/MobSF/Mobile-Security-Framework-MobSF) | Automated analysis |
| [Drozer](https://github.com/mwrlabs/drozer) | Android security assessment |

### iOS

| Tool | Description |
|------|-------------|
| [Frida](https://frida.re/) | Dynamic instrumentation |
| [Objection](https://github.com/sensepost/objection) | Runtime mobile exploration |
| [ipatool](https://github.com/majd/ipatool) | iOS app downloading |
| [Hopper](https://www.hopperapp.com/) | Disassembler (macOS) |

---

## ☁️ Cloud Security

### AWS

| Tool | Description |
|------|-------------|
| [Prowler](https://github.com/prowler-cloud/prowler) | AWS security assessment |
| [ScoutSuite](https://github.com/nccgroup/ScoutSuite) | Multi-cloud security auditing |
| [Pacu](https://github.com/RhinoSecurityLabs/pacu) | AWS exploitation framework |
| [CloudGoat](https://github.com/RhinoSecurityLabs/cloudgoat) | Vulnerable AWS deployment |

### Multi-Cloud

| Tool | Description |
|------|-------------|
| [Steampipe](https://steampipe.io/) | Query cloud APIs with SQL |
| [Checkov](https://www.checkov.io/) | IaC security scanner |
| [tfsec](https://github.com/aquasecurity/tfsec) | Terraform security scanner |
| [Trivy](https://github.com/aquasecurity/trivy) | Container/IaC vulnerability scanner |

---

## 🔬 Reverse Engineering & Malware Analysis

### Disassemblers/Decompilers

| Tool | Description | Cost |
|------|-------------|------|
| [Ghidra](https://ghidra-sre.org/) | NSA reverse engineering tool | Free |
| [IDA Pro](https://hex-rays.com/ida-pro/) | Industry standard disassembler | Expensive |
| [Binary Ninja](https://binary.ninja/) | Modern reverse engineering | Paid |
| [Cutter](https://cutter.re/) | Radare2 GUI | Free |

### Debuggers

| Tool | Platform |
|------|----------|
| [x64dbg](https://x64dbg.com/) | Windows |
| [WinDbg](https://docs.microsoft.com/en-us/windows-hardware/drivers/debugger/) | Windows |
| [GDB](https://www.gnu.org/software/gdb/) | Linux |
| [LLDB](https://lldb.llvm.org/) | macOS/Linux |

### Malware Analysis

| Tool | Description |
|------|-------------|
| [YARA](https://virustotal.github.io/yara/) | Pattern matching for malware |
| [PEStudio](https://www.winitor.com/) | PE file analysis |
| [PE-bear](https://github.com/hasherezade/pe-bear-releases) | PE file viewer |
| [VirusTotal](https://www.virustotal.com/) | Multi-AV scanning |
| [Any.run](https://any.run/) | Interactive malware sandbox |
| [Hybrid Analysis](https://www.hybrid-analysis.com/) | Free malware analysis |

---

## 🛡️ Defensive & Blue Team

### SIEM & Log Analysis

| Tool | Description | Cost |
|------|-------------|------|
| [Splunk](https://www.splunk.com/) | Enterprise SIEM | Paid (limited free) |
| [Elastic Security](https://www.elastic.co/security) | Open source SIEM | Free/Paid |
| [Wazuh](https://wazuh.com/) | Open source security monitoring | Free |
| [Graylog](https://www.graylog.org/) | Log management | Free/Paid |

### IDS/IPS

| Tool | Description |
|------|-------------|
| [Suricata](https://suricata.io/) | Network threat detection |
| [Snort](https://www.snort.org/) | Classic network IDS |
| [Zeek](https://zeek.org/) | Network analysis framework |

### EDR/Endpoint

| Tool | Description |
|------|-------------|
| [Velociraptor](https://docs.velociraptor.app/) | Endpoint visibility/response |
| [osquery](https://osquery.io/) | Endpoint SQL queries |
| [OSSEC](https://www.ossec.net/) | Host intrusion detection |
| [Wazuh Agent](https://wazuh.com/) | Endpoint agent |

---

## 📚 Reference Resources

### Online References

| Resource | Description |
|----------|-------------|
| [HackTricks](https://book.hacktricks.xyz/) | Pentesting methodology wiki |
| [GTFOBins](https://gtfobins.github.io/) | Unix binary exploitation |
| [LOLBAS](https://lolbas-project.github.io/) | Windows binary exploitation |
| [PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings) | Payload reference |
| [RevShells](https://www.revshells.com/) | Reverse shell generator |
| [CyberChef](https://gchq.github.io/CyberChef/) | Data transformation tool |
| [ExplainShell](https://explainshell.com/) | Shell command explainer |

### Vulnerable Practice Environments

| Resource | Description |
|----------|-------------|
| [TryHackMe](https://tryhackme.com/) | Guided learning rooms |
| [HackTheBox](https://www.hackthebox.com/) | Realistic machines |
| [PentesterLab](https://pentesterlab.com/) | Web security exercises |
| [VulnHub](https://www.vulnhub.com/) | Downloadable vulnerable VMs |
| [PortSwigger Labs](https://portswigger.net/web-security/all-labs) | Web security labs |
| [DVWA](https://github.com/digininja/DVWA) | Damn Vulnerable Web App |
| [Metasploitable](https://sourceforge.net/projects/metasploitable/) | Vulnerable Linux VM |
| [DVCP](https://github.com/m6a-UdS/dvca) | Damn Vulnerable Cloud App |

[← Back to Main README](../README.md)

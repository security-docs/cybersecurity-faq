<p align="center">
  <h1 align="center">🛡️ Cybersecurity FAQ & Knowledge Base</h1>
  <p align="center">
    <b>A comprehensive, community-driven resource for cybersecurity professionals and aspiring practitioners</b>
  </p>
  <p align="center">
    <a href="#-getting-started">Getting Started</a> •
    <a href="#-career-paths--domains">Careers</a> •
    <a href="#-foundational-skills">Fundamentals</a> •
    <a href="#-security-domains">Domains</a> •
    <a href="#-certifications--education">Certifications</a> •
    <a href="#%EF%B8%8F-tools--lab-setup">Tools</a> •
    <a href="#-resources">Resources</a>
  </p>
  <p align="center">
    <img src="https://img.shields.io/badge/contributions-welcome-brightgreen.svg?style=flat" alt="Contributions Welcome">
    <img src="https://img.shields.io/github/license/ismailtasdelen/cybersecurity-faq" alt="License">
    <img src="https://img.shields.io/badge/PRs-welcome-blue.svg" alt="PRs Welcome">
  </p>
</p>

---

Whether you're just starting your journey into cybersecurity or looking to specialize in a new domain, this knowledge base provides practical answers to common questions, curated learning paths, and vetted resources to accelerate your growth.

---

## 📋 Table of Contents

- [🚀 Getting Started](#-getting-started)
- [🎯 Career Paths & Domains](#-career-paths--domains)
- [📚 Foundational Skills](#-foundational-skills)
- [🔐 Security Domains](#-security-domains)
- [🏆 Certifications & Education](#-certifications--education)
- [🛠️ Tools & Lab Setup](#%EF%B8%8F-tools--lab-setup)
- [🤖 AI, Automation & Future Trends](#-ai-automation--future-trends)
- [💼 Career Development](#-career-development)
- [📖 Curated Resources](#-curated-resources)
- [🤝 Contributing](#-contributing)

---

## 🚀 Getting Started

<details>
<summary><b>Where do I start with cybersecurity?</b></summary>

Start with the fundamentals before diving into security-specific topics:

1. **Learn Linux basics** - Most security tools run on Linux. Get comfortable with the command line.
2. **Understand networking** - TCP/IP, DNS, HTTP, and how data flows across networks.
3. **Pick up basic programming** - Python is the go-to language for security automation.
4. **Learn how systems work** - Operating systems, web applications, databases.

**Recommended first steps:**
- Complete the [TryHackMe Pre-Security Path](https://tryhackme.com/path/outline/presecurity) (free tier available)
- Watch [Professor Messer's Network+](https://www.professormesser.com/network-plus/n10-008/n10-008-video/n10-008-training-course/) for networking fundamentals
- Follow [Linux Journey](https://linuxjourney.com/) for Linux basics

**Key insight:** Security is about understanding how systems work and then learning how they can be broken. Build the foundation first.
</details>

<details>
<summary><b>What equipment/hardware do I need?</b></summary>

Good news: You don't need expensive equipment to start.

**Minimum requirements:**
- **CPU:** Intel i5/i7 or AMD Ryzen 5/7 (ideally not more than 2 generations old)
- **RAM:** 16GB minimum (8GB will struggle with VMs)
- **Storage:** 256GB+ SSD (NVMe preferred)
- **OS:** Windows (with WSL2), macOS, or native Linux all work

**Budget-friendly tip:** Consider:
- Refurbished business laptops (ThinkPad T-series, Dell Latitude)
- Cloud-based labs (TryHackMe, HackTheBox) reduce local hardware needs
- WSL2 on Windows eliminates dual-boot hassle

**For advanced work:**
- 32GB+ RAM for multiple VMs and memory analysis
- Apple Silicon (M1/M2/M3) offers excellent battery life and ARM virtualization
- Dedicated Wifi adapter for wireless testing (check chipset compatibility with Kali)

**Reality check:** Password cracking happens in the cloud now, not on your laptop. Don't overspend on GPU.
</details>

<details>
<summary><b>Am I too old/young to start?</b></summary>

**No.** Age is irrelevant in cybersecurity.

- Many successful professionals transitioned from other careers in their 30s, 40s, and beyond
- What matters: curiosity, persistence, and willingness to continuously learn
- The field values skills and demonstrated knowledge over age or traditional backgrounds

**The best time to start was yesterday. The second best time is now.**
</details>

<details>
<summary><b>How do I stay motivated during the learning journey?</b></summary>

1. **Set small, achievable goals** - "Finish one TryHackMe room this week" beats "become a hacker"
2. **Join communities** - Discord servers, local meetups, Twitter/X security community
3. **Document your progress** - Blog about what you learn, even as a beginner
4. **Participate in CTFs** - Capture The Flag competitions make learning fun and social
5. **Find a study buddy** - Accountability partners help maintain consistency

**Remember:** Everyone was a beginner once. The security community is generally welcoming to those who put in genuine effort.
</details>

[↑ Back to top](#-table-of-contents)

---

## 🎯 Career Paths & Domains

<details>
<summary><b>What are the main cybersecurity career paths?</b></summary>

### Offensive Security (Red Team)
- **Penetration Tester** - Authorized hacking to find vulnerabilities
- **Red Team Operator** - Simulating advanced threat actors
- **Bug Bounty Hunter** - Finding vulnerabilities for rewards
- **Exploit Developer** - Creating proof-of-concept exploits

### Defensive Security (Blue Team)
- **Security Analyst (SOC)** - Monitoring and responding to alerts
- **Incident Responder** - Investigating and containing breaches
- **Threat Hunter** - Proactively searching for hidden threats
- **Digital Forensics** - Investigating cybercrimes and breaches

### Engineering & Architecture
- **Security Engineer** - Building and maintaining security systems
- **Cloud Security Engineer** - Securing AWS, Azure, GCP environments
- **Application Security Engineer** - Securing software development
- **Security Architect** - Designing enterprise security strategies

### Governance, Risk & Compliance (GRC)
- **GRC Analyst** - Managing policies, risk assessments, audits
- **Security Auditor** - Evaluating security controls
- **Compliance Specialist** - Ensuring regulatory requirements are met

### Specialized Domains
- **Malware Analyst** - Reverse engineering malicious software
- **Cryptographer** - Designing and analyzing cryptographic systems
- **IoT/OT Security** - Securing industrial and embedded systems
</details>

<details>
<summary><b>Which path should I choose based on my background?</b></summary>

| Your Background | Recommended Paths |
|-----------------|-------------------|
| **Programming/Development** | Application Security, Bug Bounty, Security Research |
| **System Administration** | Security Engineering, Cloud Security, SOC Analyst |
| **Network Engineering** | Network Security, Penetration Testing, Incident Response |
| **IT Support/Help Desk** | SOC Analyst, Security Analyst, GRC |
| **No tech experience** | Start with fundamentals → SOC Analyst or GRC |
| **Law/Business** | GRC, Risk Management, Security Compliance |

**Pro tip:** Don't stress too much about choosing the "right" path initially. Skills transfer between domains, and most security professionals work across multiple areas over their careers.
</details>

<details>
<summary><b>What does a typical workday look like?</b></summary>

**SOC Analyst:**
- Monitor SIEM dashboards for alerts
- Triage and investigate suspicious activity
- Escalate confirmed incidents
- Document findings and update playbooks

**Penetration Tester:**
- Plan and scope engagements with clients
- Execute testing methodology (recon, exploitation)
- Write detailed technical reports
- Present findings to technical and executive audiences

**Security Engineer:**
- Deploy and configure security tools
- Respond to security tool alerts
- Automate security processes
- Collaborate with Dev/Ops on secure architecture
</details>

<details>
<summary><b>What are realistic salary expectations?</b></summary>

Salaries vary significantly by location, experience, and specialization. US-centric ranges (2024-2025):

| Role | Entry-Level | Mid-Level | Senior |
|------|-------------|-----------|--------|
| SOC Analyst | $60-80K | $80-100K | $100-130K |
| Penetration Tester | $70-90K | $100-140K | $150-200K+ |
| Security Engineer | $90-120K | $130-170K | $180-250K+ |
| GRC Analyst | $60-80K | $90-120K | $130-160K |
| CISO | - | - | $200-400K+ |

**Factors that increase earning potential:**
- OSCP, OSCE, OSWE for offensive roles
- Cloud certifications (AWS, Azure) + security expertise
- Bug bounty track record
- Contributing to security tools/research
- Remote work for US/EU companies from lower cost-of-living areas
</details>

[↑ Back to top](#-table-of-contents)

---

## 📚 Foundational Skills

### 🐧 Linux Fundamentals

Linux is the backbone of cybersecurity. Most security tools, servers, and target systems run Linux.

**Learning Resources:**
| Resource | Type | Level | Notes |
|----------|------|-------|-------|
| [Linux Journey](https://linuxjourney.com/) | Interactive | Beginner | Excellent starting point |
| [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/) | Wargame | Beginner | Learn by doing |
| [Linux Fundamentals - TryHackMe](https://tryhackme.com/module/linux-fundamentals) | Course | Beginner | Structured learning path |
| [CMD Challenge](https://cmdchallenge.com/) | Interactive | All levels | Command line practice |
| [The Linux Command Line (Book)](https://linuxcommand.org/tlcl.php) | Book | Beginner-Intermediate | Free, comprehensive |

**Key skills to develop:**
- File system navigation and permissions
- Text processing (grep, sed, awk)
- Process management
- Bash scripting basics
- Package management (apt, yum)
- Service management (systemd)

---

### 🌐 Networking Essentials

You cannot secure what you don't understand. Networking knowledge is non-negotiable.

**Learning Resources:**
| Resource | Type | Level | Notes |
|----------|------|-------|-------|
| [Professor Messer's Network+](https://www.professormesser.com/network-plus/n10-008/n10-008-video/n10-008-training-course/) | Video | Beginner | Free, comprehensive |
| [Practical Networking](https://www.practicalnetworking.net/) | Website | All levels | Excellent visual explanations |
| [NetworkChuck](https://www.youtube.com/@NetworkChuck) | YouTube | Beginner | Entertaining, practical |
| [Cisco Networking Academy](https://www.netacad.com/) | Course | All levels | Industry standard |

**Core concepts to master:**
- OSI and TCP/IP models
- IP addressing and subnetting
- Common protocols (TCP, UDP, ICMP, DNS, HTTP/S, SSH)
- Firewalls, NAT, VPNs
- Wireshark packet analysis

---

### 🐍 Programming for Security

Python is the lingua franca of security automation. Learn it well.

**Learning Resources:**
| Resource | Type | Level | Notes |
|----------|------|-------|-------|
| [CS50's Python](https://cs50.harvard.edu/python/) | Course | Beginner | Harvard's free course |
| [Automate the Boring Stuff](https://automatetheboringstuff.com/) | Book | Beginner | Free online, practical |
| [30 Days of Python](https://github.com/Asabeneh/30-Days-Of-Python) | GitHub | Beginner | Structured daily learning |
| [Black Hat Python](https://nostarch.com/black-hat-python2E) | Book | Intermediate | Security-focused Python |
| [Real Python](https://realpython.com/) | Website | All levels | Quality tutorials |

**Also consider learning:**
- **Bash scripting** - Automation on Linux
- **JavaScript** - Understanding web applications
- **SQL** - Database interactions and injection attacks
- **Go/Rust** - Modern security tooling languages

---

### 🕸️ Web Technologies

Most applications are web-based. Understanding the web stack is crucial.

**Core concepts:**
- HTTP methods, headers, cookies, sessions
- HTML, CSS, JavaScript basics
- REST APIs and authentication (OAuth, JWT)
- Databases (SQL basics, NoSQL concepts)
- Web servers (Nginx, Apache)
- Proxies and load balancers

**Resources:**
- [MDN Web Docs](https://developer.mozilla.org/) - Comprehensive reference
- [PortSwigger Web Security Academy](https://portswigger.net/web-security) - Free, excellent
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

[↑ Back to top](#-table-of-contents)

---

## 🔐 Security Domains

### Web Application Security

The most common entry point for attackers and bug hunters alike.

**Core Knowledge:**
- [OWASP Top 10](https://owasp.org/www-project-top-ten/) - Essential vulnerability categories
- [PortSwigger Web Security Academy](https://portswigger.net/web-security) - The gold standard for free training
- [OWASP Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) - Methodology reference

**Practice Platforms:**
| Platform | Cost | Notes |
|----------|------|-------|
| [PortSwigger Labs](https://portswigger.net/web-security/all-labs) | Free | Comprehensive, high quality |
| [TryHackMe OWASP Rooms](https://tryhackme.com/paths) | Free/Paid | Guided learning |
| [HackTheBox Web Challenges](https://www.hackthebox.com/) | Free/Paid | Realistic scenarios |
| [OWASP WebGoat](https://owasp.org/www-project-webgoat/) | Free | Self-hosted vulnerable app |
| [Damn Vulnerable Web App](https://github.com/digininja/DVWA) | Free | Classic practice app |

**Bug Bounty Platforms:**
- [HackerOne](https://www.hackerone.com/)
- [Bugcrowd](https://www.bugcrowd.com/)
- [Intigriti](https://www.intigriti.com/)
- [YesWeHack](https://www.yeswehack.com/)

---

### Network Security & Penetration Testing

Understanding network-level attacks and defenses.

**Learning Path:**
1. Master networking fundamentals (see above)
2. Learn common attack techniques (MITM, ARP spoofing, DNS poisoning)
3. Practice with CTF platforms
4. Study for certifications (eJPT → OSCP)

**Practice Platforms:**
- [TryHackMe](https://tryhackme.com/) - Guided rooms, excellent for beginners
- [HackTheBox](https://www.hackthebox.com/) - More challenging, realistic machines
- [PentesterLab](https://pentesterlab.com/) - Web and network exercises
- [VulnHub](https://www.vulnhub.com/) - Downloadable vulnerable VMs

**Essential Tools:**
- Nmap, Masscan (scanning)
- Wireshark (packet analysis)
- Burp Suite (web proxying)
- Metasploit (exploitation framework)
- Netcat, Chisel (pivoting)

---

### Cloud Security

Cloud is the present and future. Every organization is migrating.

**Key Concepts:**
- Shared responsibility model
- Identity and Access Management (IAM)
- Network security in cloud (VPCs, Security Groups)
- Serverless security considerations
- Container and Kubernetes security

**Learning Resources:**
| Provider | Free Training | Certification |
|----------|---------------|---------------|
| AWS | [AWS Skill Builder](https://skillbuilder.aws/) | AWS Security Specialty |
| Azure | [Microsoft Learn](https://learn.microsoft.com/en-us/training/) | AZ-500: Azure Security |
| GCP | [Google Cloud Skills Boost](https://www.cloudskillsboost.google/) | Professional Cloud Security |

**Specialized Resources:**
- [CloudGoat](https://github.com/RhinoSecurityLabs/cloudgoat) - Vulnerable AWS deployment
- [Awesome Cloud Security](https://github.com/4ndersonLin/awesome-cloud-security)
- [HackTricks Cloud](https://cloud.hacktricks.xyz/)

---

### Mobile Security

Securing iOS and Android applications.

**Learning Resources:**
- [OWASP Mobile Security Testing Guide](https://mas.owasp.org/)
- [MOBISEC Course](https://mobisec.reyammer.io/)
- [Android App Hacking - HackTheBox](https://www.hackthebox.com/)

**Tools:**
- Frida (dynamic instrumentation)
- jadx (Android decompilation)
- MobSF (automated analysis)
- Objection (runtime exploration)

---

### Malware Analysis & Reverse Engineering

For those who want to understand how malware works.

**Prerequisites:** Strong programming knowledge, assembly basics, OS internals

**Learning Path:**
1. [Malware Unicorn's Workshops](https://malwareunicorn.org/)
2. [Practical Malware Analysis (Book)](https://nostarch.com/malware)
3. [SANS FOR610 Course](https://www.sans.org/cyber-security-courses/reverse-engineering-malware-malware-analysis-tools-techniques/)

**Tools:**
- IDA Pro / Ghidra (disassemblers)
- x64dbg / OllyDbg (debuggers)
- PEStudio, PE-bear (static analysis)
- Cuckoo Sandbox (dynamic analysis)

---

### Digital Forensics & Incident Response (DFIR)

Investigating breaches and building the story of what happened.

**Resources:**
- [DFIR Diva](https://dfirdiva.com/)
- [13Cubed YouTube](https://www.youtube.com/@13Cubed)
- [SANS DFIR Resources](https://www.sans.org/digital-forensics-incident-response/)
- [Awesome Incident Response](https://github.com/meirwah/awesome-incident-response)

**Tools:**
- Autopsy / Sleuth Kit
- Volatility (memory forensics)
- Velociraptor (endpoint visibility)
- KAPE (artifact collection)

---

### Governance, Risk & Compliance (GRC)

Security policy, risk management, and regulatory compliance.

**Key Frameworks:**
- NIST Cybersecurity Framework
- ISO 27001/27002
- SOC 2
- PCI-DSS, HIPAA, GDPR (industry-specific)

**Career Path:** Often a good entry point for those from non-technical backgrounds or those who prefer strategic over hands-on technical work.

[↑ Back to top](#-table-of-contents)

---

## 🏆 Certifications & Education

<details>
<summary><b>Do I need a degree in cybersecurity?</b></summary>

**Short answer:** It depends on your goals.

**Degree benefits:**
- Required for some government/defense positions
- Helps with visa sponsorship for international roles
- Provides foundational knowledge and analytical thinking
- Networking opportunities

**Alternative paths:**
- Many successful professionals are self-taught or transitioned from other fields
- Certifications + portfolio + demonstrated skills can substitute
- Some companies explicitly don't require degrees

**Recommendation:** If you're young and can afford it (time/money), a CS or related degree provides strong fundamentals. If transitioning careers, focus on certifications and practical skills.
</details>

<details>
<summary><b>Which certifications should I pursue?</b></summary>

### Entry Level
| Certification | Focus | Cost | Notes |
|---------------|-------|------|-------|
| CompTIA Security+ | General security | ~$400 | Industry standard entry cert |
| eJPT (eLearnSecurity) | Practical pentesting | ~$250 | Hands-on, beginner-friendly |
| CC (ISC²) | General security | Free exam | Good for absolute beginners |
| Google Cybersecurity Certificate | General | ~$49/mo | Career starter, recognized |

### Intermediate
| Certification | Focus | Cost | Notes |
|---------------|-------|------|-------|
| **OSCP** | Offensive security | ~$1,600 | Industry gold standard for pentesting |
| CySA+ | Blue team/SOC | ~$400 | Defensive focus |
| AWS/Azure Security | Cloud security | ~$300 | Essential for cloud roles |
| GPEN/GWAPT | Pentesting | ~$2,500+ | SANS courses, expensive but thorough |

### Advanced
| Certification | Focus | Cost | Notes |
|---------------|-------|------|-------|
| OSWE/OSEP/OSED | Advanced offensive | ~$1,600+ | Specialized OffSec certs |
| CISSP | Management/Architecture | ~$750 | 5 years experience required |
| CISM | Security management | ~$760 | Management focused |

**Priority recommendation:** Security+ → OSCP (offensive) or CySA+ (defensive) → specialized certs based on your path
</details>

<details>
<summary><b>Free vs Paid learning: what's the best approach?</b></summary>

**Free resources can take you far:**
- Most fundamentals can be learned for free
- YouTube, blogs, documentation are excellent
- TryHackMe free tier, PortSwigger Academy, OWASP resources

**When to pay:**
- Structured learning paths save time
- Certification exam fees (unavoidable)
- Specialized training for advanced topics
- Time is money: paid courses often more efficient

**Best approach:** Start free, validate interest and aptitude, then invest strategically in certifications that unlock career opportunities.
</details>

[↑ Back to top](#-table-of-contents)

---

## 🛠️ Tools & Lab Setup

<details>
<summary><b>How do I set up a home lab?</b></summary>

### Option 1: Local Virtualization (Recommended Starting Point)
1. Install [VirtualBox](https://www.virtualbox.org/) (free) or VMware Workstation
2. Download [Kali Linux](https://www.kali.org/get-kali/) or [Parrot OS](https://www.parrotsec.org/)
3. Set up vulnerable practice VMs

**Recommended vulnerable VMs:**
- [Metasploitable 2/3](https://sourceforge.net/projects/metasploitable/)
- [DVWA](https://github.com/digininja/DVWA)
- [VulnHub machines](https://www.vulnhub.com/)
- [DVCP (Damn Vulnerable Cloud Application)](https://github.com/m6a-UdS/dvca)

### Option 2: Cloud-Based Labs
- TryHackMe / HackTheBox - Managed VPN-connected labs
- AWS/Azure/GCP free tier - Cloud security practice
- DigitalOcean/Linode - Cheap VPS for custom labs

### Option 3: WSL2 (Windows Users)
- Run Kali Linux directly in Windows
- Lower resource overhead than full VMs
- Good for learning, limited for certain exercises
</details>

<details>
<summary><b>What tools should I learn first?</b></summary>

### Essential Tools by Category

**Reconnaissance:**
- Nmap (port scanning)
- Amass, Subfinder (subdomain enumeration)
- theHarvester (OSINT)

**Web Testing:**
- Burp Suite (web proxy - community edition is free)
- OWASP ZAP (open source alternative)
- ffuf, gobuster (directory brute forcing)
- SQLMap (SQL injection automation)

**Exploitation:**
- Metasploit Framework
- Netcat / Socat
- Chisel, Ligolo (tunneling)

**Post-Exploitation:**
- BloodHound (Active Directory)
- Mimikatz (credential extraction)
- LinPEAS, WinPEAS (privilege escalation enumeration)

**Defensive:**
- Wireshark (packet analysis)
- Suricata, Snort (IDS/IPS)
- Splunk, ELK Stack (SIEM)
</details>

<details>
<summary><b>Kali vs Parrot vs other distros?</b></summary>

**Kali Linux:**
- Industry standard, largest community
- Best documentation and support
- Pre-installed with extensive toolset

**Parrot OS:**
- Lighter weight, better as daily driver
- Privacy-focused features
- Similar toolset to Kali

**Bottom line:** Both are excellent. Pick one and learn it well. The distro matters far less than your skills.

**Alternative:** Use your preferred Linux distro and install tools as needed. Many professionals use Ubuntu or Arch-based systems.
</details>

[↑ Back to top](#-table-of-contents)

---

## 🤖 AI, Automation & Future Trends

<details>
<summary><b>Will AI replace cybersecurity professionals?</b></summary>

**No, but it will transform the field.**

**What AI is good at:**
- Analyzing large volumes of logs and data
- Pattern recognition and anomaly detection
- Automating repetitive analysis tasks
- Accelerating code review and vulnerability scanning

**What AI struggles with:**
- Novel attack techniques and creative thinking
- Understanding business context and risk decisions
- Complex multi-step reasoning
- Adversarial situations (attackers adapt to AI defenses)

**Reality check:** AI raises the floor (everyone becomes more capable) but doesn't raise the ceiling much. The professionals who understand both security AND how to leverage AI tools will thrive.

**Action items:**
- Learn to use AI tools (ChatGPT, Claude, Copilot) effectively
- Understand AI limitations and hallucinations
- Focus on skills AI can't easily replicate: architecture, threat modeling, creative problem-solving
</details>

<details>
<summary><b>How can I use AI tools effectively in security work?</b></summary>

**Useful applications:**
- Explaining unfamiliar code or concepts
- Generating regex patterns and scripts
- First-pass analysis of configurations
- Writing report sections and documentation
- Learning new topics with interactive Q&A

**Cautions:**
- Never paste sensitive data into public AI tools
- Always verify AI-generated code/claims
- AI can confidently give wrong answers
- Use AI as an assistant, not an oracle
</details>

<details>
<summary><b>What emerging trends should I watch?</b></summary>

**Growing areas:**
- **Cloud Security** - Everyone is moving to cloud
- **Container/Kubernetes Security** - Modern deployment patterns
- **AI/ML Security** - Securing AI systems, adversarial ML
- **Zero Trust Architecture** - Beyond perimeter security
- **Supply Chain Security** - Software composition analysis
- **OT/ICS Security** - Critical infrastructure protection

**Declining focus:**
- Traditional perimeter security (firewalls alone)
- On-premise-only infrastructure
- Manual, un-automated security processes
</details>

[↑ Back to top](#-table-of-contents)

---

## 💼 Career Development

<details>
<summary><b>How do I build a portfolio as a beginner?</b></summary>

**GitHub Profile:**
- Contribute to open source security projects
- Build and share your own tools (even simple ones)
- Document CTF solutions and learning projects
- Keep your profile active (green contribution graph)

**Blog/Write-ups:**
- Document CTF solutions
- Write tutorials on topics you've learned
- Share tool comparisons and reviews
- Explain complex topics in simple terms

**Practical Demonstrations:**
- HackTheBox/TryHackMe completed rooms
- Bug bounty findings (even duplicates show effort)
- Certifications and course completions
- Conference talks or community presentations
</details>

<details>
<summary><b>How do I network in the security community?</b></summary>

**Online:**
- Twitter/X security community (#infosec, #bugbounty)
- Discord servers (TryHackMe, HackTheBox, Nahamsec)
- Reddit (r/netsec, r/AskNetsec, r/cybersecurity)
- LinkedIn (follow and engage with security professionals)

**In-Person:**
- Local security meetups (BSides, OWASP chapters, DEF CON groups)
- Conferences (start with regional/free ones)
- CTF teams

**Key principle:** Provide value first. Help others, share knowledge, ask thoughtful questions.
</details>

<details>
<summary><b>Resume tips for security roles?</b></summary>

- **Lead with relevant certifications** (Security+, OSCP matter)
- **Highlight hands-on experience** (labs, CTFs, projects)
- **Quantify achievements** ("Found X vulnerabilities," "Reduced response time by Y%")
- **Include GitHub, blog, HTB profile** links
- **Tailor to job description** using keywords from posting
- **Keep it concise** (1-2 pages max)
</details>

<details>
<summary><b>How do I prepare for security interviews?</b></summary>

**Technical preparation:**
- Practice explaining concepts out loud
- Hands-on labs and CTFs for practical skills
- Review common vulnerability types and how to exploit/defend
- Be ready for live technical assessments

**Behavioral preparation:**
- STAR method for experience questions
- Prepare stories about problem-solving and learning from mistakes
- Know the company's security posture and recent news

**Common topics:**
- OWASP Top 10 vulnerabilities
- Network protocols and attacks
- Incident response scenarios
- "Walk me through how you would..." exercises
</details>

<details>
<summary><b>How do I find remote or international opportunities?</b></summary>

**Prerequisites:**
- Strong English communication (written and verbal)
- Self-discipline and time management
- Reliable internet and workspace
- Certifications that translate internationally (OSCP, AWS, etc.)

**Job boards for remote security roles:**
- [LinkedIn Remote Jobs](https://www.linkedin.com/jobs/)
- [We Work Remotely](https://weworkremotely.com/)
- [FlexJobs](https://www.flexjobs.com/)
- [RemoteOK](https://remoteok.com/)

**Bug bounty as remote work:**
- Platforms like HackerOne, Bugcrowd enable global participation
- Build reputation and consistent earnings
- Location independent
</details>

[↑ Back to top](#-table-of-contents)

---

## 📖 Curated Resources

### 📺 YouTube Channels

| Channel | Focus | Best For |
|---------|-------|----------|
| [John Hammond](https://www.youtube.com/@_JohnHammond) | CTFs, Malware | Beginners, CTF players |
| [LiveOverflow](https://www.youtube.com/@LiveOverflow) | Binary exploitation, CTFs | Intermediate+ |
| [NetworkChuck](https://www.youtube.com/@NetworkChuck) | Networking, basics | Beginners |
| [IppSec](https://www.youtube.com/@ippsec) | HackTheBox walkthroughs | HTB players |
| [David Bombal](https://www.youtube.com/@davidbombal) | Networking, interviews | Career advice |
| [The Cyber Mentor](https://www.youtube.com/@TCMSecurityAcademy) | Practical hacking | Pentest beginners |
| [13Cubed](https://www.youtube.com/@13Cubed) | DFIR | Forensics learners |
| [PwnFunction](https://www.youtube.com/@PwnFunction) | Web security | Visual learners |

### 📚 Books

**Beginner:**
- *The Web Application Hacker's Handbook* - Stuttard & Pinto
- *Hacking: The Art of Exploitation* - Jon Erickson
- *The Linux Command Line* - William Shotts (free online)

**Intermediate:**
- *Black Hat Python* - Justin Seitz
- *Practical Malware Analysis* - Sikorski & Honig
- *Red Team Field Manual* - Ben Clark

**Advanced:**
- *The Shellcoder's Handbook* - Anley et al.
- *Windows Internals* - Russinovich et al.
- *Applied Cryptography* - Bruce Schneier

### 🎧 Podcasts

- [Darknet Diaries](https://darknetdiaries.com/) - True cybercrime stories
- [Security Now](https://twit.tv/shows/security-now) - Weekly security news
- [Risky Business](https://risky.biz/) - Industry news and analysis
- [Malicious Life](https://malicious.life/) - Cybersecurity history

### 🐙 GitHub Repositories

| Repository | Description |
|------------|-------------|
| [Awesome Hacking](https://github.com/carpedm20/awesome-hacking) | Curated hacking resources |
| [SecLists](https://github.com/danielmiessler/SecLists) | Wordlists for fuzzing |
| [PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings) | Payload reference |
| [HackTricks](https://book.hacktricks.xyz/) | Pentesting methodology |
| [GTFOBins](https://gtfobins.github.io/) | Unix binary exploitation |
| [LOLBAS](https://lolbas-project.github.io/) | Windows binary exploitation |
| [Personal Security Checklist](https://github.com/Lissy93/personal-security-checklist) | Personal security guide |
| [Awesome Cloud Security](https://github.com/4ndersonLin/awesome-cloud-security) | Cloud security resources |

### 📝 Cheat Sheets

- [Pentest Cheatsheets](https://github.com/Tib3rius/Pentest-Cheatsheets)
- [Reverse Shell Generator](https://www.revshells.com/)
- [CyberChef](https://gchq.github.io/CyberChef/) - Data transformation
- [ExplainShell](https://explainshell.com/) - Command explanation

### 🎬 Movies & TV (Motivation!)

- **Mr. Robot** (Series) - Realistic hacking portrayal
- **The Matrix** - Iconic, inspirational
- **Snowden** - Real-world impact of security
- **Who Am I** (Kein System ist sicher) - German hacker thriller
- **The Imitation Game** - Cryptography origins
- **Zero Days** (Documentary) - Stuxnet story

---

## 📁 Documentation

In-depth guides are available in the [`docs/`](docs/) directory:

| Guide | Description |
|-------|-------------|
| [🎯 Career Roadmaps](docs/career-roadmaps.md) | Detailed paths for SOC, Pentester, Cloud Security, GRC |
| [🏆 Certification Guide](docs/certification-guide.md) | Cost, difficulty, study resources for major certs |
| [🛠️ Tools & Resources](docs/tools-resources.md) | Comprehensive categorized tool reference (100+ tools) |
| [💻 Lab Setup Guide](docs/lab-setup-guide.md) | VM, cloud, and Active Directory lab configuration |
| [🎤 Interview Preparation](docs/interview-prep.md) | Technical and behavioral interview guide |
| [🚩 CTF Guide](docs/ctf-guide.md) | Getting started with CTF competitions |

[↑ Back to top](#-table-of-contents)

---

## 🤝 Contributing

This is a community-driven resource. Contributions are welcome!

**How to contribute:**
1. Fork this repository
2. Create a branch for your changes
3. Submit a pull request with a clear description

**Contribution ideas:**
- Add missing resources or tools
- Fix broken links
- Improve explanations
- Translate sections (create language-specific files)
- Share your learning path or experience

**Guidelines:**
- Keep content actionable and practical
- Cite sources where applicable
- Maintain consistent formatting
- Test all links before submitting

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

<p align="center">
  <b>Happy Hacking! 🔐</b>
  <br><br>
  <i>The best way to learn security is by doing. Pick a path and start today.</i>
</p>

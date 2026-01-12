# Cybersecurity Interview Preparation Guide

A comprehensive guide to preparing for cybersecurity job interviews at all levels.

---

## 📋 Interview Structure Overview

Most cybersecurity interviews follow this pattern:

| Round | Focus | Duration |
|-------|-------|----------|
| Phone Screen | Basic fit, experience overview | 30 min |
| Technical Screen | Core knowledge, problem solving | 45-60 min |
| Technical Deep Dive | Hands-on or whiteboard exercises | 1-2 hours |
| Behavioral | Culture fit, soft skills | 45-60 min |
| Final/Panel | Leadership, cross-team fit | 1-2 hours |

---

## 🎯 Technical Knowledge Areas

### Core Concepts (All Roles)

<details>
<summary><b>Networking Fundamentals</b></summary>

**Common Questions:**
- Explain the TCP three-way handshake
- What happens when you type a URL in a browser?
- Difference between TCP and UDP
- How does DNS work?
- What is NAT and why is it used?
- Explain the OSI model layers

**Preparation:**
- Draw network diagrams from memory
- Explain packet flow for common protocols
- Understand subnetting without a calculator
</details>

<details>
<summary><b>Security Fundamentals</b></summary>

**Common Questions:**
- Explain CIA triad with examples
- What is defense in depth?
- Difference between authentication and authorization
- What is the principle of least privilege?
- Explain symmetric vs asymmetric encryption
- What is hashing? When would you use it?

**Preparation:**
- Know the OWASP Top 10 with examples
- Understand common attack vectors
- Be able to explain security controls
</details>

<details>
<summary><b>Operating Systems</b></summary>

**Common Questions:**
- How do Linux file permissions work?
- What is a process vs a thread?
- Explain Windows authentication mechanisms
- What is a registry and why does it matter for security?
- How would you investigate a suspicious process?

**Preparation:**
- Practice common commands on both Windows and Linux
- Understand privilege escalation concepts
- Know log locations and their purposes
</details>

---

## 🔴 Offensive Security Interview Topics

### Penetration Testing

**Methodology Questions:**
- Walk me through your penetration testing methodology
- How do you scope an engagement?
- What do you do when you find a critical vulnerability mid-test?
- How do you prioritize findings in a report?

**Technical Questions:**
- How would you enumerate a Windows domain?
- Explain different types of SQL injection
- What is pass-the-hash?
- How do you escalate privileges on Linux/Windows?
- What tools do you use for web application testing?

**Scenario Questions:**
- You have a shell on a web server. What next?
- How would you pivot from a DMZ to internal network?
- You found SQLi but can't get a shell. What do you try?

### Hands-On Challenges

**Prepare for:**
- Live CTF-style challenges
- Code review for vulnerabilities
- Explaining your thought process while hacking
- Writing findings on the spot

---

## 🔵 Defensive Security Interview Topics

### SOC Analyst

**Alert Triage:**
- How do you prioritize alerts?
- Walk through investigating a phishing alert
- What would you look for in suspected malware execution?
- How do you reduce false positives?

**Tools & Analysis:**
- Write a SIEM query to find X
- Explain how you'd use packet capture for investigation
- What indicators would you collect from an alert?

### Incident Response

**Process Questions:**
- Walk through an IR engagement lifecycle
- How do you contain a ransomware outbreak?
- What artifacts would you collect from a compromised Windows host?
- How do you determine scope of a breach?

**Technical Questions:**
- What is memory forensics used for?
- How do you analyze a malicious document?
- What logs are most valuable for investigation?

---

## 💼 Behavioral Interview Preparation

### STAR Method

Structure answers using:
- **Situation:** Context and background
- **Task:** Your responsibility
- **Action:** What YOU did (be specific)
- **Result:** Outcome and lessons learned

### Common Behavioral Questions

**Teamwork:**
- Tell me about a time you disagreed with a colleague
- Describe a successful collaboration
- How do you handle working with non-technical stakeholders?

**Problem Solving:**
- Describe a difficult technical problem you solved
- Tell me about a time you had to learn something quickly
- How do you handle ambiguity?

**Challenges:**
- Tell me about a project that failed
- Describe a time you made a mistake
- How do you handle pressure and tight deadlines?

**Security Specific:**
- Why security? What draws you to this field?
- How do you stay current with security trends?
- Describe a security incident you handled

---

## 📝 Questions to Ask Interviewers

### About the Role
- What does a typical day/week look like?
- What are the biggest challenges the team faces?
- How is success measured in this role?
- What tools and technologies does the team use?

### About the Team
- How is the security team structured?
- How does security interact with engineering/IT?
- What's the on-call rotation like?

### About Growth
- What learning and development opportunities exist?
- How do you support certifications?
- What does career progression look like?

### Red Flags to Watch For
- ⚠️ "We're looking for a rockstar who can do it all"
- ⚠️ Vague answers about team size or structure
- ⚠️ No clear incident response process
- ⚠️ Security is "everyone's responsibility" (no dedicated team)

---

## 🎓 Preparation Checklist

### 1 Week Before
- [ ] Review job description, highlight key requirements
- [ ] Research company's security posture (news, breaches, products)
- [ ] Prepare STAR stories for common behavioral questions
- [ ] Review fundamentals for your target role
- [ ] Prepare questions to ask

### 1 Day Before
- [ ] Review your resume - be ready to discuss everything on it
- [ ] Test video/audio if remote
- [ ] Prepare clean workspace
- [ ] Get good sleep

### Day Of
- [ ] Arrive/log in 5-10 minutes early
- [ ] Have notepad ready for notes
- [ ] Have water nearby
- [ ] Silence notifications

---

## 🔗 Practice Resources

| Resource | Type | Focus |
|----------|------|-------|
| [TryHackMe](https://tryhackme.com) | Hands-on | Technical skills |
| [HackTheBox](https://www.hackthebox.com) | Hands-on | Practical challenges |
| [Pramp](https://www.pramp.com) | Mock interviews | Practice with peers |
| [Glassdoor](https://www.glassdoor.com) | Research | Company reviews, questions |

---

## 💡 Final Tips

1. **Think out loud** - Interviewers want to see your thought process
2. **It's okay to say "I don't know"** - Follow with how you'd find out
3. **Ask clarifying questions** - Shows thoroughness
4. **Be honest about experience** - Don't overstate skills
5. **Show enthusiasm** - Passion for security matters
6. **Follow up** - Send a thank you email within 24 hours

[← Back to Main README](../README.md)

# PaperCut, CVE-2023-27350 (TryHackMe)

> Notes and key takeaways from the TryHackMe room covering **CVE-2023-27350**, a critical authentication bypass vulnerability in PaperCut MF/NG that can lead to remote code execution (RCE).

> **Disclaimer:** These notes are for educational purposes and summarize concepts learned from the TryHackMe room. Do not test against systems you do not own or have explicit permission to assess.

---

# 📌 Overview

| Field | Value |
|-------|-------|
| CVE | CVE-2023-27350 |
| Severity | Critical (CVSS 9.8) |
| Product | PaperCut MF / NG |
| Vulnerability | Authentication Bypass |
| Impact | Administrator Access → Remote Code Execution |
| Exploitation | Unauthenticated |

---

# 📖 What is PaperCut?

PaperCut MF/NG is a print management solution used by schools, universities, businesses, and government organizations to manage printers, print quotas, and user authentication.

Since it often integrates with Active Directory and manages sensitive infrastructure, compromising a PaperCut server can have serious consequences.

---

# ⚠️ Vulnerability Summary

CVE-2023-27350 is an **authentication bypass** vulnerability.

An attacker can bypass the login process and gain administrator-level access to the PaperCut web application without valid credentials.

Once administrator access is obtained, legitimate administrative functionality can be abused to execute operating system commands, resulting in **Remote Code Execution (RCE)**.

---

# 🔄 Attack Flow

```text
Internet
    │
    ▼
PaperCut Web Server
    │
    ▼
Authentication Bypass
    │
    ▼
Administrator Access
    │
    ▼
Administrative Features
    │
    ▼
Execute OS Commands
    │
    ▼
SYSTEM (Windows)
or
root (Linux)
```

---

# 🧠 Key Concepts

- Authentication bypass vulnerabilities can completely eliminate the need for passwords.
- Administrative functionality often provides indirect paths to RCE.
- Legitimate application features can become attack primitives.
- Public-facing enterprise software should always be kept updated.

---

# 🔍 Enumeration

Things worth identifying during reconnaissance:

- PaperCut login portal
- Version information
- HTTP response headers
- Public admin interface
- Web server technology

Useful tools:

```bash
nmap
whatweb
curl
ffuf
```

---

# 🚩 Exploitation Concept

The overall attack chain is:

1. Reach the vulnerable endpoint.
2. Bypass authentication.
3. Gain administrator access.
4. Access built-in administrative functionality.
5. Execute operating system commands.
6. Obtain a shell with elevated privileges.

The TryHackMe room demonstrates this process in a safe lab environment.

---

# 🛡️ Detection Opportunities

Potential indicators of compromise include:

- Unexpected administrator logins
- Requests to administrative endpoints without prior authentication
- Child processes spawned by the PaperCut service
- PowerShell or cmd.exe execution
- Bash or sh execution on Linux
- New administrator accounts
- Scheduled task creation
- Unusual outbound network connections

---

# 🔒 Mitigation

Upgrade to patched versions:

- 20.1.7+
- 21.2.11+
- 22.0.9+

Additional recommendations:

- Restrict internet exposure
- Monitor administrator actions
- Review PaperCut logs regularly
- Apply security updates promptly
- Monitor process creation from the PaperCut service

---

# 🎯 MITRE ATT&CK Mapping

| Tactic | Technique |
|---------|-----------|
| Initial Access | T1190 - Exploit Public-Facing Application |
| Execution | T1059 - Command and Scripting Interpreter |
| Privilege Escalation | Abuse of Administrative Functionality |
| Persistence | Depends on attacker actions |
| Defense Evasion | Living Off the Land |

---

# 📚 What I Learned

- Authentication bypasses are among the most impactful web vulnerabilities.
- Remote code execution is often achieved by abusing legitimate features rather than exploiting memory corruption.
- Administrative panels should never be exposed unnecessarily.
- Enterprise software should be patched quickly after security advisories are released.
- A single web vulnerability can lead to complete system compromise.

---

# 📝 Room Notes

### Important Takeaways

- Authentication bypass ≠ privilege escalation; it grants immediate administrative access.
- Administrator functionality should always be considered a potential attack surface.
- Always identify software versions during enumeration.
- Look for built-in scripting, synchronization, or automation features after obtaining admin access.
- Monitor child processes created by web applications.

---

# 📂 Tools Mentioned

- Nmap
- Curl
- WhatWeb
- FFUF

---

# 📖 References

- TryHackMe — PaperCut: CVE-2023-27350
- NIST National Vulnerability Database — CVE-2023-27350
- CISA Advisory AA23-131A
- PaperCut Security Advisory

---

# ✅ Skills Practiced

- Web Enumeration
- Vulnerability Identification
- Authentication Bypass Concepts
- Understanding RCE Attack Chains
- Privilege Analysis
- Defensive Detection
- MITRE ATT&CK Mapping
- Enterprise Software Security

---

## ⭐ Summary

This room demonstrates how a seemingly simple **authentication bypass** can escalate into **full Remote Code Execution** by abusing legitimate administrator functionality.

The biggest lesson is that **breaking authentication often means breaking the entire application**.

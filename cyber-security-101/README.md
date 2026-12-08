# Cyber Security 101 — TryHackMe Learning Path

**Status:** In progress · December 2026
**Certification:** Cyber Security 101 (SEC1), working towards it
**Profile:** [tryhackme.com/p/dannyevers83](https://tryhackme.com/p/dannyevers83)
**Read it on my site:** [dannyevers.xyz/writeups/cyber-security-101](https://dannyevers.xyz/writeups/cyber-security-101/)

Cyber Security 101 builds on Pre Security. It gives a broad introduction to both offensive and defensive security, starting with the operating systems you will meet everywhere: Linux and Windows.

This is a living write-up. It covers the modules I have worked through so far and grows as I progress. It summarises concepts and contains no room answers or flags.

## Contents

1. [Introduction to Cyber Security](#1-introduction-to-cyber-security)
2. [Linux Fundamentals](#2-linux-fundamentals)
3. [Windows and AD Fundamentals](#3-windows-and-ad-fundamentals)
4. [Key takeaways so far](#key-takeaways-so-far)
5. [What's next](#whats-next)

---

## 1. Introduction to Cyber Security

**Rooms:** Offensive Security Intro · Defensive Security Intro · Search Skills

- **Offensive security** is about finding weaknesses the way an attacker would. In the intro room, a directory brute-forcing tool (`gobuster`) finds a hidden page on a website that was never meant to be public.
- **Defensive security** is about preventing, detecting and responding to attacks. Key areas:
  - A **Security Operations Centre (SOC)** monitors systems and networks around the clock.
  - **Threat intelligence** collects information about attackers and their methods.
  - **Digital Forensics and Incident Response (DFIR)** investigates and contains incidents.
  - **Malware analysis** works out what malicious software does.
  - A **SIEM** gathers logs from many sources in one place and raises alerts.
- **Search skills** are a core skill for any analyst:
  - Judge a source: who wrote it, is it current, can it be verified?
  - Use **search operators** such as `"exact phrase"`, `site:`, `filetype:` and `-exclude`.
  - Use specialised search engines: **Shodan** and **Censys** for internet-connected devices, **VirusTotal** for suspicious files and URLs, **Have I Been Pwned** for leaked accounts.
  - Look up vulnerabilities by their **CVE** number, and find public exploits on **Exploit-DB**.
  - Read the official documentation: Linux `man` pages and Microsoft's technical docs.

## 2. Linux Fundamentals

**Rooms:** Linux Fundamentals Part 1 · Part 2 · Part 3

Most servers, and many security tools, run on Linux, so being comfortable in the terminal is essential.

| Topic | What I learned |
| --- | --- |
| First commands | `echo`, `whoami`, `pwd`, `ls`, `cd` and `cat` to find your way around and read files. |
| Searching | `find` locates files by name or type. `grep` searches for text inside files. |
| Shell operators | `&` runs a command in the background, `&&` runs the next command only if the first succeeds, `>` writes output to a file and `>>` appends to it. |
| Remote access | `ssh` logs in to a remote machine over an encrypted connection. |
| Working with files | `touch`, `mkdir`, `cp`, `mv`, `rm` and `file`. Commands take **flags** (such as `-a`), and `man` explains them. |
| Permissions | Each file has read, write and execute (`rwx`) rights for the owner, the group and everyone else. `su` switches to another user. |
| Important directories | `/etc` holds configuration, `/var` holds changing data such as logs, `/root` is the root user's home and `/tmp` holds temporary files. |
| Editors and transfers | `nano` and `vim` edit files. `wget` downloads files, `scp` copies them over SSH, and `python3 -m http.server` shares a folder over HTTP. |
| Processes | `ps` and `top` show running processes, and `kill` stops them. `systemctl` manages services. `fg` and `bg` move jobs between the foreground and background. |
| Automation | `cron` runs tasks on a schedule, set up with `crontab -e`. |
| Packages and logs | `apt` installs and updates software. Logs live in `/var/log`, for example web server and authentication logs. |

## 3. Windows and AD Fundamentals

**Rooms:** Windows Fundamentals 1 · 2 · 3 · Active Directory Basics

Most company networks run on Windows, so this is where a lot of SOC work happens. For me this was the hardest module so far.

### Windows Fundamentals

- **File system:** Windows uses **NTFS**, which supports permissions per file and folder, and **Alternate Data Streams (ADS)**, which attackers can abuse to hide data. Core system files live in `C:\Windows\System32`.
- **Accounts:** an **Administrator** can change the system, a **Standard user** cannot. **User Account Control (UAC)** asks for confirmation before a program gets admin rights.
- **Built-in tools:**

  | Tool | Purpose |
  | --- | --- |
  | `msconfig` | Startup options and a launcher for other tools |
  | `compmgmt.msc` | Computer Management: Task Scheduler, Event Viewer, services, disks, local users |
  | `eventvwr` | **Event Viewer**: the logs of what happens on the system |
  | `msinfo32` | Hardware and software overview |
  | `resmon` | Live use of CPU, memory, disk and network |
  | `regedit` | The **Registry**: the central database of Windows settings |
  | `cmd` | Command line: `hostname`, `whoami`, `ipconfig`, `netstat` |

- **Security features:**
  - **Windows Update** installs security patches.
  - **Windows Security** brings together antivirus (Microsoft Defender), the firewall and SmartScreen.
  - **BitLocker** encrypts the drive, ideally with a **TPM** chip.
  - **Volume Shadow Copy (VSS)** keeps restore points. Ransomware often tries to delete them first.

### Active Directory Basics

Active Directory (AD) lets an organisation manage all its users and computers from one central place instead of on every machine.

| Concept | Summary |
| --- | --- |
| Domain | A group of users and computers managed together, such as `company.local`. |
| Domain Controller (DC) | The server that runs AD and checks who can log in. |
| Users and computers | Accounts stored centrally in AD, not on a single machine. |
| Security groups | Collections of users or computers. Rights go to a group instead of each person. *Domain Admins* is the most powerful group. |
| Organizational Units (OUs) | Folders that organise objects, for example by department. |
| Group Policy (GPO) | Rules applied to an OU, such as password length or blocking USB drives. They are shared through the `SYSVOL` folder, and `gpupdate /force` applies them right away. |
| Authentication | **Kerberos** (the default, based on tickets) and the older **NTLM**. |
| Trees, forests and trusts | Several domains linked together, and trusts let users in one domain access resources in another. |

---

## Key takeaways so far

- **Search is a skill.** Knowing where and how to look things up matters more than memorising everything.
- **Logs are where the evidence is.** `/var/log` on Linux and Event Viewer on Windows are what a SOC analyst works with every day.
- **Permissions are the core of security**, on both operating systems and in AD. Least privilege keeps the damage small when an account is compromised.
- **AD is a prime target.** Whoever controls the Domain Controller or the *Domain Admins* group controls the whole network, which is why changes to them must be monitored.

## What's next

My route follows the TryHackMe roadmap towards the Security Analyst career track:

1. ~~Pre Security (SEC0)~~ ✅
2. **Cyber Security 101 (SEC1)**: in progress, this write-up grows with each module
3. **SOC Level 1 (SAL1)**: up next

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
4. [Command Line](#4-command-line)
5. [Networking](#5-networking)
6. [Key takeaways so far](#key-takeaways-so-far)
7. [What's next](#whats-next)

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

**How it fits together.** Users and computers are sorted into OUs, for example per department, and computers into *Workstations*, *Servers* and *Domain Controllers*. GPOs set the rules for each OU. Security groups decide who may access what. With **delegation**, a user gets control over one OU only. A helpdesk employee can then reset passwords for one department without becoming a domain admin. The default *Users* and *Computers* containers are not OUs, so GPOs cannot be linked to them.

**Logging in with Kerberos**, simplified:

1. The user logs in and receives a **Ticket Granting Ticket (TGT)** from the Key Distribution Centre (KDC) on the Domain Controller.
2. To use a service, such as a file share, the user shows the TGT and receives a **service ticket** for that service.
3. The user presents the service ticket to the service. The password itself is never sent over the network.

NTLM uses a challenge-response instead. It is older and weaker, but still used for backwards compatibility.

**Why it matters for a SOC analyst.** Attackers who get into a network almost always go after AD, because control over AD means control over every account and computer. On the Domain Controller, Windows logs events that point to this, for example:

| Event ID | Meaning |
| --- | --- |
| 4624 / 4625 | Successful / failed logon |
| 4720 | A user account was created |
| 4728 | A member was added to a security group, such as *Domain Admins* |
| 4740 | A user account was locked out |

## 4. Command Line

**Rooms:** Windows Command Line · Windows PowerShell · Linux Shells

The graphical interface is not always available, for example on a remote server. The command line is faster, can be scripted and works over a remote connection.

### Windows Command Line

| Category | Commands |
| --- | --- |
| System | `ver` and `systeminfo` show the Windows version and system details. |
| Network | `ipconfig /all` shows the network settings. `ping` tests whether a host responds, `tracert` shows the route to it and `nslookup` looks up DNS records. |
| Connections | `netstat -abon` lists all connections and listening ports (`-a`), the program behind each one (`-b`, needs admin), its process ID (`-o`) and numeric addresses (`-n`). |
| Files and folders | `cd`, `dir`, `tree`, `mkdir`, `rmdir`, `type`, `more`, `copy`, `move` and `del`. |
| Processes | `tasklist` lists running processes, and `taskkill` stops one, for example by its process ID. |
| Power | `shutdown /r` restarts, `/s` shuts down and `/a` cancels a scheduled shutdown. |
| Help | Add `/?` to any command, for example `ipconfig /?`. |

A quick way to create and read a text file: `echo Hello > hello.txt`, then `type hello.txt`.

Many commands have a direct Linux counterpart:

| Task | Linux | Windows |
| --- | --- | --- |
| Read a file | `cat` | `type` |
| List a folder | `ls` | `dir` |
| Network settings | `ip a` | `ipconfig` |
| List processes | `ps` | `tasklist` |
| Stop a process | `kill` | `taskkill` |
| Get help | `man` | `/?` |

### Windows PowerShell

PowerShell is the more powerful successor to the Windows command line. The big difference: commands pass **objects** instead of plain text, so you can filter and sort on properties.

- Commands are **cmdlets** named *Verb-Noun*, such as `Get-Process`. `Get-Help` explains a cmdlet, `Get-Command` lists them and `Get-Alias` shows short names such as `dir` and `ls`.
- **Files:** `Get-ChildItem`, `Set-Location`, `New-Item`, `Copy-Item`, `Move-Item`, `Remove-Item` and `Get-Content`.
- **The pipeline:** `|` passes objects to the next cmdlet. `Where-Object` filters, `Sort-Object` sorts, `Select-Object` picks properties and `Select-String` searches text, like `grep`.
- **System and network:** `Get-ComputerInfo`, `Get-LocalUser` and `Get-NetIPConfiguration`.
- **Useful for security:** `Get-Process`, `Get-Service` and `Get-NetTCPConnection` show what is running and connected. `Get-FileHash` calculates a file's hash to compare it against known malware. `Invoke-Command` runs commands on remote machines.

Example: `Get-Process | Sort-Object CPU -Descending | Select-Object -First 5` shows the five processes that use the most CPU.

### Linux Shells

A **shell** is the program that reads your commands and passes them to the operating system.

- Common shells are **Bash** (the default on most systems), **Zsh** (many plugins and themes) and **Fish** (user-friendly, with suggestions as you type). `echo $SHELL` shows the current shell, and `cat /etc/shells` lists the installed ones.
- **Shell scripts** automate tasks:
  - The first line, the **shebang** `#!/bin/bash`, says which shell runs the script.
  - Scripts use **variables**, `read` for user input, **loops** (`for`) and **conditions** (`if`).
  - `chmod +x script.sh` makes a script executable, and `./script.sh` runs it.

## 5. Networking

**Rooms so far:** Networking Concepts · Networking Essentials · Networking Core Protocols

This module goes deeper than Pre Security: how data actually finds its way across networks.

### Networking Concepts

- The **OSI model** has seven layers. The **TCP/IP model** used in practice combines them into four: application, transport, internet and link.
- **Encapsulation:** every layer wraps the data with its own header on the way down, and the receiving side unwraps it on the way up.
- **IP addresses and subnets:** a subnet mask such as `/24` decides which part of the address is the network and which part is the host. Private ranges, which are not routed on the internet, are `10.0.0.0/8`, `172.16.0.0/12` and `192.168.0.0/16`.
- **TCP and UDP:** TCP is reliable and sets up a connection with the three-way handshake. UDP is faster but does not guarantee delivery. **Port numbers** decide which service receives the data.
- With `telnet` you can talk to a service by hand and see the raw protocol.

### Networking Essentials

| Protocol | What it does |
| --- | --- |
| DHCP | Gives a device its IP settings automatically, in four steps: Discover, Offer, Request, Acknowledge (DORA). |
| ARP | Finds the MAC address that belongs to an IP address on the local network. |
| ICMP | Error and test messages. `ping` checks if a host responds, and `traceroute` (`tracert` on Windows) shows every router on the way. |
| Routing | Routers choose the path between networks, using routing protocols such as OSPF, RIP, EIGRP and BGP. |
| NAT | Lets many devices with private addresses share one public IP address. |

### Networking Core Protocols

Every service listens on a default port. Knowing them makes logs and alerts much easier to read.

| Protocol | Transport | Port | What it does |
| --- | --- | --- | --- |
| Telnet | TCP | 23 | Remote command line, without encryption |
| DNS | UDP or TCP | 53 | Translates domain names into IP addresses |
| HTTP | TCP | 80 | Transfers web pages |
| HTTPS | TCP | 443 | HTTP over an encrypted connection |
| FTP | TCP | 21 | Uploads and downloads files |
| SMTP | TCP | 25 | Sends email |
| POP3 | TCP | 110 | Downloads email, usually removing it from the server |
| IMAP | TCP | 143 | Reads email while keeping it on the server, in sync across devices |

- **WHOIS** shows who registered a domain name.
- Telnet, HTTP, FTP, SMTP, POP3 and IMAP send everything, including passwords, as **plain text**. Anyone who can capture the traffic can read it.
- With `telnet` or `nc` you can talk to most of these services by hand. That shows exactly what a client normally does for you.

**Most used commands per protocol:**

| Protocol | Connect | Commands inside the session |
| --- | --- | --- |
| Telnet | `telnet <ip>` (port 23), or `telnet <ip> <port>` to reach another service | Log in with a username and password, then use normal shell commands. Press `Ctrl` + `]` and type `quit` to close the connection. |
| DNS | `nslookup example.com` or `dig example.com` | Ask for a record type with `nslookup -type=MX example.com` or `dig example.com MX` |
| WHOIS | `whois example.com` | Shows the registrar, dates and name servers |
| HTTP | `telnet <ip> 80` | `GET / HTTP/1.1`, then `Host: example.com` and an empty line |
| FTP | `ftp <ip>` | `USER` and `PASS` to log in, `ls` to list, `get file.txt` to download, `put` to upload, `ascii` / `binary` for the transfer mode, `quit` |
| SMTP | `telnet <ip> 25` | `HELO`, `MAIL FROM:`, `RCPT TO:`, `DATA` (end the message with a line containing only `.`), `QUIT` |
| POP3 | `telnet <ip> 110` | `USER`, `PASS`, `STAT` (count), `LIST` (messages), `RETR 1` (read message 1), `QUIT` |
| IMAP | `telnet <ip> 143` | `A LOGIN user pass`, `B SELECT inbox`, `C FETCH 1 body[]`, `D LOGOUT`. Every IMAP command starts with a tag of your choice. |

Example: reading a web page by hand.

```text
telnet 10.10.10.10 80
GET / HTTP/1.1
Host: example.com

```

---

## Key takeaways so far

- **Search is a skill.** Knowing where and how to look things up matters more than memorising everything.
- **Logs are where the evidence is.** `/var/log` on Linux and Event Viewer on Windows are what a SOC analyst works with every day.
- **Permissions are the core of security**, on both operating systems and in AD. Least privilege keeps the damage small when an account is compromised.
- **PowerShell works with objects.** That makes it powerful for admins, and for attackers too, which is why PowerShell activity is closely monitored in a SOC.
- **Normal traffic is the baseline.** Knowing how DHCP, ARP and ICMP normally behave makes it easier to spot abuse, such as ARP spoofing or ping sweeps.
- **Ports tell a story.** A workstation that suddenly connects to port 25 may be sending spam, and plain-text protocols on the network are a risk worth flagging.
- **Connections lead to processes.** `netstat -abon` links a suspicious network connection to the program and process ID behind it, and `taskkill` can stop it.
- **AD is a prime target.** Whoever controls the Domain Controller or the *Domain Admins* group controls the whole network, which is why changes to them must be monitored.

## What's next

My route follows the TryHackMe roadmap towards the Security Analyst career track:

1. ~~Pre Security (SEC0)~~ ✅
2. **Cyber Security 101 (SEC1)**: in progress, this write-up grows with each module
3. **SOC Level 1 (SAL1)**: up next

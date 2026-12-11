# Cyber Security 101 — TryHackMe Learning Path

**Status:** In progress · December 2026
**Certification:** Cyber Security 101 (SEC1), working towards it
**Profile:** [tryhackme.com/p/dannyevers83](https://tryhackme.com/p/dannyevers83)
**Read it on my site:** [dannyevers.xyz/writeups/cyber-security-101](https://dannyevers.xyz/writeups/cyber-security-101/)

Cyber Security 101 builds on Pre Security. It gives a broad introduction to both offensive and defensive security, starting with the operating systems you will meet everywhere: Linux and Windows.

This is a living write-up. It covers the modules I have worked through so far and grows as I progress. After the modules you'll find my practice questions, a full command cheat sheet, my exam preparation, a home lab plan and my career direction. It summarises concepts and contains no room answers or flags.

## Contents

1. [Introduction to Cyber Security](#1-introduction-to-cyber-security)
2. [Linux Fundamentals](#2-linux-fundamentals)
3. [Windows and AD Fundamentals](#3-windows-and-ad-fundamentals)
4. [Command Line](#4-command-line)
5. [Networking](#5-networking)
6. [Practice questions](#6-practice-questions)
7. [Command cheat sheet](#7-command-cheat-sheet)
8. [Preparing for the SEC1 exam](#8-preparing-for-the-sec1-exam)
9. [Home lab plan](#9-home-lab-plan)
10. [Career direction: SOC or OT](#10-career-direction-soc-or-ot)
11. [Key takeaways so far](#key-takeaways-so-far)
12. [What's next](#whats-next)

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

**AD as an office building.** The easiest way to understand AD is to compare it to an office building.

| AD concept | Office comparison | What it is |
| --- | --- | --- |
| Domain | The whole company | Everything and everyone that belongs to the network, e.g. `company.local` |
| Domain Controller (DC) | Reception and security desk | Holds the list of users and checks every login |
| Users and computers | Employees and workstations | The accounts in AD |
| OU (Organizational Unit) | Departments | Folders to organise objects; GPOs are linked here |
| Groups | Who has which key | Permissions are given to groups, not individuals |
| GPO (Group Policy) | House rules | Settings applied automatically, e.g. screen lock after 10 minutes |

**OU vs group:** an OU is *where* someone is filed (and which rules apply), a group is *what* someone may do. A user is in one OU but can be in many groups.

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

## 6. Practice questions

Questions I used to test myself. Answers are hidden – click to reveal.

### Active Directory

<details><summary>1. Which server checks who may log in to a Windows domain?</summary>

**The Domain Controller.** It stores all users and computers and checks every login.
</details>

<details><summary>2. What is an OU mainly used for?</summary>

**Organising users and computers and linking Group Policies to them.**
</details>

<details><summary>3. All project leads need access to the project folder. Best approach?</summary>

**Create a group "Project leads" and give that group the rights.** New project leads are simply added to the group.
</details>

<details><summary>4. What does a GPO do?</summary>

**It applies settings and rules automatically to users or computers**, e.g. screen lock or minimum password length.
</details>

<details><summary>5. Which group has the most power in a Windows domain by default?</summary>

**Domain Admins.**
</details>

<details><summary>6. Why can't you link a GPO to the default "Users" container?</summary>

**Because it is not an OU.** GPOs link to OUs (or the domain).
</details>

<details><summary>7. What does a user first receive from the KDC with Kerberos?</summary>

**A Ticket Granting Ticket (TGT)**, used to request service tickets.
</details>

<details><summary>8. The helpdesk must reset passwords in one OU without becoming Domain Admin. How?</summary>

**Delegation on that OU.**
</details>

<details><summary>9. Which authentication protocol is the default in a modern AD domain?</summary>

**Kerberos.** NTLM is older and kept for compatibility.
</details>

<details><summary>10. You created a new GPO and want a computer to apply it right away. What do you run?</summary>

**`gpupdate /force`**
</details>

### PowerShell

<details><summary>11. How are PowerShell cmdlet names built?</summary>

**Verb-Noun**, e.g. `Get-Process`.
</details>

<details><summary>12. Which cmdlet explains how another cmdlet works?</summary>

**`Get-Help`** (add `-Examples` for examples).
</details>

<details><summary>13. Which cmdlet lists files and folders, like `dir`?</summary>

**`Get-ChildItem`**
</details>

<details><summary>14. What does `Get-Service | Where-Object {$_.Status -eq "Running"}` do?</summary>

**It shows only the services that are currently running.** Nothing is started or stopped.
</details>

<details><summary>15. Which cmdlet searches for text in files, like grep?</summary>

**`Select-String`**
</details>

<details><summary>16. Which cmdlet gives a file hash to look up on VirusTotal?</summary>

**`Get-FileHash`**
</details>

<details><summary>17. Which cmdlet is the PowerShell equivalent of netstat?</summary>

**`Get-NetTCPConnection`**
</details>

### Windows

<details><summary>18. Which feature shows a pop-up asking permission before something runs with admin rights?</summary>

**User Account Control (UAC).**
</details>

<details><summary>19. Why are NTFS Alternate Data Streams interesting for attackers?</summary>

**They can hide data that you don't see in File Explorer.**
</details>

<details><summary>20. Which built-in tool shows logs such as failed logons?</summary>

**`eventvwr` (Event Viewer).**
</details>

<details><summary>21. Where are the core Windows system files?</summary>

**`C:\Windows\System32`**
</details>

<details><summary>22. You typed `shutdown /s` by accident. How do you cancel?</summary>

**`shutdown /a`** (abort).
</details>

<details><summary>23. What is `netstat -abon` used for in an investigation?</summary>

**To see open connections and which program (PID) is behind them.** Stop a suspicious one with `taskkill`.
</details>

<details><summary>24. Why are Volume Shadow Copies interesting for ransomware?</summary>

**They are restore points – ransomware deletes them so victims can't easily restore files.**
</details>

### SOC scenarios

<details><summary>25. Many Event ID 4625 events on one account. What does that mean?</summary>

**Many failed logons – possibly someone guessing passwords (brute force).** A following 4740 (lockout) is an extra signal.
</details>

<details><summary>26. Event ID 4728 for the Domain Admins group. Why is that suspicious?</summary>

**Someone was added to the most powerful group in the domain.** Always verify.
</details>

<details><summary>27. A normal workstation sends a lot of traffic to port 25. What could it mean?</summary>

**Port 25 is SMTP – the PC may be sending spam (malware).**
</details>

<details><summary>28. A web server returns many 404s in a short time. What could that be?</summary>

**4xx = client error. Many 404s may mean someone is brute-forcing directories (e.g. with gobuster).**
</details>

### Fundamentals

<details><summary>29. "The password is safe, it's stored in Base64." What's wrong?</summary>

**Base64 is encoding, not encryption – anyone can decode it.**
</details>

<details><summary>30. Why are passwords usually hashed instead of encrypted?</summary>

**Hashing is one-way – you can't reverse it to the password.**
</details>

<details><summary>31. An attacker secretly changes amounts in a database. Which part of the CIA triad is violated?</summary>

**Integrity.**
</details>

<details><summary>32. At which OSI layer does ARP spoofing happen?</summary>

**Layer 2 (Data Link)** – ARP maps IP addresses to MAC addresses.
</details>

<details><summary>33. Which DNS record points to a domain's mail server?</summary>

**MX.**
</details>

<details><summary>34. Which IP address is private: 8.8.8.8, 172.16.5.10, 52.10.20.30 or 1.1.1.1?</summary>

**172.16.5.10** (private ranges: 10/8, 172.16/12, 192.168/16).
</details>

<details><summary>35. What is the order of the TCP three-way handshake?</summary>

**SYN → SYN/ACK → ACK.**
</details>

<details><summary>36. What does DORA stand for in DHCP?</summary>

**Discover, Offer, Request, Acknowledge.**
</details>

<details><summary>37. Which search engine finds internet-connected devices such as webcams or building management systems?</summary>

**Shodan** (or Censys).
</details>

<details><summary>38. Why is Telnet unsafe for remote login?</summary>

**It sends everything, including passwords, in plain text.** Use SSH.
</details>

<details><summary>39. What does `echo test >> log.txt` do?</summary>

**It appends "test" to the end of log.txt** (`>` would overwrite).
</details>

<details><summary>40. What does `mkdir backup && cd backup` do?</summary>

**It only changes into backup if the directory was created successfully.**
</details>

## 7. Command cheat sheet

Everything from this path in one place, sorted by topic so I can find things fast.

### 7.1 Linux

#### Navigation and basics

| Command | What it does | Example |
| --- | --- | --- |
| `whoami` | Current user | `whoami` |
| `pwd` | Current directory | `pwd` |
| `ls` | List files | `ls -la` (incl. hidden files and permissions) |
| `cd` | Change directory | `cd /var/log` |
| `cat` | Show file contents | `cat notes.txt` |
| `echo` | Print text | `echo $SHELL` |
| `man` | Manual page | `man find` |

#### Files and directories

| Command | What it does | Example |
| --- | --- | --- |
| `touch` | Create empty file | `touch test.txt` |
| `mkdir` | Create directory | `mkdir backup` |
| `cp` | Copy | `cp a.txt b.txt` |
| `mv` | Move / rename | `mv old.txt new.txt` |
| `rm` | Delete | `rm -r folder` |
| `file` | Show file type | `file unknown.bin` |
| `nano` / `vim` | Text editors | `nano config.txt` |

#### Searching

| Command | What it does | Example |
| --- | --- | --- |
| `find` | Find files by name or type | `find / -name "*.log" 2>/dev/null` |
| `grep` | Find text inside files | `grep -i "failed" /var/log/auth.log` |

#### Shell operators

| Operator | Meaning | Example |
| --- | --- | --- |
| `&` | Run in the background | `sleep 60 &` |
| `&&` | Run next command only if the first succeeds | `mkdir backup && cd backup` |
| `>` | Write output to file (overwrite) | `echo test > log.txt` |
| `>>` | Append output to file | `echo test >> log.txt` |
| `\|` | Pipe output to the next command | `cat auth.log \| grep "Failed"` |

#### Permissions and users

| Command | What it does | Example |
| --- | --- | --- |
| `ls -l` | Show permissions (`rwx` for owner, group, others) | `ls -l script.sh` |
| `chmod` | Change permissions | `chmod +x script.sh` |
| `su` | Switch user | `su user2` |
| `sudo` | Run as administrator (root) | `sudo apt update` |

#### Processes, services and automation

| Command | What it does | Example |
| --- | --- | --- |
| `ps` | List processes | `ps aux` |
| `top` | Live process overview | `top` |
| `kill` | Stop a process | `kill 1234` |
| `systemctl` | Manage services | `systemctl status ssh` |
| `fg` / `bg` | Bring job to foreground / background | `fg` |
| `crontab -e` | Schedule tasks (cron) | `crontab -e` |
| `apt` | Install software | `sudo apt install nmap` |

#### Remote access and file transfer

| Command | What it does | Example |
| --- | --- | --- |
| `ssh` | Log in remotely (encrypted) | `ssh user@10.10.10.10` |
| `scp` | Copy files over SSH | `scp file.txt user@10.10.10.10:/tmp` |
| `wget` | Download a file | `wget http://10.10.10.10/file.txt` |
| `python3 -m http.server` | Start a simple web server to share files | `python3 -m http.server 8000` |

#### Important directories

| Directory | Contents |
| --- | --- |
| `/etc` | Configuration files |
| `/var/log` | Logs (e.g. `auth.log` for logins, web server logs) |
| `/root` | Home directory of root |
| `/tmp` | Temporary files (often used by attackers) |

#### Shell scripting basics

```bash
#!/bin/bash
read -p "Name: " name
for i in 1 2 3; do
  echo "Hello $name ($i)"
done
if [ "$name" = "admin" ]; then
  echo "Welcome, admin"
fi
```

Run with: `chmod +x script.sh` and then `./script.sh`.

---

### 7.2 Windows tools (Win + R)

| Type | Opens | Used for |
| --- | --- | --- |
| `eventvwr` | Event Viewer | Logins, errors, security events |
| `compmgmt.msc` | Computer Management | Users, disks, services, logs in one place |
| `services.msc` | Services | Which services run or start automatically |
| `taskmgr` | Task Manager | Processes and startup programs |
| `resmon` | Resource Monitor | Which process uses network, disk or CPU |
| `msconfig` | System Configuration | Boot options and services |
| `msinfo32` | System Information | Hardware, software and drivers |
| `regedit` | Registry Editor | Settings; malware often adds startup keys here |
| `lusrmgr.msc` | Local Users and Groups | Who has an account and who is admin |

---

### 7.3 Windows CMD

| Command | What it does | Example |
| --- | --- | --- |
| `hostname` | Computer name | `hostname` |
| `whoami` | Current user | `whoami /groups` |
| `ver` / `systeminfo` | Windows version and system details | `systeminfo` |
| `ipconfig` | IP and network settings | `ipconfig /all` |
| `ping` | Is a host reachable? | `ping 8.8.8.8` |
| `tracert` | Route to a host | `tracert google.com` |
| `nslookup` | DNS lookup | `nslookup dannyevers.xyz` |
| `netstat` | Open connections and ports | `netstat -abon` (with program and PID, needs admin) |
| `tasklist` | Running processes | `tasklist` |
| `taskkill` | Stop a process | `taskkill /PID 1234 /F` |
| `dir` | List files | `dir /a` (incl. hidden) |
| `cd` | Change directory | `cd C:\Windows\System32` |
| `type` | Show file contents | `type log.txt` |
| `copy` / `move` / `del` | Copy, move, delete | `copy a.txt b.txt` |
| `mkdir` | Create directory | `mkdir test` |
| `shutdown` | Shut down / restart / abort | `/s` shut down, `/r` restart, `/a` abort |

**Stop a suspicious connection:** find the PID with `netstat -abon`, then stop it with `taskkill /PID <number> /F`.

---

### 7.4 PowerShell

PowerShell works with **objects**, so you can filter, sort and select output with the pipe (`|`). Cmdlets follow the **Verb-Noun** pattern (`Get-`, `Set-`, `Start-`, `Stop-`, `Remove-`).

#### Basics

| Cmdlet | What it does | Example |
| --- | --- | --- |
| `Get-Help` | Help for a cmdlet | `Get-Help Get-Process -Examples` |
| `Get-Command` | Find cmdlets | `Get-Command *service*` |
| `Get-Alias` | Show short names | `dir` and `ls` are aliases of `Get-ChildItem` |
| `Get-ChildItem` | List files | `Get-ChildItem -Force` |
| `Get-Content` | Read a file | `Get-Content log.txt` |
| `Set-Location` | Change directory | `Set-Location C:\Temp` |
| `Get-Process` | Running processes | `Get-Process` |

#### Filtering and sorting

| Cmdlet | What it does | Example |
| --- | --- | --- |
| `Where-Object` | Filter | `Get-Service \| Where-Object {$_.Status -eq "Running"}` |
| `Sort-Object` | Sort | `Get-Process \| Sort-Object CPU -Descending` |
| `Select-Object` | Pick columns or first items | `Get-Process \| Select-Object -First 5` |
| `Select-String` | Search text (like grep) | `Select-String -Path *.txt -Pattern "password"` |

Comparison operators: `-eq` equal, `-ne` not equal, `-gt` greater than, `-lt` less than, `-like` wildcard (`*`).

#### Security cmdlets

| Cmdlet | Used for | Example |
| --- | --- | --- |
| `Get-Service` | Which services are running | `Get-Service \| Where-Object Status -eq Running` |
| `Get-NetTCPConnection` | Open connections (like netstat) | `Get-NetTCPConnection -State Established` |
| `Get-FileHash` | File hash, to check on VirusTotal | `Get-FileHash file.exe` |
| `Get-LocalUser` | Local users | `Get-LocalUser` |
| `Invoke-Command` | Run a command on another computer | `Invoke-Command -ComputerName PC01 -ScriptBlock {hostname}` |

---

### 7.5 Active Directory

| Command | What it does |
| --- | --- |
| `gpupdate /force` | Re-apply all Group Policies immediately |
| `gpresult /r` | Show which GPOs apply to your user and computer |
| `whoami /groups` | Show your group memberships |
| `dsa.msc` | Open Active Directory Users and Computers (on the DC) |

Key concepts: Domain Controller (handles logins), OUs (organise objects, GPOs link here; the default Users/Computers containers are not OUs), groups (permissions go to groups, not people; Domain Admins = most powerful), GPOs (shared via `SYSVOL`), delegation (rights on one OU), Kerberos (default, TGT + service tickets) and NTLM (older, weaker).

---

### 7.6 Windows Event IDs for SOC work

Found in Event Viewer under *Windows Logs > Security* unless noted.

| Event ID | Meaning | Why it matters |
| --- | --- | --- |
| 4624 | Successful logon | Logons at odd times or from unknown places |
| 4625 | Failed logon | Many in a row = possible brute force |
| 4634 | Logoff | Pairs with 4624 |
| 4672 | Special privileges assigned | Someone logged on with admin rights |
| 4688 | New process created | Suspicious programs or PowerShell use |
| 4720 | User account created | An attacker may create their own account |
| 4728 | Member added to security group | Extra alarm for Domain Admins |
| 4740 | Account locked out | Often follows many 4625s |
| 1102 | Audit log cleared | Someone may be covering their tracks |
| 7045 | New service installed (System log) | Malware often installs as a service |

---

### 7.7 Networking

#### Commands

| Command | What it does | Example |
| --- | --- | --- |
| `ping` | Test reachability (ICMP) | `ping 10.10.10.10` |
| `traceroute` / `tracert` | Show the route | `traceroute google.com` |
| `nslookup` / `dig` | DNS lookup | `dig dannyevers.xyz MX` |
| `whois` | Domain registration details | `whois dannyevers.xyz` |
| `telnet` / `nc` | Talk to a service by hand | `nc 10.10.10.10 80` |
| `ip a` / `ipconfig` | Show IP address | `ip a` |

#### Common ports

| Port | Protocol | Encrypted? |
| --- | --- | --- |
| 21 | FTP | No |
| 22 | SSH | Yes |
| 23 | Telnet | No |
| 25 | SMTP | No |
| 53 | DNS | No |
| 80 | HTTP | No |
| 110 | POP3 | No |
| 143 | IMAP | No |
| 443 | HTTPS | Yes |

Private IP ranges: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`.

---

### 7.8 CMD vs PowerShell vs Linux

| Task | CMD | PowerShell | Linux |
| --- | --- | --- | --- |
| Help | `command /?` | `Get-Help` | `man` |
| List files | `dir` | `Get-ChildItem` | `ls` |
| Read file | `type` | `Get-Content` | `cat` |
| Change directory | `cd` | `Set-Location` | `cd` |
| Current directory | `cd` | `Get-Location` | `pwd` |
| Search text | `findstr` | `Select-String` | `grep` |
| Processes | `tasklist` | `Get-Process` | `ps` |
| Stop process | `taskkill` | `Stop-Process` | `kill` |
| Network settings | `ipconfig` | `Get-NetIPAddress` | `ip a` |
| Connections | `netstat` | `Get-NetTCPConnection` | `ss` / `netstat` |
| Who am I | `whoami` | `whoami` | `whoami` |

## 8. Preparing for the SEC1 exam

| Item | Details |
| --- | --- |
| Format | Fully hands-on, no multiple choice |
| Structure | 7 sections across Red Team, Blue Team and Purple Team |
| Setup | An analyst VM with artifacts; scenario-based tasks and technical questions about what you find |
| Topics | Basic offensive and defensive security; investigation via SIEM, artifacts and compromised machines |
| Time | 24-hour window, at your own pace |
| Retake | One free retake after a cool-down period; you get feedback per section |
| Validity | 3 years |
| Scoring | The total score counts across all sections, so one weaker topic doesn't fail you on its own |

**What's allowed:** TryHackMe says you may use the resources available to you – your own notes, old rooms and search engines.
**Not allowed:** sharing exam questions or answers, or getting help from another person. Cheating leads to a ban.
I won't use AI chatbots during the exam: the rules don't mention them explicitly, and the exam should show what *I* can do.

**My preparation plan:**

- Redo the Windows rooms once more – the second time is easier.
- Use a well-organised cheat sheet (see section 7), sorted by topic so I can find things fast.
- Focus on *where to look*: logs, processes, network connections, files.
- Plan the exam on a good day, start in the morning and take real breaks.

### Learning tips

- Forgetting is normal. In security everyone looks things up; know that something exists and where to find it.
- Topics come back: Windows, networking and Linux return throughout SOC Level 1.
- Write 3–5 keywords per room in your own words and review them once a week.
- Practise on your own PC: open Event Viewer, Task Manager, Services and PowerShell and look around.
- Do one task per evening if a room is hard; watch a walkthrough only after trying yourself.
- Explain a topic to someone else – if you can explain it simply, you understand it.

## 9. Home lab plan

Not needed for Cyber Security 101 (TryHackMe runs everything in the browser), but a good next step and nice portfolio material.

### Setup

| Part | What | Notes |
| --- | --- | --- |
| Host | My own laptop with **VirtualBox** (free) | Preferably 16 GB RAM or more |
| Network | Internal VirtualBox network | Isolated from my real network and Wi-Fi |
| Domain Controller | **Windows Server evaluation** (free, 180 days) | Runs AD and DNS |
| Workstation | **Windows 11 Enterprise evaluation** (free, 90 days) or a second Windows Server | Joined to the domain |
| Monitoring (later) | **Wazuh** or **Splunk** (free version) | Collects logs from both machines to practise detection |

### First steps

1. Install VirtualBox.
2. Download the Windows Server evaluation from Microsoft.
3. Promote it to Domain Controller and add users, groups and OUs.
4. Add a workstation and log in with a domain user.
5. Later: add Wazuh or Splunk and generate events to detect.

### Keeping the evaluation running

- Check the status with `slmgr /dlv` (shows expiry date and *Remaining Windows rearm count*).
- Extend with `slmgr /rearm` and restart. Microsoft Q&A states this can be done up to 6 times for Windows Server (about 3 years); some sources say fewer, so check your own count.
- Or simply reinstall – Microsoft allows reinstalling the evaluation as often as needed.
- Use **VirtualBox snapshots** to roll back when something breaks.

### Important

Don't build the lab on a work laptop without permission: it can break IT policy and trigger security alerts.

## 10. Career direction: SOC or OT

### What a SOC analyst does

Entry-level jobs are SOC Analyst (Tier 1 / L1), Junior Security Analyst or security monitoring roles. You review alerts, decide whether something is really dangerous and escalate serious cases. Many SOCs work 24/7 in shifts, especially MSSPs (companies that do security for clients). Internal security teams at regular organisations (insurers, municipalities, hospitals, universities) often work office hours.

### What OT is

**OT (Operational Technology)** is technology that controls physical things, as opposed to IT, which handles information.

| IT | OT |
| --- | --- |
| Email, files, websites, laptops | Building management systems (BMS), HVAC, lighting |
| An attack means data loss | An attack can have physical effects: heating off, doors open, power outage |
| Systems updated regularly | Systems often old and never designed with security in mind |

Examples from my own field (electrical engineering and BIM): building management systems, access control, switchgear and energy meters, PLCs controlling pumps, lifts or solar panels, and grid control at network operators.

### Why my background fits

I work as a BIM engineer in electrical engineering. Many security people understand IT but not how an electrical installation works – I have the opposite, and that combination is rare. Possible directions later:

- **Network operators** that run OT SOCs for the electricity grid
- **Installers and system integrators** that deliver smart buildings with security built in
- **Specialised OT security consultancies**
- **Security-minded BIM**: BIM models of hospitals, government buildings and data centres contain sensitive information; the standard **ISO 19650-5** covers security-minded information management

**Decision for now:** SOC Level 1 is useful for both routes, so I don't need to choose yet.

### Certifications in the Netherlands

- **CompTIA Security+** is useful but less important than in the US. In Dutch vacancies it usually appears as a *pré* (nice to have), next to Microsoft certifications.
- **Microsoft SC-200** is often asked for, because many Dutch companies use the Microsoft security stack (Defender, Sentinel, KQL).
- **BTL1 (Blue Team Level 1)** and **TryHackMe SAL1** are hands-on certifications that match SOC work.
- **IEC 62443** becomes relevant if I move towards OT security.

My order: finish TryHackMe first, then Security+ or SC-200 if I continue on the SOC route.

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

| Step | Status | Notes |
| --- | --- | --- |
| Pre Security (SEC0) | Completed – December 2026 | Computer, OS, software, networking and web fundamentals |
| Cyber Security 101 (SEC1) | In progress | Windows, AD, command line and networking rooms done |
| SOC Level 1 (SAL1) | Next | The core blue team path (SIEM, logs, phishing, incident response) |
| SOC Level 2 | Later | Detection engineering, threat hunting, malware analysis |

**Time estimate:** SOC Level 1 is roughly 65 hours across 14 modules. At 5–10 hours a week that is two to three months. A realistic total for the whole route is around six months, studying next to other commitments.

**Free practice next to TryHackMe:**

- **LetsDefend** – a simulated SOC where you triage alerts
- **CyberDefenders** and **Blue Team Labs Online** – realistic investigations (PCAPs, memory dumps, logs)

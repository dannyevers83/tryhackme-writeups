# Pre Security — TryHackMe Learning Path

**Status:** Completed · December 2026
**Certification:** [Pre Security (SEC0)](https://www.credly.com/badges/4d1b2b89-2f8d-425a-bd8d-ec806507b6dd/public_url)
**Profile:** [tryhackme.com/p/dannyevers83](https://tryhackme.com/p/dannyevers83)
**Read it on my site:** [dannyevers.xyz/writeups/pre-security](https://dannyevers.xyz/writeups/pre-security/)

> To attack or defend any technology, you first need to understand what powers it.

Pre Security is TryHackMe's starting point for cyber security. It needs no prior knowledge. It covers how computers, operating systems, software, networks and the web work, and how real-world attacks and defences connect to all of them.

This write-up summarises the concepts each module covers. It contains no room answers or flags.

## Contents

1. [Introduction](#1-introduction)
2. [Computer Fundamentals](#2-computer-fundamentals)
3. [Operating Systems Basics](#3-operating-systems-basics)
4. [Software Basics](#4-software-basics)
5. [Network Fundamentals](#5-network-fundamentals)
6. [How The Web Works](#6-how-the-web-works)
7. [Attacks and Defenses](#7-attacks-and-defenses)
8. [Key takeaways](#key-takeaways)
9. [What's next](#whats-next)

---

## 1. Introduction

**Rooms:** Offensive Security Intro · Defensive Security Intro · Careers in Cyber

- **Offensive security** means breaking into systems on purpose, with permission, to find weaknesses before criminals do. Penetration testers and red teamers do this.
- **Defensive security** means preventing, detecting and responding to attacks. This includes the work of a Security Operations Centre (SOC), incident response and threat intelligence.
- Cyber security has many career paths, such as security analyst, penetration tester, incident responder and security engineer. Most need the same foundation in systems and networking.

## 2. Computer Fundamentals

**Rooms:** Inside a Computer System · Computer Types · Client-Server Basics · Virtualisation Basics · Cloud Computing Fundamentals

| Concept | Summary |
| --- | --- |
| Hardware | The CPU processes instructions, RAM holds data that is in use, and storage keeps data when the power is off. The motherboard connects everything. |
| Computer types | Desktops, laptops, servers, smartphones and embedded or IoT devices are all computers, built for different tasks. |
| Client-server | A client (such as a browser) sends a request. A server processes it and sends back a response. Most of the internet works this way. |
| Virtualisation | A hypervisor runs several virtual machines (VMs) on one physical machine, each isolated from the others. |
| Cloud computing | Computing resources rented on demand. The main models are IaaS (infrastructure), PaaS (platform) and SaaS (software). |

## 3. Operating Systems Basics

**Rooms:** Operating Systems: Introduction · Windows Basics · Linux CLI Basics · Windows CLI Basics · Operating System Security

- The **operating system** manages the hardware, processes, memory, files and users. The **kernel** is its core.
- **Windows** is mostly used through its graphical interface. It also has a command line (Command Prompt and PowerShell).
- **Linux** is often used through the command line, for example to move around the file system, read files and search through text.
- **OS security** rests on a few principles:
  - Use strong authentication.
  - Give users only the permissions they need (least privilege).
  - Keep the system updated.
  - Limit what runs on the machine.

## 4. Software Basics

**Rooms:** Data Representation · Data Encoding · Python: Simple Demo · JavaScript: Simple Demo · Database SQL Basics

- Computers store everything as **binary**. **Decimal** and **hexadecimal** are other ways to write the same values. Hexadecimal is common in security tools.
- **Encoding** converts data into another format, such as ASCII, UTF-8 or Base64. Encoding is **not** encryption: anyone can decode it.
- **Python** and **JavaScript** are two widely used languages. Python is popular for scripting and automation, and JavaScript runs in the browser.
- **SQL** reads and changes data in a database, for example with `SELECT ... FROM ... WHERE ...`. Knowing how queries work is the basis for understanding attacks such as SQL injection.

## 5. Network Fundamentals

**Rooms:** What is Networking? · Intro to LAN · OSI Model · Packets & Frames · Extending Your Network

- **Addressing:** devices are identified by an **IP address** (logical, used for routing) and a **MAC address** (physical, assigned to the network interface).
- **LAN:**
  - **Topologies** describe how devices are connected, for example star, bus or ring.
  - **Devices:** switches connect devices within a network, and routers connect networks to each other.
  - **Protocols:** DHCP hands out IP addresses automatically, and ARP links an IP address to a MAC address.
- **OSI model:** seven layers that describe how data travels across a network:

  | Layer | Name |
  | --- | --- |
  | 7 | Application |
  | 6 | Presentation |
  | 5 | Session |
  | 4 | Transport |
  | 3 | Network |
  | 2 | Data Link |
  | 1 | Physical |

- **Packets and frames:** data is split into packets (layer 3) and frames (layer 2).
  - **TCP** is reliable. It sets up a connection with the three-way handshake (SYN, SYN/ACK, ACK) before it sends data.
  - **UDP** is faster but gives no delivery guarantee.
  - **Ports** identify which service on a machine receives the data.
- **Extending a network:**
  - **Port forwarding** makes an internal service reachable from outside the network.
  - **Firewalls** allow or block traffic based on rules.
  - **VPNs** create an encrypted tunnel between networks.

## 6. How The Web Works

**Rooms:** DNS in Detail · HTTP in Detail · How Websites Work · Putting it all together

- **DNS** translates domain names into IP addresses. Common record types:

  | Record | Purpose |
  | --- | --- |
  | A / AAAA | Points a name to an IPv4 / IPv6 address |
  | CNAME | Points a name to another name |
  | MX | Mail server for the domain |
  | TXT | Free text, often used for verification and email security |

- **HTTP** is how browsers and web servers talk to each other.
  - **Requests** use methods such as `GET` (fetch data) and `POST` (send data). They carry headers, and cookies keep state between requests.
  - **Responses** come back with a status code: 2xx success, 3xx redirect, 4xx client error, 5xx server error.
  - **HTTPS** adds encryption.
- **Websites** have a front end (HTML, CSS and JavaScript in the browser) and a back end (server-side code and databases). Mistakes in either can expose sensitive data or allow injection.
- **Putting it all together:** one page request touches many parts: DNS, load balancers, CDNs, web application firewalls (WAFs), web servers and databases. Each one is a possible point of failure or attack.

## 7. Attacks and Defenses

**Rooms:** The CIA Triad · Cryptography Concepts · Become a Hacker · Become a Defender

- The **CIA triad** describes the three goals of security:
  - **Confidentiality:** only authorised people can see the data.
  - **Integrity:** the data is not changed without permission.
  - **Availability:** systems are there when they are needed.
- **Cryptography:**
  - **Symmetric encryption** uses one shared key to encrypt and decrypt.
  - **Asymmetric encryption** uses a public and private key pair.
  - **Hashing** is one-way. It is used to check integrity and to store passwords.
- **Become a Hacker** and **Become a Defender** let you see the same scenario from both sides: carrying out an attack and then detecting and responding to it.

---

## Key takeaways

- **Fundamentals first.** You can't recognise something abnormal on a system or network until you know what normal looks like.
- **The OSI model is a map.** It helps place where an attack happens, such as ARP spoofing at layer 2, IP-based attacks at layer 3, and web attacks at layer 7.
- **Encoding, hashing and encryption are different things.** Mixing them up is a common source of security mistakes.
- **Offence and defence need each other.** Understanding how an attack works makes it easier to detect.

## What's next

My route follows the TryHackMe roadmap towards the Security Analyst career track:

1. ~~Pre Security (SEC0)~~ ✅
2. **Cyber Security 101 (SEC1)**: in progress
3. **SOC Level 1 (SAL1)**: up next

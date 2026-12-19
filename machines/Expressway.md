# Expressway — HackTheBox

| | |
|---|---|
| **Plateforme** | HackTheBox |
| **OS** | Linux (hôte Ubuntu) + conteneur Docker Alpine |
| **Difficulté** | 🟢 Easy |
| **Date** | 2026-12-15 |
| **Vecteur** |  |
| **CVE** |  |
| **Tags** |  |

> Remplacer `<IP>` par l'IP de ta session (change à chaque reset). Dans les sorties ci-dessous, la cible était `10.129.238.52`.

---

## TL;DR


---

## 1. Reconnaissance

```bash
┌──(kali㉿kali)-[~/nmap/Expressway]
└─$ nmap -sC -sV -p- 10.129.238.52 
Starting Nmap 7.99 ( https://nmap.org ) at 2026-12-15 16:30 +0100
Nmap scan report for 10.129.238.52
Host is up (0.074s latency).
Not shown: 65534 closed tcp ports (reset)
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 10.0p2 Debian 8 (protocol 2.0)
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 26.52 seconds

```
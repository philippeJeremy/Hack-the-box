# Enigma — HackTheBox

| | |
| --- | --- |
| **Plateforme** | HackTheBox |
| **OS** | <Linux |
| **Difficulté** | 🟢 Easy |
| **Date** | <AAAA-MM-JJ> |
| **Vecteur** | |
| **CVE** | |
| **Tags** |  |

---

## TL;DR

<La chaîne complète en 2-3 phrases, de la recon au root. C'est le résumé que tu reliras avant l'entretien.>

**<recon> → <foothold : comment on entre, en tant que quel utilisateur> → <privesc : comment on passe root/SYSTEM>.**

---

## 1. Reconnaissance

```bash
┌──(kali㉿kali)-[~/nmap/Enigma]
└─$ nmap -sC -sV -p- 10.129.140.106
Starting Nmap 7.99 ( https://nmap.org ) at 2026-11-02 22:00 +0100
Nmap scan report for 10.129.140.106
Host is up (0.058s latency).
Not shown: 65522 closed tcp ports (reset)
PORT      STATE SERVICE  VERSION
22/tcp    open  ssh      OpenSSH 9.6p1 Ubuntu 3ubuntu13.16 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey: 
|   256 0c:4b:d2:76:ab:10:06:92:05:dc:f7:55:94:7f:18:df (ECDSA)
|_  256 2d:6d:4a:4c:ee:2e:11:b6:c8:90:e6:83:e9:df:38:b0 (ED25519)
80/tcp    open  http     nginx 1.24.0 (Ubuntu)
|_http-title: Did not follow redirect to http://enigma.htb/
|_http-server-header: nginx/1.24.0 (Ubuntu)
110/tcp   open  pop3     Dovecot pop3d
|_ssl-date: TLS randomness does not represent time
| ssl-cert: Subject: commonName=enigma
| Subject Alternative Name: DNS:enigma
| Not valid before: 2026-02-18T20:33:33
|_Not valid after:  2036-02-16T20:33:33
|_pop3-capabilities: SASL UIDL PIPELINING STLS AUTH-RESP-CODE CAPA TOP RESP-CODES
111/tcp   open  rpcbind  2-4 (RPC #100000)
| rpcinfo: 
|   program version    port/proto  service
|   100000  2,3,4        111/tcp   rpcbind
|   100000  2,3,4        111/udp   rpcbind
|   100000  3,4          111/tcp6  rpcbind
|   100000  3,4          111/udp6  rpcbind
|   100003  3,4         2049/tcp   nfs
|   100003  3,4         2049/tcp6  nfs
|   100005  1,2,3      38653/udp   mountd
|   100005  1,2,3      39050/udp6  mountd
|   100005  1,2,3      56893/tcp6  mountd
|   100005  1,2,3      60493/tcp   mountd
|   100021  1,3,4      33897/tcp   nlockmgr
|   100021  1,3,4      34179/tcp6  nlockmgr
|   100021  1,3,4      36329/udp   nlockmgr
|   100021  1,3,4      54650/udp6  nlockmgr
|   100024  1          37351/tcp   status
|   100024  1          45467/tcp6  status
|   100024  1          56044/udp6  status
|   100024  1          56340/udp   status
|   100227  3           2049/tcp   nfs_acl
|_  100227  3           2049/tcp6  nfs_acl
143/tcp   open  imap     Dovecot imapd (Ubuntu)
|_imap-capabilities: more have listed ID LOGINDISABLEDA0001 post-login SASL-IR IDLE capabilities ENABLE LITERAL+ Pre-login LOGIN-REFERRALS OK STARTTLS IMAP4rev1
|_ssl-date: TLS randomness does not represent time
| ssl-cert: Subject: commonName=enigma
| Subject Alternative Name: DNS:enigma
| Not valid before: 2026-02-18T20:33:33
|_Not valid after:  2036-02-16T20:33:33
993/tcp   open  ssl/imap Dovecot imapd (Ubuntu)
|_imap-capabilities: more have ID listed post-login AUTH=PLAINA0001 IDLE capabilities ENABLE LITERAL+ Pre-login LOGIN-REFERRALS OK IMAP4rev1 SASL-IR
|_ssl-date: TLS randomness does not represent time
| ssl-cert: Subject: commonName=enigma
| Subject Alternative Name: DNS:enigma
| Not valid before: 2026-02-18T20:33:33
|_Not valid after:  2036-02-16T20:33:33
995/tcp   open  ssl/pop3 Dovecot pop3d
|_ssl-date: TLS randomness does not represent time
| ssl-cert: Subject: commonName=enigma
| Subject Alternative Name: DNS:enigma
| Not valid before: 2026-02-18T20:33:33
|_Not valid after:  2036-02-16T20:33:33
|_pop3-capabilities: SASL(PLAIN) UIDL PIPELINING USER AUTH-RESP-CODE CAPA TOP RESP-CODES
2049/tcp  open  nfs_acl  3 (RPC #100227)
33897/tcp open  nlockmgr 1-4 (RPC #100021)
37351/tcp open  status   1 (RPC #100024)
59731/tcp open  mountd   1-3 (RPC #100005)
60493/tcp open  mountd   1-3 (RPC #100005)
60783/tcp open  mountd   1-3 (RPC #100005)
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 38.55 seconds

                                                               
```

Ports notables :

| Port | Service | Version | Piste |
| --- | --- | --- | --- |
| | | | |


```bash
# Web    : whatweb / gobuster / ffuf, robots.txt, en-têtes
# SMB    : nxc smb <IP> -u '' -p '' --shares ; enum4linux-ng -A <IP>
# autre  : ...
```

---

## 2. Accès initial (foothold)

**Vecteur :** <injection / creds trouvés / upload / exploit web / …>

```bash
┌──(kali㉿kali)-[~/nmap/Enigma]
└─$ gobuster dir -u http://enigma.htb/ -w /usr/share/wordlists/dirb/common.txt
===============================================================
Gobuster v3.8.2
by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
===============================================================
[+] Url:                     http://enigma.htb/
[+] Method:                  GET
[+] Threads:                 10
[+] Wordlist:                /usr/share/wordlists/dirb/common.txt
[+] Negative Status codes:   404
[+] User Agent:              gobuster/3.8.2
[+] Timeout:                 10s
===============================================================
Starting gobuster in directory enumeration mode
===============================================================
index.html           (Status: 200) [Size: 31133]
Progress: 4613 / 4613 (100.00%)
===============================================================
Finished
===============================================================


┌──(kali㉿kali)-[~/nmap/Enigma]
└─$ gobuster vhost -u http://enigma.htb -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt --append-domain
===============================================================
Gobuster v3.8.2
by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
===============================================================
[+] Url:                       http://enigma.htb
[+] Method:                    GET
[+] Threads:                   10
[+] Wordlist:                  /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt
[+] User Agent:                gobuster/3.8.2
[+] Timeout:                   10s
[+] Append Domain:             true
[+] Exclude Hostname Length:   false
===============================================================
Starting gobuster in VHOST enumeration mode
===============================================================
Progress: 4989 / 4989 (100.00%)
===============================================================
Finished
===============================================================


┌──(kali㉿kali)-[~/nmap/Enigma]
└─$ showmount -e 10.129.140.106
Export list for 10.129.140.106:
/srv/nfs/onboarding *
                                                                                                       
┌──(kali㉿kali)-[~/nmap/Enigma]
└─$ sudo mkdir -p /mnt/enigma

┌──(kali㉿kali)-[/mnt/enigma]
└─$ ls -la /mnt/enigma                                       
total 12
drwxr-xr-x 2 root root 4096 19 févr.  2026 .
drwxr-xr-x 3 root root 4096  2 nov.  22:09 ..
-rw-r--r-- 1 root root 1751 19 févr.  2026 New_Employee_Access.pdf
                                                                                                       
┌──(kali㉿kali)-[/mnt/enigma]
└─$ ls -ln /mnt/enigma
total 4
-rw-r--r-- 1 0 0 1751 19 févr.  2026 New_Employee_Access.pdf

```
Webmail Access
URL:http://mail001.enigma.htb
Username:kevin
Password:Enigma2024!

```bash
┌──(kali㉿kali)-[/mnt/enigma]
└─$ echo '10.129.140.106 mail001.enigma.htb' | sudo tee -a /etc/hosts
10.129.140.106 mail001.enigma.htb


┌──(kali㉿kali)-[/mnt/enigma]
└─$ ssh kevin@10.129.140.106
The authenticity of host '10.129.140.106 (10.129.140.106)' can't be established.
ED25519 key fingerprint is: SHA256:OZNUeTZ9jastNKKQ1tFXatbeOZzSFg5Dt7nhwhjorR0
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '10.129.140.106' (ED25519) to the list of known hosts.
kevin@10.129.140.106: Permission denied (publickey).
                                                       
```

---
Roundcube Webmail 1.6.16

Copyright © 2005-2025, The Roundcube Dev Team

This program is free software; you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.
Some exceptions for skins & plugins apply.
Installed plugins
Plugin	Version	License	Source
archive	3.5	GPL-3.0+	
filesystem_attachments	1.0	GPL-3.0+	
jqueryui	1.13.2	GPL-3.0+	
zipdownload	3.4	GPL-3.0+

---

- Sarah à le même mot de passe 

 Re: OpenSTAManager Access Request
Contact photo
From it@enigma.htb on 2026-02-19 11:22
Details Headers
Hi Sarah,

Apologies for the delay. I have provisioned your access. Please find the details below:

URL: http://support_001.enigma.htb
Username: admin
Password: Ne3s4rtars78s

Note: I will create a dedicated account for you shortly, for now you can use the admin account to get started.

Regards,
IT Support
Enigma Corp



You can use the toke for enter at the API of management software and for visualize the calendar on external applications.

Personal Token: 9ypNtDz1PgUPvXku9psL5wfr8pswjB67

URL of the API: http://support_001.enigma.htb/api/?token=9ypNtDz1PgUPvXku9psL5wfr8pswjB67

https://github.com/advisories/GHSA-25fp-8w8p-mx36


**Flag user :** `<chemin>` (non publié — règle HTB)

> Fuite d'info ≠ exploitation : bien distinguer ce qui donne un shell de ce qui donne juste de la lecture.

---

## 3. Énumération post-accès

Dérouler la checklist AVANT d'escalader (voir fiches `linux-privesc` / `windows-privesc`).

```bash
# Linux
sudo -l ; id ; find / -perm -4000 -type f 2>/dev/null ; getcap -r / 2>/dev/null
# transférer et lancer linPEAS / pspy

# Windows
whoami /priv ; whoami /all
# transférer et lancer winPEAS / PowerUp ; Seatbelt
```

Ce que l'énumération révèle : <la piste retenue et pourquoi>

---

## 4. Élévation de privilèges

**Piste :** <sudo GTFOBins / SUID / cron / SeImpersonate-Potato / service mal configuré / kernel / AS-REP → DCSync …>

```bash
# commandes exactes de la privesc
```

**Résultat :** `<root / nt authority\system>`

```bash
id    # ou : whoami  → uid=0(root) / nt authority\system
```

**Flag root :** `<chemin>` (non publié)

> Pourquoi cette piste fonctionne (le mécanisme, pas juste la commande) :
> <explication — c'est ça qu'on te demandera à l'oral>

---

## 5. (si AD) Chaîne Active Directory

```
énumération → BloodHound (chemin) → attaque (AS-REP/Kerberoast/ACL) → DCSync → DA
```
- Chemin BloodHound retenu : <...>
- Requête / outil : <impacket-GetNPUsers / GetUserSPNs / secretsdump …>

---

## 6. Remédiation

- <correctif 1 — concret, orienté défense>
- <correctif 2>
- <durcissement transverse : moindre privilège, MAJ, politique MDP, segmentation…>

---

## 7. Leçons

- <ce que cette machine apprend de neuf par rapport aux précédentes>
- <piège rencontré / temps passé / ce que je referais différemment>
- <technique à ajouter à une cheatsheet ?>

---

## Références

- CVE — <lien NVD>
- <write-up officiel HTB / 0xdf / autre>
- Fiche(s) outil liée(s) : [<outil>](../outils/<outil>.md)

# Darkness — HackTheBox

| | |
|---|---|
| **Plateforme** | HackTheBox |
| **OS** | Windows |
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
┌──(kali㉿kali)-[~/nmap/spindle]
└─$ nmap -sV -sC <IP>                                       

Starting Nmap 7.99 ( https://nmap.org ) at 2026-12-14 11:15 +0100
Nmap scan report for <IP> 
Host is up (0.086s latency).
Not shown: 987 filtered tcp ports (no-response)
PORT     STATE SERVICE       VERSION
53/tcp   open  domain        Simple DNS Plus
80/tcp   open  http          Microsoft IIS httpd 10.0
|_http-title: Did not follow redirect to http://darkness.htb/
|_http-server-header: Microsoft-IIS/10.0
88/tcp   open  kerberos-sec  Microsoft Windows Kerberos (server time: 2026-12-14 18:15:43Z)
135/tcp  open  msrpc         Microsoft Windows RPC
139/tcp  open  netbios-ssn   Microsoft Windows netbios-ssn
389/tcp  open  ldap          Microsoft Windows Active Directory LDAP (Domain: DARKNESS.HTB, Site: Default-First-Site-Name)
|_ssl-date: TLS randomness does not represent time
| ssl-cert: Subject: 
| Subject Alternative Name: DNS:DC01.DARKNESS.HTB, DNS:DARKNESS.HTB, DNS:DARKNESS
| Not valid before: 2026-11-26T02:45:45
|_Not valid after:  2106-11-26T02:45:45
445/tcp  open  microsoft-ds?
464/tcp  open  kpasswd5?
593/tcp  open  ncacn_http    Microsoft Windows RPC over HTTP 1.0
636/tcp  open  ssl/ldap      Microsoft Windows Active Directory LDAP (Domain: DARKNESS.HTB, Site: Default-First-Site-Name)
| ssl-cert: Subject: 
| Subject Alternative Name: DNS:DC01.DARKNESS.HTB, DNS:DARKNESS.HTB, DNS:DARKNESS
| Not valid before: 2026-11-26T02:45:45
|_Not valid after:  2106-11-26T02:45:45
|_ssl-date: TLS randomness does not represent time
3268/tcp open  ldap          Microsoft Windows Active Directory LDAP (Domain: DARKNESS.HTB, Site: Default-First-Site-Name)
| ssl-cert: Subject: 
| Subject Alternative Name: DNS:DC01.DARKNESS.HTB, DNS:DARKNESS.HTB, DNS:DARKNESS
| Not valid before: 2026-11-26T02:45:45
|_Not valid after:  2106-11-26T02:45:45
|_ssl-date: TLS randomness does not represent time
3269/tcp open  ssl/ldap      Microsoft Windows Active Directory LDAP (Domain: DARKNESS.HTB, Site: Default-First-Site-Name)
|_ssl-date: TLS randomness does not represent time
| ssl-cert: Subject: 
| Subject Alternative Name: DNS:DC01.DARKNESS.HTB, DNS:DARKNESS.HTB, DNS:DARKNESS
| Not valid before: 2026-11-26T02:45:45
|_Not valid after:  2106-11-26T02:45:45
5985/tcp open  http          Microsoft HTTPAPI httpd 2.0 (SSDP/UPnP)
|_http-title: Not Found
|_http-server-header: Microsoft-HTTPAPI/2.0
Service Info: Host: DC01; OS: Windows; CPE: cpe:/o:microsoft:windows

Host script results:
| smb2-security-mode: 
|   3.1.1: 
|_    Message signing enabled and required
| smb2-time: 
|   date: 2026-12-14T18:16:25
|_  start_date: N/A
|_clock-skew: 7h59m59s

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 95.88 seconds

```

| Port | Service | Signale |
| --- | --- | --- |
| 53 | DNS | contrôleur de domaine |
| 80 | http | web |
| 88 | Kerberos | authentification AD |
| 135/139/445 | RPC/SMB | énumération, partages |
| 389/3268 | LDAP/GC | annuaire |
| 464 | kpasswd | changement de mot de passe Kerberos |


- quelques test rien de concluant
```bash
┌──(kali㉿kali)-[~/nmap/spindle]
└─$ nxc smb 10.129.1.125   
SMB         10.129.1.125    445    DC01             [*] Windows 11 / Server 2025 Build 26100 x64 (name:DC01) (domain:DARKNESS.HTB) (signing:True) (SMBv1:None) (Null Auth:True)
```

- Contôleur de domaine: hote DC01, domaine DARKNESS.HTB, windows server 2025.
- Signing:True pas de relais NTLM vers SMB sur cette machine.
- SMBv1:None: Pas d'EternelBlue ni ce genres de veilles failles.
- Null Auth:True: c'est la piste à creuser en premier. La session anonyme est acceptée.

```bash
┌──(kali㉿kali)-[~/nmap/spindle]
└─$ nxc smb 10.129.1.125 -u '' -p '' --shares
SMB         10.129.1.125    445    DC01             [*] Windows 11 / Server 2025 Build 26100 x64 (name:DC01) (domain:DARKNESS.HTB) (signing:True) (SMBv1:None) (Null Auth:True)
SMB         10.129.1.125    445    DC01             [+] DARKNESS.HTB\: 
SMB         10.129.1.125    445    DC01             [-] Error enumerating shares: STATUS_ACCESS_DENIED
                                                                                                       
┌──(kali㉿kali)-[~/nmap/spindle]
└─$ nxc smb 10.129.1.125 -u 'guest' -p '' --shares
SMB         10.129.1.125    445    DC01             [*] Windows 11 / Server 2025 Build 26100 x64 (name:DC01) (domain:DARKNESS.HTB) (signing:True) (SMBv1:None) (Null Auth:True)
SMB         10.129.1.125    445    DC01             [-] Connection Error: The NETBIOS connection with the remote host timed out.
                                                                                                       
┌──(kali㉿kali)-[~/nmap/spindle]
└─$ nxc smb 10.129.1.125 -u '' -p '' --users --rid-brute
SMB         10.129.1.125    445    DC01             [*] Windows 11 / Server 2025 Build 26100 x64 (name:DC01) (domain:DARKNESS.HTB) (signing:True) (SMBv1:None) (Null Auth:True)
SMB         10.129.1.125    445    DC01             [+] DARKNESS.HTB\: 
SMB         10.129.1.125    445    DC01             [-] Error connecting: LSAD SessionError: code: 0xc0000022 - STATUS_ACCESS_DENIED - {Access Denied} A process has requested access to an object but has not been granted those access rights.
                                                                                                       
┌──(kali㉿kali)-[~/nmap/spindle]
└─$ nxc ldap 10.129.1.125 -u '' -p '' --users
LDAP        10.129.1.125    389    DC01             [*] Windows 11 / Server 2025 Build 26100 (name:DC01) (domain:DARKNESS.HTB) (signing:Enforced) (channel binding:When Supported) 
LDAP        10.129.1.125    389    DC01             [+] DARKNESS.HTB\: 
LDAP        10.129.1.125    389    DC01             [*] Enumerated 0 domain users: DARKNESS.HTB
LDAP        10.129.1.125    389    DC01             -Username-                    -Last PW Set-       -BadPW-  -Description-                                                                                  
                                                                                                       
┌──(kali㉿kali)-[~/nmap/spindle]
└─$ nxc ldap 10.129.1.125 -u '' -p '' --users
LDAP        10.129.1.125    389    DC01             [*] Windows 11 / Server 2025 Build 26100 (name:DC01) (domain:DARKNESS.HTB) (signing:Enforced) (channel binding:When Supported) 
LDAP        10.129.1.125    389    DC01             [+] DARKNESS.HTB\: 
LDAP        10.129.1.125    389    DC01             [*] Enumerated 0 domain users: DARKNESS.HTB
LDAP        10.129.1.125    389    DC01             -Username-                    -Last PW Set-       -BadPW-  -Description-               
```

- direction le site web on trouve Lauren Dustiness.
- utilisation de username-anarchy.

```bash
┌──(kali㉿kali)-[~/nmap/spindle]
└─$ git clone https://github.com/urbanadventurer/username-anarchy.git
Clonage dans 'username-anarchy'...
remote: Enumerating objects: 448, done.
remote: Counting objects: 100% (62/62), done.
remote: Compressing objects: 100% (49/49), done.
remote: Total 448 (delta 29), reused 32 (delta 9), pack-reused 386 (from 1)
Réception d'objets: 100% (448/448), 16.79 MiO | 2.58 MiO/s, fait.
Résolution des deltas: 100% (156/156), fait.
```
```bash
echo "Lauren Dustiness" > noms.txt username-anarchy -i noms.txt > users.txt
```
- suivi de kerbrute.

```bash
wget https://github.com/ropnop/kerbrute/releases/latest/download/kerbrute_linux_amd64 -O kerbrute
chmod +x kerbrute && sudo mv kerbrute /usr/local/bin/
```
```bash
┌──(kali㉿kali)-[~/nmap/spindle]
└─$ kerbrute userenum -d DARKNESS.HTB --dc 10.129.1.125 username-anarchy/users.txt

    __             __               __     
   / /_____  _____/ /_  _______  __/ /____ 
  / //_/ _ \/ ___/ __ \/ ___/ / / / __/ _ \
 / ,< /  __/ /  / /_/ / /  / /_/ / /_/  __/
/_/|_|\___/_/  /_.___/_/   \__,_/\__/\___/                                        

Version: v1.0.3 (9dad6e1) - 12/14/26 - Ronnie Flathers @ropnop

2026/12/14 11:51:09 >  Using KDC(s):
2026/12/14 11:51:09 >   <IP:88>

2026/12/14 11:51:09 >  [+] VALID USERNAME:       l.dustiness@DARKNESS.HTB
2026/12/14 11:51:09 >  Done! Tested 15 usernames (1 valid) in 0.517 seconds
```
```bash
┌──(kali㉿kali)-[~/nmap/spindle]
└─$ impacket-GetNPUsers  DARKNESS.HTB/l.dustiness -no-pass -dc-ip <IP>
Impacket v0.14.0.dev0 - Copyright Fortra, LLC and its affiliated companies 

[*] Getting TGT for l.dustiness
[-] User l.dustiness doesn't have UF_DONT_REQUIRE_PREAUTH set
```
- UF_DONT_REQUIRE_PREAUTH: le compte n'est pas roastable.
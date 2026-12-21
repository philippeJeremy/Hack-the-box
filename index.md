# Index des fiches et des cours

Cette page sert à **retrouver vite la bonne fiche**. Les write-ups des machines sont listés dans le [README](README.md#machines).

- **`outils/`** : le *comment*. Une fiche par outil ou technique, avec les commandes prêtes à copier, des recettes, la remédiation et ce qu'il faut savoir expliquer à l'oral.
- **`cours/`** : le *pourquoi*. Un module par grand sujet, à lire au calme. Sommaire : [`cours/index.md`](cours/index.md).

> ⚠️ Uniquement sur des labs et des plateformes autorisées (HackTheBox, TryHackMe, Root-Me, PortSwigger Academy). En mission : autorisation écrite, périmètre défini, actions tracées. Sinon, art. 323-1 du Code pénal.

---

## Les fiches outils, par phase

### 1. Reconnaissance et énumération

| Fiche | En une ligne | Cours |
| --- | --- | --- |
| [nmap](outils/nmap.md) | Découverte d'hôtes, scan de ports et de services, scripts NSE | 1, 2 |
| [smb](outils/smb.md) | Énumération SMB avec NetExec, partages, pass-the-hash, relais NTLM | 2, 5 |
| [gobuster](outils/gobuster.md) | Brute force de dossiers, vhosts et sous-domaines | 2, 3 |

### 2. Web

| Fiche | En une ligne | Cours |
| --- | --- | --- |
| [burp](outils/burp.md) | Proxy, Repeater, Intruder, OWASP Top 10 | 3 |
| [sqlmap](outils/sqlmap.md) | Injection SQL automatisée : détection, dump, CSRF, `--os-shell` | 3 |
| [jenkins](outils/jenkins.md) | CVE-2024-23897, Script Console, déchiffrement des secrets (vu sur Builder) | 3, 4 |

### 3. Exploitation

| Fiche | En une ligne | Cours |
| --- | --- | --- |
| [searchsploit](outils/searchsploit.md) | Trouver, lire et adapter un exploit public | 4 |
| [metasploit](outils/metasploit.md) | Framework, msfvenom, Meterpreter, pivot | 4 |
| [reverse-shells](outils/reverse-shells.md) | One-liners reverse et bind, stabilisation du TTY | 4 |
| [impacket](outils/impacket.md) | Exécution distante, secretsdump, Kerberos, relais | 4, 5 |
| [hashcat](outils/hashcat.md) | Modes, règles, masques : casser ce qu'on récupère | 4, 5 |

### 4. Active Directory

| Fiche | En une ligne | Cours |
| --- | --- | --- |
| [bloodhound](outils/bloodhound.md) | Cartographie AD, chemins d'attaque, requêtes Cypher | 5 |
| [ad-attacks](outils/ad-attacks.md) | Kerberoasting, AS-REP, DCSync, ADCS, avec la remédiation | 5 |
| [ad-memo](outils/ad-memo.md) | **Mémo AD consolidé** : toute la chaîne de commandes, prête à copier | 5 |
| [ldap-shell](outils/ldap-shell.md) | Pass-the-Cert et relais LDAP : modifier l'annuaire (groupes, RBCD, ACL) (vu sur Authority) | 5 |
| [rhel-idm](outils/rhel-idm.md) | FreeIPA / Red Hat IdM, l'équivalent de l'AD côté Linux | 11 |

### 5. Élévation de privilèges

| Fiche | En une ligne | Cours |
| --- | --- | --- |
| [linux-privesc](outils/linux-privesc.md) | Checklist Linux : sudo, SUID, cron, capabilities | 6 |
| [windows-privesc](outils/windows-privesc.md) | Checklist Windows : jetons, services, tâches planifiées | 6 |
| [gtfobins](outils/gtfobins.md) | Binaires détournables via sudo, SUID ou capabilities | 6 |
| [lire-peas](outils/lire-peas.md) | Lire une sortie linPEAS / winPEAS sans se noyer | 6 |
| [mysql-udf](outils/mysql-udf.md) | `root` MySQL + privilège `FILE` → UDF `sys_eval` → exécution de commandes (vu sur Touch) | 4, 6 |
| [telnetd-login-injection](outils/telnetd-login-injection.md) | telnetd + `login -f` : injection d'argument (CVE-2026-24061) → root (vu sur Orion) | 6 |

### 6. Post-exploitation et mouvement latéral

| Fiche | En une ligne | Cours |
| --- | --- | --- |
| [pivoting](outils/pivoting.md) | Tunnels SSH, SOCKS, proxychains, chisel, ligolo-ng | 7 |
| [file-transfer](outils/file-transfer.md) | Déposer un outil ou exfiltrer : HTTP, SMB, certutil, nc, scp | 4, 7 |

### 7. Environnements d'entreprise

| Fiche | En une ligne | Cours |
| --- | --- | --- |
| [citrix](outils/citrix.md) | Énumération et sortie d'un environnement Citrix | 13 |
| [kiosk-breakout](outils/kiosk-breakout.md) | Sortir d'un kiosque Windows ou d'un RDP bridé (`Ctrl+O` → cmd.exe) (vu sur Touch) | 13 |
| [kubernetes](outils/kubernetes.md) | Énumération et abus d'un cluster Kubernetes | 12 |

### Transverse et défense

| Fiche | En une ligne | Cours |
| --- | --- | --- |
| [commandes-utiles](outils/commandes-utiles.md) | Réflexes Linux et Windows : chercher un fichier, lire, réseau, droits | tous |
| [wazuh-sysmon](outils/wazuh-sysmon.md) | Lab SIEM maison pour voir la trace de ses propres attaques | 9 |

---

## Chaînes de lecture

Les fiches se suivent. Pour un type de test, lire dans cet ordre :

| Situation | Enchaînement |
| --- | --- |
| Test interne Active Directory | nmap → smb → bloodhound → ad-attacks → ad-memo → impacket → hashcat |
| Exploitation d'un service | nmap → searchsploit → metasploit ou reverse-shells → lire-peas → linux-privesc ou windows-privesc (+ gtfobins) |
| Application web | nmap → gobuster → burp → sqlmap |
| Sur toutes les machines | commandes-utiles + file-transfer |

---

## Fiches à écrire

- **ffuf** : fuzzing web avancé (cours 3)
- **john** : extraction de hashes (`*2john`), en complément de hashcat
- **adcs** : ESC1 à ESC16 dans une seule fiche (aujourd'hui réparti entre ad-memo, Escape, Certified et Authority)
- **wireshark** : analyse de trafic (cours 1)
- **mitre-attack** : correspondance des techniques pour le rapport (cours 8)

---

## Où s'entraîner légalement

TryHackMe (guidé), HackTheBox (réaliste, Pro Labs AD), Root-Me (français, bien vu des recruteurs), PortSwigger Web Security Academy (web, gratuit), et un lab GOAD local pour l'AD.

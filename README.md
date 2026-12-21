# pentest-notes

Mes notes de remise à niveau en pentest offensif : des **write-ups de machines HackTheBox**, des **fiches outils** prêtes à l'emploi et un **cours** par module.

> ⚠️ **Aucun flag n'est publié** (règle HackTheBox). Les write-ups décrivent la méthode et le raisonnement, pas les réponses.
> Tous les tests sont faits sur des environnements autorisés (plateformes légales, labs personnels). Hors cadre contractuel, un test d'intrusion est une infraction (art. 323-1 du Code pénal).

---

## Par où commencer

| Je veux… | Aller à |
| --- | --- |
| Lire le write-up d'une machine | le tableau [Machines](#machines) ci-dessous |
| Retrouver une commande ou un outil | [`index.md`](index.md) : toutes les fiches `outils/`, classées par phase |
| Réviser un sujet de fond | [`cours/index.md`](cours/index.md) : 13 modules, du réseau à Citrix |
| Démarrer une nouvelle machine | copier [`machines/_TEMPLATE.md`](machines/_TEMPLATE.md) |

---

## Avancement

- **26 machines terminées** (user + root) et un lab AD local (GOAD)
- **6 machines en cours**, gardées en local tant qu'elles ne sont pas finies
- Objectif : **30 machines** avec des notes complètes

---

## Machines

Chaque write-up suit le même plan, celui d'un rapport d'audit :
**reconnaissance → accès initial → énumération → élévation de privilèges → remédiation → leçons**.

### Bloc 1 : une CVE, un accès direct

| Machine | OS | Diff. | Chaîne d'attaque |
| --- | --- | --- | --- |
| [Lame](machines/Lame.md) | Linux | 🟢 Easy | Samba `username map script` (CVE-2007-2447) → root |
| [Legacy](machines/Legacy.md) | Windows XP | 🟢 Easy | SMB MS08-067 (CVE-2008-4250) → SYSTEM |
| [Blue](machines/Blue.md) | Windows 7 | 🟢 Easy | EternalBlue MS17-010 (CVE-2017-0143) → SYSTEM |
| [Netmon](machines/Netmon.md) | Windows Server 2016 | 🟢 Easy | Fuite de config par FTP → RCE PRTG (CVE-2018-9276) |

### Bloc 2 : accès utilisateur, puis élévation de privilèges

| Machine | OS | Diff. | Chaîne d'attaque |
| --- | --- | --- | --- |
| [Shocker](machines/Shocker.md) | Linux | 🟢 Easy | Shellshock sur un CGI → `sudo perl` (GTFOBins) |
| [Optimum](machines/Optimum.md) | Windows | 🟢 Easy | HFS 2.3 RCE (CVE-2014-6287) → noyau MS16-032 |
| [Cap](machines/Cap.md) | Linux | 🟢 Easy | IDOR → identifiants dans un `.pcap` → capability `setuid` |

### Bloc 3 : Active Directory

| Machine | OS | Diff. | Chaîne d'attaque |
| --- | --- | --- | --- |
| [Forest](machines/Forest.md) | Windows (DC) | 🟢 Easy | AS-REP roasting → BloodHound → DCSync |
| [Sauna](machines/Sauna.md) | Windows (DC) | 🟢 Easy | AS-REP roasting → identifiants autologon → DCSync |
| [Active](machines/Active.md) | Windows (DC) | 🟢 Easy | GPP `cpassword` → Kerberoasting du compte Administrator |
| [Support](machines/Support.md) | Windows (DC) | 🟢 Easy | `.exe` .NET décompilé → fuite LDAP → RBCD → admin |
| [Timelapse](machines/Timelapse.md) | Windows (DC) | 🟢 Easy | `.pfx` cassé → WinRM par certificat → lecture LAPS |
| [Cascade](machines/Cascade.md) | Windows (DC) | 🟡 Medium | Fuite LDAP → déchiffrement .NET → AD Recycle Bin |
| [Resolute](machines/Resolute.md) | Windows (DC) | 🟡 Medium | Password spraying → identifiants dans des notes → DnsAdmins (DLL) |
| [Certified](machines/Certified.md) | Windows (DC) | 🟡 Medium | Chaîne d'ACL → shadow credentials → ADCS ESC9 |
| [Escape](machines/Escape.md) | Windows (DC) | 🟡 Medium | Coercition MSSQL (`xp_dirtree`) → NetNTLMv2 → ADCS ESC1 |
| [Authority](machines/Authority.md) | Windows (DC) | 🟡 Medium | Ansible Vault → faux serveur LDAP → ESC1 → Pass-the-Cert |
| [Blackfield](machines/Blackfield.md) | Windows (DC) | 🔴 Hard | AS-REP roasting → ForceChangePassword → dump LSASS → SeBackupPrivilege |

### Bloc 4 : du web au système

| Machine | OS | Diff. | Chaîne d'attaque |
| --- | --- | --- | --- |
| [Codify](machines/Codify.md) | Linux | 🟢 Easy | Évasion de sandbox vm2 → bcrypt → script sudo (glob bash) |
| [Usage](machines/Usage.md) | Linux | 🟢 Easy | SQLi Laravel → upload (CVE-2023-24249) → `sudo 7z` wildcard |
| [GreenHorn](machines/GreenHorn.md) | Linux | 🟢 Easy | Fuite de source Gitea → RCE Pluck (CVE-2024-9405) → Depix |
| [Orion](machines/Orion.md) | Linux | 🟢 Easy | Craft CMS (CVE-2025-32432) → `.env` → telnetd `login -f` (CVE-2026-24061) |
| [TwoMillion](machines/TwoMillion.md) | Linux | 🟢 Easy | Code d'invitation → API admin → injection de commande → OverlayFS (CVE-2023-0386) |
| [DoubleTake](machines/DoubleTake.md) | Linux + Docker | 🟢 Easy | Bypass SSH musl → identifiants Firefox → évasion Docker (`docker cp`) |
| [Builder](machines/Builder.md) | Linux | 🟡 Medium | Jenkins (CVE-2024-23897) → Script Console → clé SSH root |
| [Touch](machines/Touch.md) | Windows | 🟡 Medium | Fuite API → RDP → évasion de kiosque → UDF MySQL `sys_eval` |

### En cours

Les fiches des machines pas encore terminées restent en local (dossier `No push/`) jusqu'à ce qu'elles soient finies et que la machine soit retirée : Connected (user obtenu, root en cours), Enigma, Darkness, Kobold, Expressway et Spindle.

---

## Organisation du dépôt

```
pentest-notes/
├── README.md        ← cette page : présentation et liste des machines
├── index.md         ← index des fiches outils et des cours
├── machines/        ← un write-up par machine (+ _TEMPLATE.md, captures d'écran)
├── outils/          ← 29 fiches outils / techniques (le « comment »)
└── cours/           ← 13 modules de cours (le « pourquoi »), avec leur propre index
```

Restent en local, hors dépôt (voir `.gitignore`) : le dossier `No push/` (roadmap, formation, notes du lab GOAD et machines en cours) et l'entraînement à l'oral.

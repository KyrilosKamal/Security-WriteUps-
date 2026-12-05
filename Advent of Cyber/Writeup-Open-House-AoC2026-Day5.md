# Advent of Cyber 2026 — Day 5: "Open House" (OSINT)

**Room:** https://tryhackme.com/room/osint-aoc2026-ux3m6ejgdy
**Account:** Hackth3Path · **Solved:** Sat 2026-12-05, 18:01–18:24 EET, in Kyrillos's signed-in Chrome
**Result:** Room completed: **100%** — 3/3 tasks, **24 points**, **streak 5**, **5 of 24 Advent rooms** completed, 1 Advent of Cyber Ticket earned. Silver League rank 14, 422 total points.
**Flag:** none — this room has no `THM{...}` flag. TryHackMe's own debrief describes the win as *"flag-free username attribution via metadata."*

---

## Scenario

Every personalised phishing email in Wareville started with information somebody left out in the open. McSkidy retraces the attacker's homework: no hacking, no stolen data — just reading what the town itself published. The target is the Wareville Gazette's public website, hosted on the lab machine.

**Machines used**
- Lab / target machine: `AoC.2026.D5.v.1.2` — **10.114.181.160**
- AttackBox: **10.114.102.14** (kept for 7 days after completion)

During the run the AttackBox split view showed "Connection Lost" once (~18:06–18:13 EET); pressing **Reconnect** restored the session with the full terminal history intact — no page refresh was needed.

---

## Recon (from the AttackBox terminal)

### nmap — service scan

```
nmap -sV 10.114.181.160
```

| Port | Service | Version |
|---|---|---|
| 22/tcp | SSH | OpenSSH 9.6p1 Ubuntu |
| 80/tcp | HTTP | Apache httpd 2.4.58 (Ubuntu) |
| 5901/tcp | VNC | VNC protocol 3.8 |

997 ports closed, host up, OS: Linux. (Nmap 7.94SVN, ~7 seconds.)

![Room page — Task 1 complete, Task 2 open, target machine IP shown](Open-House-Day5-screenshots/01-room-tasks.png)

### gobuster — directory enumeration

```
gobuster dir -u http://10.114.181.160 -w /usr/share/wordlists/dirb/common.txt
```

Key findings (4,615-word list):

- `/archive` → 301
- `/assets` → 301
- `/index.html` → 200
- `/robots.txt` → 200 (43 bytes)
- `/.hta`, `/.htaccess`, `/.htpasswd`, `/server-status` → 403

TryHackMe's debrief confirmed this step: *"Hidden archive path discovered via directory enumeration!"*

---

## Task 1 — Everybody Got the Same Email

Introduction to the scenario and the OSINT concept: an attacker's first move is usually to sit and read — an astonishing amount of information about people and organisations sits in plain sight. No question; completed with **Mark as complete**.

## Task 2 — Looking Up Wareville

Working from the Gazette's public site on the target machine:

**Q1. What is the name of the file that tells search engines which pages to skip?**
Reading the file gobuster found at the web root:

```
cat robots.txt        # → Disallow: /archive/
```

**Answer: `robots.txt`** ✔

**Q2. Which username is stored in the report's metadata?**
The disallowed `/archive/` path held `WarevilleGazetteAnnualReport2025.pdf`. Downloading it and inspecting its document metadata:

```
wget http://10.114.181.160/archive/WarevilleGazetteAnnualReport2025.pdf
exiftool WarevilleGazetteAnnualReport2025.pdf
# Author: jfrostwood   ·   Creator: Microsoft Word
```

**Answer: `jfrostwood`** ✔

**Q3. Which member of Gazette staff does that username belong to?**
The Gazette staff page (`/staff.html`) lists the team; the username maps to the Features Editor:

> Jamie Frostwood — Features Editor — jamie.frostwood@gazette.thm

**Answer: `Jamie Frostwood`** ✔

TryHackMe's debrief confirmed this step: *"Flag-free username attribution via metadata!"*

## Task 3 — What the Town Gave Away

Closing task. Its only box points readers to the OhSINT room with a disabled "No answer needed" field — nothing to submit; it completed with the room.

---

## Completion

![Congratulations — 3 tasks, 24 points, streak 5](Open-House-Day5-screenshots/02-congratulations.png)

![Room completed: 100% with the AttackBox connected](Open-House-Day5-screenshots/03-room-completed-attackbox.png)

The congratulations page reads *"Great work Hackth3Path, room complete!"* — Completed tasks: 3 · Points earned: 24 · Streak: 5 · 5 of 24 rooms completed.

*Screenshot note: the run's page captures were saved as PDFs; the three distinct views are embedded above as PNGs. The AttackBox terminal text did not render into the page-capture PDFs, so the nmap/gobuster/exiftool evidence is reproduced as text above, exactly as reported from the terminal.*

---

## Answers at a glance

| Task | Question | Answer |
|---|---|---|
| 2 | File that tells search engines which pages to skip | `robots.txt` |
| 2 | Username stored in the report's metadata | `jfrostwood` |
| 2 | Gazette staff member that username belongs to | `Jamie Frostwood` |
| 1, 3 | — | No answer needed |

## SOC takeaways

- **OSINT is pre-attack recon.** The phishing emails were personalised using only public material — a staff page, a robots.txt, and a PDF's metadata. Defenders should audit what their own organisation publishes with the same eyes.
- **robots.txt is a map, not a wall.** `Disallow: /archive/` told every visitor exactly where the interesting content lived. Sensitive paths belong behind access control, never merely unlinked or disallowed.
- **Document metadata leaks identities.** The PDF's `Author` field exposed an employee's username format, which chained straight to a named staff member and email address — prime material for targeted phishing and password spraying. Scrub metadata before publishing.
- **Enumeration basics still pay.** A top-ports nmap scan and a common-wordlist gobuster run were enough to map the whole room — the same lean recon an attacker runs first.

# CrashSleuth privacy statement

_Last updated: 30 December 2026. Publisher: Steve Moorey (contact: reports@directcompare.dev)._

CrashSleuth diagnoses crashes on your own PC and keeps what it learns there. The one thing it sends on its own is a
summary of a solved problem, after you've answered its question about what fixed it, and you can switch that off
(below). It never sends your name, files or anything that identifies your PC.

## What CrashSleuth looks at

To work out why a PC is unstable, CrashSleuth reads information Windows already keeps, on your PC only:

- Windows event logs, Windows Error Reporting records and crash dump files
- the list of installed programs, drivers, services, scheduled tasks and startup entries
- hardware details (processor, memory, disks, BIOS) and disk health counters
- how much memory and how many Windows resources each running program uses, sampled every 5 minutes by the
  background monitor
- what the PC is doing. Once a minute the background monitor notes how busy the processor, memory, graphics and disks
  are, any game that's running, and the names of the three busiest programs, so a report can say what was going on just
  before a crash. Reports quote that minute, so a shareable copy can name those programs too
- your answer to "Does this explain your problem?" and anything you type there
- error messages that pop up on screen, with a screenshot of each one, if the tray icon is running. Ordinary dialogs aren't
  kept (versions before 0.9.66 kept some; updating deletes them)
- which programs connect to the internet: where to (address and web name), when, and how much data, never what
  they send or receive. Programs that are signed and installed in Windows or Program Files (your browser, Windows
  itself) are left out and not recorded. This is how CrashSleuth spots malware and adware calling home.

It doesn't read your documents, photos, email, browsing history or passwords.

## Where it is kept, and for how long

| What | Where | Kept for |
| --- | --- | --- |
| Background monitor samples | `C:\ProgramData\CrashSleuth\monitor-service\samples` | 14 days |
| What the PC was doing each minute | `C:\ProgramData\CrashSleuth\monitor-service\samples` | 14 days |
| Your answers to "Does this explain your problem?" | your own `AppData\Local\CrashSleuth` | the last 50 scans you answered |
| Alerts | `C:\ProgramData\CrashSleuth\monitor-service\alerts.jsonl` | 30 days |
| A copy of the latest one or two full crash dumps (Windows overwrites its own at the next crash; a dump can hold anything that was in memory) | `C:\ProgramData\CrashSleuth\dumps` (only administrators can read it; only kept when there's plenty of free space) | the newest two, 60 days at most |
| Network watch (which programs went online, where and when) | `C:\ProgramData\CrashSleuth\monitor-service\private` (only administrators can read it) | 24 hours |
| Error messages and their screenshots | your own `AppData\Local\CrashSleuth\dialogs` (other users of the PC can't read them) | 30 days |
| Change history (programs, drivers, services added or removed) | `C:\ProgramData\CrashSleuth\history.db` | until you delete it |
| Scan reports | `Documents\CrashSleuth Reports` | until you delete them (the app has a "Delete old reports" button) |
| Claude scan files and job logs | `C:\ProgramData\CrashSleuth\mcp` | until you delete them |
| Undo records for fixes | `C:\ProgramData\CrashSleuth\undo` | until you delete them |

Uninstalling CrashSleuth removes the program and its background service. The folders above stay, so a reinstall
keeps its history; delete them by hand if you want everything gone.

## What goes over the internet

CrashSleuth has no tracking, analytics or advertising, and no account. It only connects to the internet for these:

- **Known-issue rules.** About once a day it downloads an updated rules file from CrashSleuth's GitHub page. The
  download is checked against CrashSleuth's signature before use. Nothing about your PC is sent; GitHub sees an
  ordinary download request (your IP address and CrashSleuth's version number).
- **CrashSleuth's own updates** (the version from GitHub; the Microsoft Store version is updated by the Store). About
  once a day, and when you choose Check for updates, it reads a small signed list of the latest version from
  CrashSleuth's GitHub page and, if there's a newer one, downloads only the changed parts. Nothing about your PC is
  sent; GitHub sees an ordinary download request (your IP address and CrashSleuth's version number). You can make it
  ask first, or stop it checking, from the tray menu (CrashSleuth updates).
- **Microsoft's crash-dump tools,** only if you leave "Allow downloading Microsoft's crash analyser" ticked. When a
  crash dump needs it, CrashSleuth downloads Microsoft's debugger and the matching Windows symbol files from Microsoft.
  Microsoft sees which Windows files' symbols were requested, as with any debugger.
- **Updates for your other programs,** only when you press Check for an update. CrashSleuth asks Windows' own package
  manager (winget, from Microsoft) about that one program, and if you say yes it downloads the installer from the
  program's maker. Microsoft and the maker see an ordinary download, nothing more.
  Getting HWiNFO, if you tick that setting, works the same way.
- **Driver updates on offer.** Once a day a scan asks Windows Update (Windows' own service) which newer drivers it
  has for this PC. Windows Update contacts Microsoft the same way it does for your normal updates. Nothing else is
  sent, and a driver is installed only if you apply that fix.

## Sharing what fixed a problem

When a problem has stayed away long enough to count as solved, CrashSleuth asks you what fixed it, once. After you
answer, it sends a summary of that case to CrashSleuth's own collection point (run by the publisher on Cloudflare), so
it can learn which conclusions turned out right across many PCs. This is on unless you turn it off: untick it on the
question itself, or in Settings > Sharing, or run `CrashSleuth.exe --set-sharing off`.

**What's in the summary:**

- what CrashSleuth concluded, how sure it was, when the problem happened and when it stopped;
- your answer, with email addresses, phone numbers, network addresses and the account names used on this PC removed. It can't
  spot other people's names, so leave those out;
- what changed on the PC around that time (programs, drivers, services, scheduled tasks and startup entries added or
  removed), with folder paths that contain your user name removed. Devices are named by make and model, and startup entries,
  tasks and services by the program they start, without its options. (Versions up to 0.9.25 sent Windows' full name for each
  device, which for some USB and Bluetooth devices includes a serial number or address, and those options too);
- the kind of PC: Windows version, processor, motherboard, maker and model, BIOS version and date, memory size and
  sticks, graphics card;
- a random number made when CrashSleuth was installed, so several cases from one PC can be told apart. It's made from
  nothing on the PC: reinstalling Windows gives a new one.

Full scan reports are never part of it.

**What's never in it:** your name or user name, the PC's name, serial numbers, network or MAC addresses, product keys,
your files or anything from your user folders.

**Who sees it:** only the publisher. The collection point notes a scrambled form of your network address for up to 36
hours, only to stop one sender flooding it, and doesn't keep the address itself.

**How long it's kept:** only until the publisher collects it, and 30 days at most. At that point the part about the
crash is taken out: what CrashSleuth concluded and how sure it was, when the problem happened and stopped, how it
ended, the CrashSleuth versions and the kind of PC. That part is kept to measure CrashSleuth's accuracy, and nothing in
it leads back to you or your PC. Everything else, including your answer, the list of changes and the random number, is
deleted. Because nothing that leads back to your PC is kept after that, a case can't be found again later to remove;
if you'd rather not take part, turn sharing off.

A PC with a technician licence also sends that licence's code with its summary. Only the licence's id is kept, so a
shop's cases can still be counted for the shop.

## When information leaves your PC because you chose it

- **Sending a report.** If you email a report (for example to the tester inbox), it goes wherever you send it. Use
  **Show the copy to share** first: that copy has your user names, the PC's name, email and network addresses, the
  web addresses programs connected to, and screenshots removed. Diagnostic details (programs, drivers, stop codes, versions) stay in, because they're what
  makes the report useful.
- **Use another AI.** CrashSleuth copies a question and shows you the shareable copy of the report. It sends nothing itself.
  Whichever AI you give it to can read all of it, and keeps it under its own rules.
- **The Claude connection** (optional, off unless you tick it at install). If you connect CrashSleuth to the Claude
  desktop app and ask Claude to scan or read a report, the report's text is sent to Anthropic as part of that
  conversation, under Anthropic's own privacy policy. Claude can't change anything on your PC unless you allow AI
  fixes, and even then each fix needs you to click Yes in Windows' admin prompt.

## Changes CrashSleuth makes to your PC

Scans only read. Fixes change things only when you apply them, or by themselves only if you chose "Let CrashSleuth
remove adware and malware leftovers by itself". Every fix is recorded on Changes. Each says, before you apply it,
whether it can be undone; those that can have an Undo button there.
To trace what installs unwanted software, CrashSleuth switches on some of Windows' own audit logging while its
monitor runs; pausing or removing the monitor puts those settings back.

## Children

CrashSleuth isn't aimed at children and collects nothing from anyone.

## Questions

Email reports@directcompare.dev.

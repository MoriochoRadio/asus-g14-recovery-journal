<img src="docs/readme/banner_en.png" width="100%" alt="ASUS G14 Boot Failure Recovery Journal — data preservation, repair attempts, Windows reinstall, checks. Solo, Sep 18 – 19, 2026, record of recovering a personal laptop (no code). 0 read errors (full SSD image, 100%), problem devices 1 to 0 (after driver cleanup), 2 NVMe events (after reboot, cause unknown). Sequence (Sep 18 – 19, 2026): failure — error screen stuck at 0%, no boot; preserve — full SSD image, 0 read errors; partitions — restored from backup GPT, visible again; file system — CHKDSK repair, files readable; old Windows — boot fails with 0x74, reinstall; install · checks — official USB, 0 problem devices">

<div align="center">

![Type](https://img.shields.io/badge/Type-Recovery_journal_(no_code)-4A505A) ![Device](https://img.shields.io/badge/Device-ASUS_ROG_Zephyrus_G14_GA403UM-2B3038) ![OS](https://img.shields.io/badge/Windows_11-Home_25H2-0078D4) ![Period](https://img.shields.io/badge/Period-2026.09.18_~_19-1A5FB4) ![Published](https://img.shields.io/badge/Published-curated_docs_+_selected_figures-555555)

[한국어](README.md) | **English**

</div>

> [!IMPORTANT]
> This is not code. It is a personal record of the two days spent recovering my laptop (ASUS ROG Zephyrus G14 GA403UM) after it stopped booting into Windows. The work fit that machine's state at the time, so it is not a repair guide to follow as-is, and the cause of the original failure was not determined. An AI agent did the log analysis, command preparation, state collection and selected official package installs on the new Windows, and the document writing; what I did and what AI did are listed [below](#work-split-with-ai).

## At a glance

<table>
<tr><th width="130" align="left">Intent</th><td>Record how a broken laptop was brought back into use, keeping what was confirmed apart from what was not</td></tr>
<tr><th align="left">Period · Team</th><td>Sep 18 – 19, 2026 (2 days) · solo · boot failure of my own laptop (documents written and committed on Sep 19)</td></tr>
<tr><th align="left">Tools</th><td>SystemRescue · ddrescue (SSD image) · CHKDSK (file system repair) · Windows Recovery Environment · SFC · DISM (system checks) · Microsoft Media Creation Tool (install USB) · MyASUS (vendor diagnostics)</td></tr>
<tr><th align="left">My role</th><td><b>Operating the machine (checking screens · reboots · administrator approval); deciding to preserve the data, to install fresh and to return to normal use; deciding to keep this as a public repository</b> (an AI agent did log analysis · command preparation · state collection and selected installs on the new Windows · document writing)</td></tr>
<tr><th align="left">Key results</th><td>Secured a full SSD image with <b>0 read errors</b>, then repaired the partition table and file system so files were readable again<br>The old Windows never booted, so Windows was installed fresh from an official USB; problem devices with a missing driver <b>1 → 0</b><br>The cause of the original failure is <b>undetermined</b> — the 2 SSD (NVMe) events left right after reboot (1 error · 1 timeout) and the unfinished checks are recorded as they are</td></tr>
</table>

<p align="center">
<a href="#1-why-i-recorded-it">Why I recorded it</a> ·
<a href="#2-what-is-in-it">What is in it</a> ·
<a href="#3-how-it-went">How it went</a> ·
<a href="#4-results-and-limits">Results and limits</a> ·
<a href="#5-review">Review</a> ·
<a href="#disclosure-scope">Disclosure scope</a>
</p>

## 1. Why I recorded it

On September 18, 2026, the error screen on my laptop froze at 0% and it would no longer boot into Windows. Over two days the work went through data preservation, partition · file system repair, investigation of the old Windows, a fresh install and checks, and the attempts and decisions that a one-line outcome would not keep were kept as documents (written up by an AI agent).

| Problem | Today | This record |
|---|---|---|
| **Only&nbsp;the&nbsp;outcome** | Once a failure is fixed, all that is left is "reinstalled and it worked" | Splits each stage into symptom · attempt · result, showing how far each attempt worked |
| **Unknown&nbsp;cause** | Once it boots again, it is easy to assume the cause is known and the parts are fine | Keeps confirmed damage apart from what was not confirmed (cause · remaining errors · unfinished checks) |
| **If&nbsp;it&nbsp;recurs** | If symptoms return, there is no baseline to compare with | Keeps that day's versions · check figures · times so a new record can be compared |

## 2. What is in it

There is no code. The path from failure to normal use is written in 6 documents (in Korean), and the E numbers in the text refer to the evidence list (E01 – E14).

| Document | What it covers |
|---|---|
| [Timeline](docs/01-timeline.md) | Order and confirmed times from pre-failure history to the return to normal use (Korea time) |
| [Recovery&nbsp;journey](docs/02-recovery-journey.md) | Symptom · attempt · result for 9 stages |
| [Key&nbsp;decisions](docs/03-decisions.md) | Grounds for 5 recovery-path and 7 driver · firmware decisions, and 4 items rechecked afterwards |
| [Post-reinstall&nbsp;checks](docs/04-validation.md) | Applied versions, SSD · Windows check figures, remaining errors, 4 unfinished items |
| [Cause&nbsp;analysis](docs/05-cause-and-uncertainty.md) | 5 confirmed problems, why the cause could not be determined, scope of the investigation (693 preserved diagnostic files · 38,916 System log events) |
| [Wrap-up](docs/06-retrospective.md) | What was recovered and what was not confirmed at each stage, follow-up |
| [Evidence&nbsp;list](evidence/README.md) · [Check&nbsp;figures](evidence/measurements.json) | Names and scope of 14 evidence items, 13 links to official documents, selected check figures (JSON) |

## 3. How it went

An image copying the whole SSD as it was came first, and only after that was the disk changed. The partition table (GPT), which records how the disk is divided, was restored, the file system (NTFS) was repaired, and at the end Windows was installed fresh. The old Windows never booted because of a system configuration error (stop code 0x74), and the registry (Windows settings store) repair copy built from its logs opened in a read test but could not be shown to boot, so it was not written back to the SSD. A separate working PC was used alongside for the early recovery, and the checks after the reinstall were done on this laptop.

```mermaid
flowchart LR
    A[No boot<br/>error screen froze] --> B[Full SSD image<br/>ddrescue · 0 read errors]
    B --> C[Partition table · file system repair<br/>backup GPT · CHKDSK]
    C --> D[Old Windows investigation<br/>stop code 0x74 · registry checks]
    D --> E[Decision to install fresh<br/>registry repair copy not applied]
    E --> F[ASUS recovery USB attempt<br/>stopped by an error during Wi-Fi setup]
    F --> G[Install from official Microsoft USB<br/>file hashes · signatures checked]
    G --> H[Driver · system checks<br/>problem devices 1 to 0]
    H --> I[Decision to resume normal use<br/>unfinished items recorded]
    classDef mine fill:#FFFFFF,stroke:#C8322B,stroke-width:3px,color:#C8322B
    classDef plain fill:#FFFFFF,stroke:#9AA0A8,stroke-width:1px,color:#2B3038
    class B,E,I mine
    class A,C,D,F,G,H plain
```

<p align="center"><sub>Thick red border = stages I decided · gray = the other stages (an AI agent did log analysis · command preparation · state collection and selected installs on the new Windows; I operated the machine and gave approvals)</sub></p>

### Work split with AI

| | Work |
|---|---|
| **AI&nbsp;agent** | Log analysis; checking official documents; preparing commands · scripts; within the scope I allowed: collecting system state, verifying official packages, installing selected packages, analyzing results; writing up the documents |
| **Me** | Operating the actual machine (checking screens · reboots · administrator approval), deciding to preserve the data first, deciding to delete the existing partitions and install fresh, deciding to return to normal use without further stress tests, deciding to keep this as a public repository |

<table>
<tr><th width="90" align="left">Situation</th><td>The AI agent collected the state of the new Windows. Its query of the storage driver's event log (Storport) under standard rights came back empty, and at first this was written up as "no new errors".</td></tr>
<tr><th align="left">Action</th><td>The empty result turned out to come from access to that log being denied under standard rights, and the earlier explanation was withdrawn. My part was the administrator approval (the first prompt was cancelled, the second approved); the query was then run again as administrator.</td></tr>
<tr><th align="left">Result</th><td>It showed <b>1 error and 1 timeout</b> of NVMe admin commands (commands for managing the SSD, separate from reading · writing data) right after reboot, so the "no errors" reading was corrected and they were recorded as remaining errors with no confirmed cause. Judging an empty query result only after checking access rights was kept as a working rule.</td></tr>
</table>

## 4. Results and limits

| Stage | Confirmed | Not confirmed |
|---|---|---|
| SSD&nbsp;image | Whole disk read 100%, **0 read errors** | Whether the structures stored in it were sound |
| Partition&nbsp;table&nbsp;restore | Partitions recognized again | Whether the file system and Windows were sound |
| File&nbsp;system&nbsp;repair | Files readable again | A normal Windows boot (failed with system configuration error 0x74) |
| Fresh&nbsp;Windows&nbsp;install | Login and a usable environment (installed Sep 19, 2026); the hashes (SHA-256) of the install USB's 1,069 files matched the prepared source | The cause of the original failure |
| Post-reinstall&nbsp;checks | Problem devices **1 → 0** after driver cleanup, no corruption found in Windows system checks (DISM · SFC), SSD short self-test passed · 0 media errors · the SSD's own counter of unsafe power losses (24 in total) did not rise between the first and last check, 0 problems in MyASUS diagnostics | Whether the 1 NVMe admin command error and 1 timeout right after reboot relate to the original failure (the pre-failure logs already held 1,634 events of the same kind since 2025 · 811 errors · 823 timeouts), intermittent problems, stability under long load |

> [!WARNING]
> **Limits** — The damage that blocked booting was confirmed, but why it happened was not found. That the checks found no part failure holds only within the Windows system checks, the SSD short self-test and the vendor's automatic diagnostics; it does not mean there is no intermittent hardware problem. The SSD extended test, long stress tests, and checks of some peripherals and sleep/resume were not done, and the offline memory test was only confirmed as scheduled, not as completed. Raw logs and images are not published, so the analysis cannot be redone from the figures in this repository alone.

## 5. Review

Partitions showing up again, files being readable and Windows booting are different stages, so **what was recovered and what was still unconfirmed had to be recorded separately for each stage**. An "installed" message was recorded as done only once the version actually applied and the state after reboot had been checked; an empty query result was once written up as "no errors" and was corrected after the access rights were checked.

**If I did it again**, I would set the recovery goal and the point at which to stop before starting.

## Disclosure scope

Raw material that contains personal information is kept separately, and this repository holds only the written-up documents and selected check figures. The banner at the top is also drawn from text, not a screen capture.

| Included | Not included |
|---|---|
| 6 documents covering symptom · attempt · result per stage | Raw logs · dumps · registry · SSD image · screenshots |
| Model name · versions · error codes · selected check figures | Device serial numbers · unique GUIDs · SIDs · MAC/IP addresses · Wi-Fi name |
| Names and scope of the evidence items (E01 – E14), links to official documents | BitLocker recovery key · Windows product key · passwords · auth tokens, personal email · user folder paths · conversation transcripts · personal work files, installers · driver binaries |

## More

| Document | Contents |
|---|---|
| [Full&nbsp;project&nbsp;notes](docs/프로젝트_기록.md) | The entire previous README (6-stage summary · final state · document list · device information, in Korean) |
| [Disclosure&nbsp;notes](PRIVACY.md) | Full list of excluded items and how far this record can be relied on (in Korean) |
| [Check&nbsp;figures&nbsp;(JSON)](evidence/measurements.json) | SSD · Windows · MyASUS values after the reinstall |

<sub>Versions · checks as of Sep 19, 2026 · a personal record of one machine's state at the time · no reuse license has been set, and rights to the linked official documents and third-party material belong to their owners</sub>

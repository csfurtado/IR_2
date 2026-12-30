**Data limite:** quinta-feira, 7 de janeiro de 2027 às 23:59

| Type | Individual practical assignment (Moodle, graded work) |
| :---- | :---- |
| **Is** | One chained assignment: the Session 3 deliverable, then the Session 4 deliverable built on it, then the Session 5 forensic report built on both. It uses the same files and rubrics as those three deliverables. This is **Assessment 2** |
| **Prerequisite** | You must have reached the Assessment 1 pass mark (19 of 40\) to take this assessment. If you did not, you sit the new test (*nova prova*) on Sessions 1 and 2 first |
| **Weight** | 65 % of the course grade. One assignment, marked as a whole |
| **Points** | Part 1: 20 · Part 2: 20 · Part 3: 20\. Pass mark: 9.5 out of 20 on the total of the three parts (28.5 of 60 points added together) |
| **Opens** | Friday 18 December 2026 |
| **Due** | **Wednesday 7 January 2027, 23:59 (Lisbon time)** |
| **Late submission** | −2 points per started day |
| **Submit** | One file: T2-\<student-number\>.zip |

**The case**  
Everything is still about the same incident: Ceres Alimentar, S.A., Wednesday 11 March 2026\. The case background is in CASE.md at the root of the course repository ir-forensics-labs. Assessment 1 looked at the methodology and the regulatory notifications on early information; Assessment 2 is the investigation itself — the network, the host and server logs, and the forensic report that puts your name to a conclusion and revisits those NIS2 / CNCS notifications against the full evidence. The evidence for each session is in that session's evidence/ folder; Session 5 also assembles a read-only, hashed bundle of all five sessions' evidence. Do not edit anything under evidence/. Work in each session's work/ folder.

Every time you write is in UTC, and every time says which clock it came from and how you corrected it. The host and server clocks in this case are wrong on purpose; a time quoted without its clock is marked down.

### **Rules**

1. **Individual work.** Do not share files or answers with classmates. Facts found together in class — times, evidence IDs, timeline rows — are shared material;.  
2. **Tools.** You may use the [slides](https://e.tecnicomais.pt/mod/resource/view.php?id=59213), the lab repository, your own command output and any other tool, including AI assistants. Put a short paragraph called "Tools used" at the top of README.txt in your zip, saying which tools you used and for what.  
3. **What is marked.** Marks go to work that is correct for the evidence and shows how it was reached. Generic text that could have been written without opening the evidence gets at most half the marks for that criterion. A figure that does not match your own output gets no marks.  
4. **Nothing leaves the lab.** Nothing in any evidence/ folder — a hash, a domain, a sample, a capture — goes to VirusTotal, a search engine, a passive-DNS site or any other public service. The case is fictional; treat it as if it were not.  
5. **No personal data of data subjects** in anything you write. Categories and counts only. In the Part 3 report this is scored, and in real life it would be a breach of its own.  
6. **Work on the bundle, never on evidence/** (Part 3). The bundle is read-only and hashed; that is what makes an evidence ID mean something.  
7. **Oral check.** The coordinator may ask you to explain any file in a call of up to 10 minutes before marks are final.  
8. **Language.** English, as in the course material.

**Setup (do this first)**  
Clone the course repository and check your lab. check-lab.sh says what is missing and how to install it. Beyond Assessment 1's tools (Python 3.9+, sqlite3, jq, column), Part 1 needs tshark and capinfos (Wireshark) and suricata. Docker and Zeek are optional — the repository ships the Zeek logs and the Suricata rules already, and everything runs offline.

git clone https\://github.com/CYBERS3CPT/ir-forensics-labs.git  
cd ir-forensics-labs && ./check-lab.sh        \# every required tool must say OK

cd session-03-network-forensics  
(cd evidence && sha256sum \-c SHA256SUMS)      \# every line must say OK  
mkdir \-p work

cd ../session-04-log-forensics  
./verify.sh                                   \# checks the evidence hashes and the tools

cd ../session-05-forensic-case  
git pull                                       \# every session's evidence must be current  
(cd evidence && sha256sum \-c SHA256SUMS)      \# every line must say OK  
mkdir \-p work && ./bundle.sh && ./bundle.sh \--verify  
./evidence-register.py work/case-bundle        \# the evidence IDs you cite in Part 3

If any hash line does not say OK, stop and tell the coordinator before you go on. You would be working on different evidence from everyone else, and your evidence IDs would mean nothing to a reader.

**Part 1 — Session 3 deliverable (20 points)**  
This is the Session 3 deliverable from session-03-network-forensics/EXERCISES.md (exercise 15), unchanged. Read that file for the exact steps of each exercise. You are the panel firm's analysts: the host triage of WS-FIN-07 arrived, and this morning the network — a 45-minute capture, the Zeek logs and the firewall log — comes in to answer the questions the host raised, starting with *is the file the host has the same one the network delivered?*

Hand in your **findings report** (host and network together), your completed rules/local.rules with the Suricata alert excerpt, and your host timeline.

| File | What it must contain | Points |
| ----- | ----- | ----- |
| report (PDF or Markdown) — *host findings* | The WS-FIN-07 clock offset with evidence from the package **and** a network pair, its direction, precision and consistent correction; 6–10 dated findings in true UTC, each with its artefact(s) and a confidence word, at least two corroborated by two independent sources; benign and collector activity excluded with reasons | 5 |
| report — *initial access* | URL, server IP, time (UTC, capture clock), User-Agent, archive hash and inner-file hashes, the match with the host evidence argued, and scope (who else connected) | 2 |
| report — *command and control* | Domain, IP, port, first and last contact, connection count, interval and jitter with the method, JA3/JA4 and certificate, how the channel ended, and the connections that carried more than a heartbeat placed on the host timeline | 3 |
| report — *the benign beacon* | Correctly identified and argued with at least three numbers from the output and one external fact — not listed as malicious | 2 |
| report — *exfiltration* | Source host, destination (IP and name), start and end, volume in bytes/GB/GiB, streams and the reset-and-retry, the 2.1 GB claim reconciled, firewall corroboration | 3 |
| report — *IOC table* | Complete, typed, timed, sourced; attack indicators only, no benign infrastructure | 2 |
| rules/local.rules \+ alert excerpt | Both completed rules fire on the capture, with the eve.json evidence and the evasion / false-positive discussion | 2 |
| ws-fin-07-timeline.csv \+ writing | The exercise-4 host timeline; limitations stated; UTC throughout; every finding reproducible from a command | 1 |

**Rubric, Part 1 (20 points):** as in the Session 3 rubric. A report that calls the printer telemetry malicious, or quotes WS-FIN-07 host times as UTC without correction, loses the points for that section regardless of the rest.

**Part 2 — Session 4 deliverable (20 points)**  
This is the Session 4 deliverable from session-04-log-forensics/EXERCISES.md (exercise 12), with one change: it builds on Part 1\. Your attack-flow must use the WS-FIN-07 clock offset you measured in Part 1, be consistent with the C2 and exfiltration you reported there, and continue the story the network started — now with the logs of all four machines, answering *where did this start, and how did it get from there to the backups and the encryption?* A contradiction with Part 1 is marked down in the Part 2 criterion it affects.

Build your hops.csv and run attack-flow.py until it reports **0 to fix**. Hand in the report plus the artefacts below.

| File | What it must contain | Points |
| ----- | ----- | ----- |
| report — *origin and vector* | Patient zero, the initial vector, the first evidence of execution, with evidence IDs | 2 |
| hops.csv \+ attack-flow.md | Every hop host → host with corrected UTC times and an evidence ID for each; validates with attack-flow.py (0 to fix) | 4 |
| report — *credentials* | Which accounts were used, how each was obtained, how each was used, and what you cannot prove (said so) | 3 |
| report — *clocks* | The clock table — each host's offset, the method and the evidence IDs — consistent with Part 1's WS-FIN-07 figure | 2 |
| report — *anti-forensics* | At least three things the attacker did to hide, and how you saw past each one (which surviving source, which inference) | 3 |
| report — *ATT\&CK* | A technique per step, correct and specific (sub-techniques), tactics covered | 2 |
| supertimeline excerpt \+ provenance/filter files | ≤ 40 annotated lines from the first click to the last disconnect, one clock, with the provenance and every reduction filter | 2 |
| my-rules/ | Three detections that would have caught this earlier — rule, logsource, which step, how early, expected false positives — run, with hits shown | 2 |

**Rubric, Part 2 (20 points):** as in the Session 4 rubric. Deductions: any timestamp without its clock stated (−1, once); a legitimate activity reported as malicious without addressing the evidence against it (−2); a claim with no evidence ID (−0.5 each, up to −3).

**Part 3 — Session 5 deliverable: the forensic report (20 points)**  
This is the Session 5 deliverable from session-05-forensic-case/EXERCISES.md (exercise 11): the forensic report on INC-2026-007 for Ceres Alimentar, as the panel firm's examiner, on all the evidence in the bundle. It is the capstone — it integrates Parts 1 and 2 and the notification work from Assessment 1 into one report a board can act on. Where it contradicts your own earlier parts, it is the report that is marked down, because it is the report that is signed.

Scaffold it, write it, and keep running the checker until you can defend what it still flags:

cd session-05-forensic-case  
./report-scaffold.py \--register work/case-bundle/evidence-register.csv \--author "Your Name" \--out work/report.md  
\# ... write ...  
./report-check.py work/report.md

The report must answer the six questions in section 2 of the scaffold: initial access and patient zero; what the attacker did, in order, on which hosts; whether data was taken — what, how much, when and where; which categories of personal data and how many data subjects; who else received the phishing email and whether anyone else acted on it; and whether the panel firm's initial findings (the 12 March memo) are correct.

**Impact and the regulatory picture (NIS2 / CNCS).** Ceres is an *important entity* under NIS2. In the Impact section, situate your findings in the Portuguese regime (RJC, DL 125/2025, arts. 42.º–44.º) with the NIS2 art. 23 baseline (24 h / 72 h / one month) for comparison: state the categories of personal data and the number of data subjects in scope, and then **confirm or revise, against the full evidence, the significance determination and the CNCS clock you worked in Assessment 1** — the initial notification (24 h), the 72 h update, the end-of-impact notification (24 h after the impact ended) and the final report in *dias úteis*, plus the GDPR art. 33/34 call on CNPD and employees. Say precisely where the complete evidence changes that early call, and keep it consistent with the notifications you wrote in Assessment 1\. This is not legal advice: it is the factual basis the board and the DPO act on.

Submit report.md and a PDF of it (6–12 pages, the executive summary one page), your BUNDLE-INFO.txt and the SHA-256 of your MANIFEST.tsv, and the output of your final report-check.py run.

The Session 5 rubric is out of 100; here it counts for 20 points, rescaled by a fifth:

| Criterion | What earns them | Points |
| ----- | ----- | ----- |
| Accuracy of findings | The six questions answered correctly; the traps handled (clocks, cleared logs, benign look-alikes, partial views); the memo's two errors identified and corrected; the NIS2 / CNCS impact and the data-subject scoping correct and consistent with Assessment 1 | 6 |
| Evidence and reasoning | Every finding cites evidence IDs and the record within them; fact and inference kept apart; confidence on the stated scale with a reason; corroboration across independent sources; negative results reported | 5 |
| Timeline | UTC, every source's clock stated and corrected with evidence; complete from the email to the last disconnect; benign events shown as benign; each row traceable | 3 |
| Clarity and executive summary | A one-page summary a board can act on — no jargon, no overstatement, says what is not known; the rest readable by a technical reviewer unaided | 3 |
| Limitations and alternatives | Specific limits (what, why, which findings they affect, what would close them); real alternative explanations, honestly weighed | 2 |
| Recommendations | Specific, prioritised, each tied to a finding | 1 |

**Penalties (Part 3):** personal data of a data subject in the report (−2 per occurrence on this scale, and a reportable breach in real life); an evidence ID that does not exist in your register (−0.5 each); a claim about a named person that the evidence does not support (−1).

**What to hand in**  
One zip file, T2-\<student-number\>.zip, with this structure:

T2-\<student-number\>/  
  README.txt                       (Tools used, and a list of the files)  
  s3/  
    report.pdf                     (or report.md)  
    rules/local.rules  
    suricata-alerts.txt            (the eve.json excerpt from exercise 11\)  
    ws-fin-07-timeline.csv  
  s4/  
    report.pdf                     (or report.md)  
    hops.csv  
    attack-flow.md  
    supertimeline-excerpt.csv      (or .md; ≤ 40 annotated lines)  
    supertimeline.provenance.txt  
    \*.filter.txt  
    my-rules/  
  s5/  
    report.md  
    report.pdf  
    BUNDLE-INFO.txt  
    manifest-tsv.sha256            (the SHA-256 of your bundle's MANIFEST.tsv)  
    report-check.txt               (your final report-check.py output)

Do not include any file from evidence/, the pcap, the Zeek logs or the disk images. Keep the zip under 20 MB.

**Marks**

| Part | Deliverable | Points |
| ----- | ----- | ----- |
| 1 | Session 3 deliverable — network and host findings | 20 |
| 2 | Session 4 deliverable — attack-flow reconstruction | 20 |
| 3 | Session 5 deliverable — the forensic report | 20 |

Each part is marked out of 20\. The three parts form one assignment, which is worth 65 % of the course grade. There is no separate weight for each part.

**Consistency.** The three parts are one investigation. Part 2 must agree with Part 1 (clocks, C2, exfiltration); Part 3 must agree with both and with your Assessment 1 notifications. A contradiction is marked down in the later part — the one that should have known better.

**Gate.** The total of the three parts, out of 60, must reach 28.5 (9.5 out of 20\) to pass the course. Each part is also marked on its own rubric.

**If you do not reach 28.5.** You take a new test (*nova prova*) covering Sessions 3 to 5\. It is not a resubmission of this assignment.

**Questions**  
Ask in the course Teams chat before 2 January 2027 if something is unclear. The coordinator will publish any clarification to the whole group in the same chat.  

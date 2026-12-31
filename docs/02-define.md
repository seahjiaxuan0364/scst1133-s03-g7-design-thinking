# Phase 2 — Define

**Project:** Group Assignment & Contribution Workspace (JomKerja) · **Group:** S03-G7 (Tech Titans)  
**Navigation:** [← 01 Empathize](01-empathize.md) · **02 Define** · [03 Ideate →](03-ideate.md)

> **Phase Goal:** Synthesize Empathize evidence into a sharp problem statement, an evidence-backed user persona, a current-state user journey map and a list of user needs framed strictly as **verbs** (activities or desires where the user needs help).

---

## 1. Problem Statement

**Registered Campus Problem (Starting Context):**
> "UTM students face uneven workloads and free-riding in group projects because progress is scattered across tools. Without objective contribution data, deadlines slip and peer grading is unfair."

**Define Summary (from Team Research):**
The Define phase focuses on identifying the main problems faced by UTM students based on the survey and interview findings. The results show that students experience poor communication, unclear task responsibilities, unequal workload distribution and difficulties monitoring individual contributions.

Based on these findings, our group developed a User Persona (**Jason Lim**) and a five-stage User Journey Map to represent the experiences and needs of students during group assignments. The target users need clearer task allocation, better communication, progress monitoring and a fairer way to track individual contributions.

Therefore, our group identified the main problem for students and lecturers across multiple faculties (`FC`, `FKE` and `FKM`) as the lack of a centralised platform to manage fragmented project data from separate tools into clear task ownership, live progress visibility and verifiable individual contribution records effectively. This problem statement provides a clear direction for developing a suitable solution in the next phase, Ideate.

**Synthesis from Empathize to Define (Cause-and-Effect Cycle):**
Analysis of the survey (`n = 37`) and interviews with two UTM students and one lecturer (**Dr. Luqman**) reveals a clear cause-and-effect cycle: because teams rely primarily on chat apps such as WhatsApp (`78.4%`) and Telegram (`43.2%`), `59.5%` monitor contributions through informal chat updates rather than actual work evidence. This unsupervised workflow drives unclear task responsibilities (`43.2%`), difficulty tracking live progress (`43.2%`), missed deadlines (`18.9%`) and limited actual work verification (`16.2%`). By the end of the semester, `75.7%` experience unequal workload distribution, leaving `54.1%` only neutral about workload fairness while lecturers distribute marks equally during group assessments.

**Re-framed Point-of-View (POV) & Data Problem Statement (Evidence-Backed):**
> **Jason Lim** (a UTM student coordinating group projects across `FC`, `FKE` and `FKM`) needs a clear, low-effort way to **assign weighted tasks, collect verified work activity across tools and record individual contributions in one shared view** because `75.7%` of surveyed students (`n = 37`) face unequal workloads while `59.5%` rely on informal chat replies where task owners, file versions and effort records are retyped, delayed, duplicated or lost. From the Course Lecturer's perspective, **Dr. Luqman** confirmed that existing tracking systems waste time due to complexity—so the solution must balance accurate evidence with minimal manual effort.

**Data Engineering Problem Statement:**
Viewed through a Data Engineering lens, UTM's group-assignment challenge is a **multi-site data consolidation problem** characterised by manual effort, inconsistent formats, delayed visibility and difficult comparisons across faculties (`FC`, `FKE` and `FKM`) due to the lack of a shared schema.

**How Might We (HMW) Questions:**
- How might we split assignment briefs into equal, mark-weighted tasks so every member knows what they own from Week 1?
- How might we combine work logs from GitHub, Google Drive, Figma and uploaded sheets into one clean record without manual retyping?
- How might we give course lecturers and faculty coordinators objective contribution proof while protecting student privacy under Malaysia PDPA 2010?

---

## 2. User Persona

![UTM Student Persona & Empathy Map](../assets/diagrams/persona-empathy-map.png)

| Field | Persona Details |
|---|---|
| **Name & Archetype** | **Jason Lim** — UTM Undergraduate Student (Group Assignment Coordinator) |
| **Demographics (Programme / Year)** | Undergraduate, Faculty of Computing, UTM Skudai (representative of project-based courses across `FC`, `FKE` and `FKM`) |
| **Context / Group Role** | Works in 4–5 member course project teams with shared group marks and end-of-semester peer assessment |
| **Goals & Motivations** | Complete group assignments fairly, keep task ownership and internal deadlines clear and maintain accurate contribution proof for grading |
| **Tools Currently Used** | WhatsApp (`78.4%`), Telegram (`43.2%`), Google Drive / Docs, GitHub (`FC`), Figma (`FC`, `FKM`), Excel / CAD-Lab uploads (`FKE`, `FKM`) and UTM e-Learning |
| **Frustrations & Blockers** | Poor communication (`62.2%`), unclear responsibilities (`43.2%`), hard to track progress (`43.2%`), unequal workload (`75.7%`) and chat-only monitoring (`59.5%`) |
| **Needs Summary** | Clear task ownership, live progress dashboard, early deadline reminders and a fair contribution record backed by real work |

---

## 3. User Journey Map (Current State)

![User Journey Map — Jason Lim](../assets/diagrams/user-journey-map.png)

| Stage | Student Action | Touchpoint / Tool Used | Pain Point & Data Issues | Emotion | Data Opportunity |
|---|---|---|---|---|---|
| **1. Planning** *(Weeks 1–2)* | Divide assignment tasks informally and agree on initial scope in chat. | WhatsApp (`78.4%`), Telegram (`43.2%`), Assignment PDF | Unclear responsibilities (`43.2%`); tasks split verbally or in PDFs without standard mark weights. **Data Issue (Lost):** Task owners and weights unrecorded in chat scroll. | Optimistic | Clear task list with named owners and mark weights (`48.6%` demand). |
| **2. Working** *(Weeks 3–7)* | Complete assigned sections separately and share unplanned progress notes. | Google Drive, GitHub (`FC`), Figma, Excel / CAD-Lab uploads (`FKE`, `FKM`), WhatsApp | Poor communication (`62.2%`) and low cooperation (`32.4%`) across unlogged chats. **Data Issue (Split Formats):** Work spread across incompatible tools with no unified view. | Disconnected | Centralised workspace linking tasks, files and team schedules (`43.2%`). |
| **3. Monitoring** *(Weeks 8–10)* | Check members' progress mainly via group chat replies (`59.5%`). | Chat updates (`59.5%`), shared Excel sheet, unplanned meetings | Hard to track progress (`43.2%`); only `16.2%` inspect actual work early. **Data Issue (Retyped & Delayed):** Progress manually copied into chat and sheets. | Frustrated | Live progress dashboard (`62.2%`) backed by real work activity. |
| **4. Submission** *(Weeks 11–12)* | Combine scattered sections, fix formatting gaps and upload final report. | Google Docs, WhatsApp, UTM e-Learning | Missed internal deadlines (`18.9%`) and last-minute merging forcing leaders to absorb extra work. **Data Issue (Duplicated):** Conflicting file versions merged by hand. | Deadline stress | Automated deadline reminders (`51.4%`) and pre-submission rubric checks. |
| **5. Evaluation** *(Week 13)* | Score each member's effort on end-of-term peer assessment forms. | UTM e-Learning, Google Form, personal memory | Unfair peer grading; `75.7%` face unequal workloads without proof. **Data Issue (Unverified):** Peer marks guessed from memory without timestamped, auditable logs. | Uneasy / unfair | Objective contribution record for fair peer and lecturer review (`83.7%` value). |

---

## 4. List of Needs (Stated as Verbs)

| Need # | Need Statement (Action Verb) | Primary Stakeholder | Supporting Evidence (from Empathize, `n = 37`) |
|---|---|---|---|
| **N1** | **Communicate** task updates, feedback and meeting slots clearly in one room | All Team Members | Poor communication (`62.2%` top challenge; `73.0%` top requested improvement) |
| **N2** | **Decompose** assignment briefs into clear, mark-weighted tasks | Group Leader & Members | Unclear task responsibilities (`43.2%`; `54.1%` improvement; `48.6%` task management) |
| **N3** | **Track** live member progress and shared files in one central dashboard | All Team Members | Difficulty tracking progress (`43.2%`; `62.2%` dashboard; `43.2%` file sharing) |
| **N4** | **Remind** teammates early about approaching internal and final deadlines | All Team Members | Missed deadlines (`18.9%`; `51.4%` deadline reminder demand) |
| **N5** | **Quantify** individual contributions fairly using real work evidence | Students & Course Lecturer | Unequal workload (`75.7%`; `59.5%` chat tracking; `83.7%` contribution tracker value) |
| **N6** | **Verify** completed work against rubric criteria before submission | Group Leader & Members | Last-minute merging gaps and incomplete work found during Submission stage |
| **N7** | **Audit** verified contribution records quickly during peer grading | Course Lecturer | Unfair peer assessment (`24.3%` peer feedback demand; `37.8%` accurate tracking) |

---

## 5. Phase Transition Assessment (Define → Ideate)

- **Checklist / Readiness Note:** Reframed POV, Empathize-to-Define cause-and-effect synthesis, multi-faculty data problem statement (`FC`, `FKE` and `FKM`), `Jason Lim` persona, 5-stage User Journey Map with Data Issues and 7 action-verb user needs (`N1–N7`) are all backed by verified `n = 37` survey and interview evidence. Ready for Phase 3 Ideation.
- **Logged in [`LOG_ACTIVITY.md`](../LOG_ACTIVITY.md):** [x] Yes

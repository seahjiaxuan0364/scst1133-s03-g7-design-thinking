# Phase 1 — Empathize

**Project:** Group Assignment & Contribution Workspace (JomKerja) · **Group:** S03-G7 (Tech Titans)  
**Navigation:** [README](../README.md) · **01 Empathize** · [02 Define →](02-define.md)

> **Phase Goal:** Gather real, firsthand evidence from UTM students and lecturers about how they currently plan, track and evaluate group assignments — capturing frustrations, scattered tools and workload fairness issues without jumping to solutions yet.

---

## 1. User Research Summary (Survey & Interviews)

The Empathize phase focuses on understanding the experiences, challenges and needs of UTM students when working on group assignments. To collect information, our group conducted a Google Forms survey involving 37 respondents and conducted interviews with two UTM students and one lecturer, Dr. Muhammad Luqman bin Mohd Shafie.

| Research Method | Date(s) | Sample Size | Target Group | Evidence Link |
|---|---|---|---|---|
| Online Survey (Google Forms) | Dec 2026 | `n = 37` responses | UTM undergraduate students | [Survey Summary Chart](../assets/evidence/survey-summary-chart.png) |
| Semi-Structured Interviews | Dec 2026 | `n = 3` (2 students, 1 lecturer) | UTM students & FC lecturer (Dr. Muhammad Luqman bin Mohd Shafie) | [Lecturer Interview](../assets/evidence/interview-dr-luqman.jpg) · [Student Interview](../assets/evidence/interview-student.jpg) · [Face-to-Face Student Interview](../assets/evidence/interview-student-02.jpg) |

![Survey Findings Summary](../assets/evidence/survey-summary-chart.png)

### Survey Findings
The survey results revealed that **75.7%** of respondents had experienced unequal workload distribution either frequently (`24.3%`) or sometimes (`51.4%`). Poor communication was identified as the biggest challenge, selected by **62.2%** of respondents. Additionally, **43.2%** experienced unclear task responsibilities, while another **43.2%** had difficulty tracking members' progress.

Regarding communication platforms, WhatsApp was the most commonly used platform (**78.4%**), followed by Telegram (**43.2%**). Furthermore, **59.5%** of respondents monitored members' contributions through group chat updates, showing that contribution monitoring often relies on communication rather than direct work evidence.

In terms of workload satisfaction, **54.1%** of respondents were neutral. Meanwhile, **83.7%** considered a contribution tracking system very useful (`37.8%`) or moderately useful (`45.9%`). The most preferred platform feature was a progress tracking dashboard (**62.2%**), followed by deadline reminders (**51.4%**) and task assignment management (**48.6%**). Better communication was also the most selected improvement, with **73.0%** of respondents choosing this option.

### Interview Findings
To gain deeper insights, our group conducted interviews with two students who have experience completing group assignments and one lecturer, Dr. Muhammad Luqman bin Mohd Shafie. The interviews explored their experiences with workload distribution, communication, task management and contribution monitoring.

The student interviews highlighted several important issues. Students may experience unequal workloads when some members contribute less than others. Poor communication and unclear task responsibilities can also cause confusion and delays. Both student interviews highlighted the potential usefulness of a contribution tracking system to improve task organisation and provide clearer records of individual contributions.

From the lecturer's perspective, Dr. Luqman mentioned that some students have complained about unequal workload distribution in group assignments. He also pointed out that although various contribution tracking websites are already available, some platforms are complicated to use and may waste both students' and lecturers' time. Therefore, the proposed platform should focus on simplicity and ease of use. It should help students manage their tasks and track contributions efficiently while allowing lecturers to review group members' participation without unnecessary complexity.

#### Interview Evidence

| Interview Session | Stakeholder | Photo Evidence |
|---|---|---|
| Lecturer Interview | Dr. Muhammad Luqman bin Mohd Shafie (Faculty of Computing, UTM) | ![Lecturer Interview — Dr. Muhammad Luqman](../assets/evidence/interview-dr-luqman.jpg) |
| Student Interview | UTM Undergraduate Student | ![Student Interview — UTM Undergraduate](../assets/evidence/interview-student.jpg) |
| Face-to-Face Student Interview | UTM Undergraduate Student | ![Face-to-Face Student Interview on Group Assignment Challenges](../assets/evidence/interview-student-02.jpg) |

### Identified User Needs
Based on the survey and interview findings, students need better communication, clearer task responsibilities, a progress tracking dashboard and deadline reminders. They also need a more organised way to monitor individual contributions and distribute workloads fairly. These findings, together with the multi-faculty data source list below, form the basis for our student persona, Jason Lim, and the next phase, Define.

### Data Source Inventory (Multi-Site Data Engineering Element)

| Data Source | Site / Faculty | Data Owner | Format | Frequency |
|---|---|---|---|---|
| **JomKerja Room & Tasks** | `FC`, `FKE`, `FKM` | Group Leaders | JSON (App Events) | Real-time / Event-driven |
| **GitHub Activity API** | `FC` | Student Teams | JSON (Read-Only API) | Daily Incremental |
| **Google Drive / Docs Logs** | `FC`, `FKE` | Student Teams | JSON (Read-Only API) | Daily Incremental |
| **Figma Version History** | `FC`, `FKM` | Student Teams | JSON (Read-Only API) | Daily Incremental |
| **Excel, Forms & CAD/Lab Uploads** | `FKE`, `FKM` | Group Leaders & Teams | `.xlsx` / CSV / CAD-Lab | Weekly Batch |
| **UTM e-Learning Roster** | `FC`, `FKE`, `FKM` | Course Lecturers | CSV / Excel Export | Per Semester (Full Load) |

---

## 2. Interview & Survey Q&A Log

| No | Question Asked | Participant(s) | Key Response / Verified Finding | Insight / Pain Point |
|---|---|---|---|---|
| 1 | Have you experienced unequal workload distribution in group assignments? | UTM Survey (`n = 37`) & 3 Interviewees (2 Students, 1 Lecturer) | `75.7%` answered frequently (`24.3%`) or sometimes (`51.4%`); interviewees confirmed imbalance happens when some members contribute less. | Unequal workload is a recurring norm rather than an edge case. |
| 2 | What are the biggest challenges managing group assignments? | UTM Survey (`n = 37`) & 3 Interviewees (2 Students, 1 Lecturer) | Poor communication (`62.2%`), unclear responsibilities (`43.2%`), difficulty tracking progress (`43.2%`), lack of cooperation (`32.4%`) and missed deadlines (`18.9%`). | Confusion over task ownership and slow chat updates delay group delivery. |
| 3 | Which communication platforms do you use and how do you monitor contributions? | UTM Survey (`n = 37`) | WhatsApp (`78.4%`) and Telegram (`43.2%`) dominate; `59.5%` rely on chat updates vs. only `16.2%` reviewing actual work. | Contribution tracking depends on informal chat messages rather than work proof. |
| 4 | How satisfied are you with current workload splits and how useful is a tracker? | UTM Survey (`n = 37`) | `54.1%` remain neutral on current fairness, while `83.7%` rate a contribution tracker very (`37.8%`) or moderately (`45.9%`) useful. | Most students feel neutral about fairness, but most would find a tracker useful. |
| 5 | Which platform features and improvements matter most to UTM teams? | UTM Survey (`n = 37`) & 3 Interviewees (2 Students, 1 Lecturer) | Progress dashboard (`62.2%`), deadline reminders (`51.4%`), task management (`48.6%`), file sharing (`43.2%`) and better communication (`73.0%`); Dr. Luqman stressed simplicity and low overhead. | Students and lecturers want one shared workspace combining tasks, deadlines, files and clear records. |

---

## 3. Empathy Map

![UTM Student Persona & Empathy Map](../assets/diagrams/persona-empathy-map.png)

| Quadrant / Element | Evidence from UTM Research (`n = 37` Survey & 3 Interviews) |
|---|---|
| **SAYS** | Asks teammates in WhatsApp to confirm which section they finished; asks who owns missing parts; calls for better communication (`73.0%`) and clearer task ownership (`54.1%`). |
| **THINKS** | Questions why active members do more work for the same group mark; doubts whether silent teammates are progressing in Drive or GitHub; sees chat replies (`59.5%`) as weak proof of effort. |
| **DOES** | Coordinates tasks across WhatsApp (`78.4%`), Telegram (`43.2%`) and Google Drive; checks progress through chat (`59.5%`) while only `16.2%` inspect actual work early; absorbs missing parts before submission. |
| **FEELS** | Neutral or uneasy about workload fairness (`54.1%` neutral); frustrated by poor communication (`62.2%`) and low cooperation (`32.4%`); stressed when unclear roles (`43.2%`) lead to late deadlines (`18.9%`). |
| **PAINS** | Unequal workload (`75.7%`) with no objective record; hard to track progress across scattered chat threads (`43.2%`); last-minute merging and missed internal deadlines (`18.9%`). |
| **GAINS** | Live progress dashboard (`62.2%`), deadline reminders (`51.4%`), clear task ownership (`48.6%`), shared file space (`43.2%`) and a contribution tracker rated useful by `83.7%` of students. |

- **Key Contradiction Between Quadrants:** `54.1%` of respondents rate workload satisfaction as neutral, yet `75.7%` experience unequal workloads and `83.7%` say a contribution tracker would be useful — showing students accept unfair splits because they lack a clear way to prove work.

---

## 4. Composite Character

| Attribute | Details (from Team Research) |
|---|---|
| **Composite Name & Role** | **Jason Lim** — UTM Undergraduate Student (frequent group contributor / coordinator) |
| **Year / Programme (UTM)** | Faculty of Computing, Universiti Teknologi Malaysia (UTM Skudai) |
| **Typical Group Size & Tools Used** | 4–5 members per project; WhatsApp (`78.4%`), Telegram (`43.2%`), Google Drive, GitHub and Figma |
| **Primary Goals** | Complete group assignments fairly with balanced workloads, clear task ownership and verifiable individual contribution records for peer grading |
| **Core Frustrations / Pain Points** | Poor communication (`62.2%`), unclear task ownership (`43.2%`), unequal workload (`75.7%`) and chat-only tracking (`59.5%`) that hides real progress |
| **Representative Summary** | *"We rely on WhatsApp replies to guess who finished what — one shared view of tasks and effort would make group work fairer."* |
| **Key Behaviors Observed** | Splits work informally in chat, chases progress manually near deadlines and merges scattered drafts under time pressure |

---

## 5. Phase Transition Assessment (Empathize → Define)

- **Checklist / Readiness Note:** Completed `n = 37` UTM student survey, 2 student interviews and 1 lecturer interview (Dr. Muhammad Luqman bin Mohd Shafie), multi-faculty data source inventory (`FC`, `FKE` and `FKM`), Empathy Map and composite character (`Jason Lim`). Verified recurring pain points justify reframing the problem in Phase 2.
- **Logged in [`LOG_ACTIVITY.md`](../LOG_ACTIVITY.md):** [x] Yes

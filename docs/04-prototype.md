# Phase 4 — Prototype & Data Engineering Pipeline

**Project:** Group Assignment & Contribution Workspace (JomKerja) · **Group:** S03-G7 (Tech Titans)  
**Navigation:** [← 03 Ideate](03-ideate.md) · **04 Prototype** · [05 Test →](05-test.md)

> **Phase Goal:** Turn JomKerja into wireframes, a multi-faculty data pipeline design (`FC`, `FKE` and `FKM`), a clickable Figma prototype and a Cross-Faculty Dashboard ready for testing.

> **Scope:** JomKerja is a proposed design. The pipeline was tested with simulated data. AWS RDS PostgreSQL is the proposed database platform, not a live deployment.

## Quick Links

| Deliverable | Open | Details |
|---|---|---|
| **High-Fidelity Prototype** | [Open in Figma](https://www.figma.com/proto/XTq5hgKjSCTvnDoUXtBeXt?node-id=6-2&starting-point-node-id=6-2) | 10 clickable screens, including the A4 Lecturer Report |
| **Cross-Faculty Dashboard** | [Open in Figma](https://www.figma.com/proto/XTq5hgKjSCTvnDoUXtBeXt?node-id=68-2&starting-point-node-id=68-2) | 6 clickable screens for coordinators and the Academic Office |
| **Low-Fidelity Wireframes** | [Open in Figma](https://www.figma.com/proto/XTq5hgKjSCTvnDoUXtBeXt?node-id=5-2&starting-point-node-id=5-2) | 4 grayscale wireframes |
| **Figma Design File** | [Open in Figma](https://www.figma.com/design/XTq5hgKjSCTvnDoUXtBeXt) | 3 pages: wireframes, prototype and dashboard |
| **Data Flow Diagram** | [Level 0](https://viewer.diagrams.net/?page-id=dfd-level-0&url=https%3A%2F%2Fraw.githubusercontent.com%2Fseahjiaxuan0364%2Fscst1133-s03-g7-design-thinking%2Fmain%2Fassets%2Fdiagrams%2Fjomkerja-dfd-level0-level1.drawio) · [Level 1](https://viewer.diagrams.net/?page-id=dfd-level-1&url=https%3A%2F%2Fraw.githubusercontent.com%2Fseahjiaxuan0364%2Fscst1133-s03-g7-design-thinking%2Fmain%2Fassets%2Fdiagrams%2Fjomkerja-dfd-level0-level1.drawio) · [Edit in draw.io](https://app.diagrams.net/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fseahjiaxuan0364%2Fscst1133-s03-g7-design-thinking%2Fmain%2Fassets%2Fdiagrams%2Fjomkerja-dfd-level0-level1.drawio) · [Source file](../assets/diagrams/jomkerja-dfd-level0-level1.drawio) | Context diagram and detailed diagram |
| **Data Engineering Lifecycle Architecture** | [View in browser](https://viewer.diagrams.net/?page-id=lifecycle&url=https%3A%2F%2Fraw.githubusercontent.com%2Fseahjiaxuan0364%2Fscst1133-s03-g7-design-thinking%2Fmain%2Fassets%2Fdiagrams%2Fjomkerja-data-engineering-lifecycle.drawio) · [Edit in draw.io](https://app.diagrams.net/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fseahjiaxuan0364%2Fscst1133-s03-g7-design-thinking%2Fmain%2Fassets%2Fdiagrams%2Fjomkerja-data-engineering-lifecycle.drawio) · [Source file](../assets/diagrams/jomkerja-data-engineering-lifecycle.drawio) | Five stages, ETL, ELT and six undercurrents |
| **Sample Data** | [Raw CSV](../assets/data/sample-contributions-raw.csv) · [Clean CSV](../assets/data/sample-contributions-clean.csv) | 312 raw records become 293 clean records: 284 valid and 9 flagged |

The draw.io links always load the latest diagram from this repository. **Edit in draw.io** opens a copy, so the repository file does not change.

---

## 1. Low-Fidelity Wireframes

We started with four grayscale wireframes in Figma. Each wireframe tests one question about one or two user needs (`N1–N7`) from [Phase 2](02-define.md).

| # | Workflow | User Need | Question Tested | Wireframe |
|---|---|---|---|---|
| 1 | **Room & Brief Split** | `N2` Decompose | Can students split a brief into equal-weight tasks? | ![Wireframe 1: Room and Brief Split](../assets/screenshots/wireframe-01-brief-split.png) |
| 2 | **Work Review & Leader Approval** | `N6` Verify | Do rubric checks and leader sign-off clarify "done"? | ![Wireframe 2: Work Review and Leader Approval](../assets/screenshots/wireframe-02-review-gate.png) |
| 3 | **Team Fairness & Contribution Record** | `N5` Quantify | Does weighted share feel fairer than chat tracking? | ![Wireframe 3: Team Fairness and Contribution Record](../assets/screenshots/wireframe-03-team-fairness.png) |
| 4 | **Bila Free? & Lecturer Report** | `N1` Communicate and `N7` Audit | Can teams lock a meeting and export proof fast? | ![Wireframe 4: Bila Free? and Lecturer Report](../assets/screenshots/wireframe-04-schedule-report.png) |

---

## 2. Data Flow Diagram

The Data Flow Diagram shows who sends and receives data across **FC** (Faculty of Computing), **FKE** (Faculty of Electrical Engineering) and **FKM** (Faculty of Mechanical Engineering).

### Level 0: Context Diagram

![Level 0 context diagram with five external entities around the JomKerja Data Platform](../assets/diagrams/dfd-level-0.png)

| External Entity | Sends to JomKerja | Receives from JomKerja |
|---|---|---|
| **Group Leaders** | Assignment briefs, rubrics and approval decisions | Assigned task plans and fairness dashboards |
| **UTM Students** | Weekly free slots and deliverable links | Tasks, best slots, rubric feedback and fairness share |
| **External Tools & e-Learning** | Commits, revisions, versions and roster CSVs | Read-only sync and export requests |
| **Course Lecturers** | None | A4 Lecturer Report (PDF) |
| **Coordinators & Academic Office** | None | Cross-Faculty Dashboard |

### Level 1: Detailed Data Flow Diagram

![Level 1 data flow diagram with five processes and three data stores](../assets/diagrams/dfd-level-1.png)

| Process | Lifecycle Stage & Name | Receives | Sends | How It Works |
|---|---|---|---|---|
| **1.0** | Generation & Ingestion · Parse Brief & Split Tasks | Briefs and rubrics from Group Leaders | Task plans to Group Leaders; tasks and faculty code to `D1` | The web workspace sends briefs and equal mark-weighted tasks through a backend REST API into PostgreSQL (`D1`), tagged with the faculty code (`site_id`). |
| **2.0** | Generation & Ingestion · Aggregate Team Availability | Weekly free slots from UTM Students; availability slots from `D1` | Updated slots to `D1`; best meeting slots to UTM Students | The backend API saves weekly free slots (*Bila Free?*) into PostgreSQL (`D1`) and ranks the top overlapping meeting times. |
| **3.0** | Ingestion & Cleaning · Ingest, Clean & Verify Evidence | Deliverable links and drafts from UTM Students; approval decisions and revision notes from Group Leaders; activity and rosters from External Tools; rubric criteria from `D1` | Sync requests to External Tools; rubric feedback to UTM Students; approved task status to `D1`; verified work logs to `D2` | A scheduled Python ETL worker loads read-only APIs, faculty files and e-Learning rosters into a raw staging table (Bronze). It runs six cleaning rules, hashes matric numbers with SHA-256 and loads clean records into `D2`. |
| **4.0** | Transformation · Compute Contribution Share | Approved task weights from `D1`; verified work logs from `D2` | Verified share % and log to `D3` | Scheduled SQL jobs join `D1` and `D2` inside PostgreSQL. They save each verified share and `< 15%` risk flag in the locked table `D3`. |
| **5.0** | Serving · Serve Dashboards & A4 Report | Tasks and room details from `D1`; work log links from `D2`; share records from `D3` | Fairness dashboards to Group Leaders; tasks and share to UTM Students; A4 Lecturer Report to Course Lecturers; Cross-Faculty Dashboard to Coordinators & Academic Office | Read-only SQL views (`v_group_fairness`, `v_faculty_fairness_summary` and `v_data_quality_summary`) feed the team workspace, A4 Lecturer Report and Cross-Faculty Dashboard. |

| Data Store | Layer | What It Holds | Written By | Read By |
|---|---|---|---|---|
| **Raw staging** | Bronze | Raw records as received. Access is restricted. | `3.0` | `3.0` |
| **D1** Rooms & Tasks | Silver | Rooms, faculty codes, rubrics, task weights and free slots | `1.0`, `2.0`, `3.0` | `2.0`, `3.0`, `4.0`, `5.0` |
| **D2** Clean Work Logs | Silver | Clean work logs without duplicates | `3.0` | `4.0`, `5.0` |
| **D3** Contribution Record | Gold | Locked share records | `4.0` | `5.0` |

Raw staging is used only inside Process 3.0, so it does not appear in the Level 1 diagram. Spreadsheets are input files only, never storage.

---

## 3. Data Engineering Lifecycle Architecture

The JomKerja app is one of four data source groups in the Generation stage. The proposed architecture covers all five Data Engineering stages and the six undercurrents (Reis and Housley, 2022).

![Data Engineering Lifecycle Architecture from Generation to Serving with ETL, ELT and six undercurrents](../assets/diagrams/data-engineering-lifecycle.png)

[View in browser](https://viewer.diagrams.net/?page-id=lifecycle&url=https%3A%2F%2Fraw.githubusercontent.com%2Fseahjiaxuan0364%2Fscst1133-s03-g7-design-thinking%2Fmain%2Fassets%2Fdiagrams%2Fjomkerja-data-engineering-lifecycle.drawio) · [Edit in draw.io](https://app.diagrams.net/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fseahjiaxuan0364%2Fscst1133-s03-g7-design-thinking%2Fmain%2Fassets%2Fdiagrams%2Fjomkerja-data-engineering-lifecycle.drawio)

### Five Stages

| Stage | Design |
|---|---|
| **1. Generation** | Four source groups: online tools, faculty files, UTM e-Learning and the JomKerja app |
| **2. Ingestion** | Daily, weekly and semester batches with Python, plus a real-time REST API for the JomKerja app |
| **3. Storage** | AWS RDS PostgreSQL with three layers: Bronze for raw data, Silver for clean data and Gold for final data (Databricks, n.d.) |
| **4. Transformation** | ETL with Python, then ELT with SQL |
| **5. Serving** | Read-only SQL views for the team workspace, A4 Lecturer Report and Cross-Faculty Dashboard |

### Why the Design Uses Both ETL and ELT

| Step | Order | What Happens | Reason |
|---|---|---|---|
| **ETL** (Process 3.0) | Clean first, then load | Python takes raw records from Bronze, applies six cleaning rules, hashes student IDs and loads Silver. | Personal data is protected before any analysis. |
| **ELT** (Process 4.0) | Load first, then calculate | SQL joins `D1` and `D2`, adds up marks, calculates each share and flags shares under 15%. Results go to Gold. | The data is already in PostgreSQL, so the calculation runs inside the database. |

### Simulated Test Run

| Raw records | Duplicates removed | Records flagged | Valid records | Student shares | Groups | Students under 15% |
|---|---|---|---|---|---|---|
| 312 | 19 | 9 | 284 | 124 | 31 | 16 |

### Six Undercurrents

| Undercurrent | How It Applies |
|---|---|
| **Security** | Access by role, SHA-256 student IDs and PDPA 2010 consent |
| **Data management** | Owners are lecturers, stewards are coordinators and the custodian is the UTM IT Unit |
| **DataOps** | Checks record counts and personal data after each run |
| **Data architecture** | One template and one `site_id` for each faculty |
| **Orchestration** | Runs daily, weekly and semester batches in order |
| **Software engineering** | Python pipeline, SQL tables and views and GitHub versions |

---

## 4. Data Template, Ingestion Plan & Cleaning Rules

### Standard Data Template

Every faculty uses the same PostgreSQL columns. A new site only needs a new `site_id`.

| `site_id` | `course_code` | `group_id` | `member_hash` | `source_type` | `task_weight_pct` | `verified_marks` | `status` | `submitted_at` |
|---|---|---|---|---|---|---|---|---|
| `FC` | `SCST1133` | `S03-G7` | `USR-1147B62C` | `GITHUB_API` | `13` | `10` | `Approved` | `2026-12-22` |

The [clean CSV](../assets/data/sample-contributions-clean.csv) also holds `source_ref`, `due_at`, `is_on_time` and `quality_flag` for tracing and checks.

### Ingestion Plan

| Data Source | Faculty | Method | Frequency | Load Type |
|---|---|---|---|---|
| JomKerja app (tasks, approvals, free hours and work links) | `FC`, `FKE`, `FKM` | REST API | Real time, on submit | Each change |
| GitHub | `FC` | Read-only API | Daily at 00:00 | New records only |
| Google Docs | `FC`, `FKE` | Read-only API | Daily at 00:00 | New records only |
| Figma | `FC`, `FKM` | Read-only API | Daily at 00:00 | New records only |
| Excel, Forms and CAD/lab files | `FKE`, `FKM` | File upload | Weekly | New records by date |
| UTM e-Learning rosters | `FC`, `FKE`, `FKM` | File import | Once per semester, Week 1 | Full load |

### Six Cleaning Rules

| Rule | What It Does | Before (Raw) | After (Clean) |
|---|---|---|---|
| **1. Faculty Code** | Changes all faculty spellings to official codes | `"Comp Science"`, `"fc"`, `"F.K.E"`, `"Mech Eng"` | `FC`, `FKE`, `FKM` |
| **2. Matric & PDPA** | Checks the UTM format, trims spaces and hashes with SHA-256 | `"a26cs0203 "`, `" a25ke0226"`, blank or bad matric | `USR-1147B62C`; 4 records flagged `FLAG_MISSING_OR_BAD_MATRIC` |
| **3. Date Format** | Uses one date format (`YYYY-MM-DD`) | `"22/12/2026"`, `"Dec 22, 2026"`, `"23-12-2026"` | `2026-12-22`, `2026-12-22`, `2026-12-23` |
| **4. Duplicates** | Keeps one copy of each submission | `PR #14` received twice | `PR #14` kept once; 19 duplicates removed in total |
| **5. Mark Limits** | Checks marks are between 0 and the task weight | `verified_marks = -5` (`FKE`, `E01-G3`) | 5 records flagged `FLAG_INVALID_MARK_RANGE` |
| **6. Source Names** | Maps each tool or file name to one `source_type` | `"GitHub"`, `"github api"` | `GITHUB_API` |

**Result:** 312 raw records become 293 records in `D2`: 284 valid and 9 flagged. Only valid records count towards contribution shares.

---

## 5. Governance, Access Control & PDPA 2010

| Area | Responsible Role / Scope | Policy & Safeguards |
|---|---|---|
| **Ownership & Stewardship** | Owners: Course Lecturers · Stewards: Faculty Coordinators · Custodian: UTM IT Unit | Lecturers own their course records. Coordinators maintain the shared template and definitions. The UTM IT Unit runs backups and security. |
| **Role-Based Access** | Student · Course Lecturer · Faculty Coordinator · Academic Office | Students see their own group. Lecturers see their own classes. Faculty Coordinators see groups in their own faculty and the average of all faculties. The Academic Office sees all faculties without student names. |
| **Shared Definitions** | All faculties and dashboards | *Verified Contribution* means linked work and leader approval. *Free-Riding Risk* means under 15% of the group's verified marks. In the student app, *At risk* also covers members with overdue tasks. |
| **PDPA 2010 Protection** | Student names, matric numbers and external handles | Consent notice on room join, read-only access with no passwords stored, personal IDs hidden before comparing faculties and old records cleared after the semester |

---

## 6. High-Fidelity Prototype Walkthrough

The [ten-screen Figma prototype](https://www.figma.com/proto/XTq5hgKjSCTvnDoUXtBeXt?node-id=6-2&starting-point-node-id=6-2) covers the full student workflow. These six screens match the report walkthrough (A to F).

| Screen | User Need | What It Shows | Data Store | Screenshot |
|---|---|---|---|---|
| **A. Brief Split & Task Weights** | `N2` Decompose | The leader splits the work into tasks balanced by marks and checks the marks per teammate. | `D1` | ![Brief Split and Task Weights](../assets/screenshots/jomkerja-01-brief-split.png) |
| **B. Work Review & Approval** | `N6` Verify | Sifu checks submitted work against the rubric (`82/100`, Pass). The leader makes the final approval. | `D1`, `D2` | ![Work Review and Approval](../assets/screenshots/jomkerja-02-deliverable-review.png) |
| **C. Team Contribution Record** | `N3` Track and `N5` Quantify | The team sees each member's verified share, on-time rate and overdue tasks. Read-only GitHub, Google Drive and Figma links can be connected. | `D3` | ![Team Contribution Record](../assets/screenshots/jomkerja-03-team-fairness.png) |
| **D. Pre-Submission Rubric Check** | `N6` Verify | Sifu estimates the grade and lists missing rubric parts before submission. | `D1` | ![Pre-Submission Rubric Check](../assets/screenshots/jomkerja-04-rubric-check.png) |
| **E. Bila Free? Team Schedule** | `N1` Communicate and `N4` Remind | Members mark free hours. JomKerja ranks the best meeting times with WhatsApp and Calendar links. | `D1` | ![Bila Free? Team Schedule](../assets/screenshots/jomkerja-05-bila-free-schedule.png) |
| **F. Printable A4 Lecturer Report** | `N7` Audit | The lecturer sees verified marks, shares, on-time rate and work evidence in one report. | `D1`, `D2`, `D3` | ![Printable A4 Lecturer Report](../assets/screenshots/jomkerja-06-lecturer-report.png) |

---

## 7. Cross-Faculty Dashboard

The [six-screen dashboard](https://www.figma.com/proto/XTq5hgKjSCTvnDoUXtBeXt?node-id=68-2&starting-point-node-id=68-2) is for Faculty Coordinators and the Academic Office. It shows which groups are at risk, which work is late and which records need fixing.

![Cross-Faculty Dashboard with Overview, Computing, Group S03-G2 and Data quality screens](../assets/diagrams/faculty-comparison-dashboard.png)

| Screen | Question Answered | Result (Simulated) |
|---|---|---|
| [Overview](https://www.figma.com/proto/XTq5hgKjSCTvnDoUXtBeXt?node-id=68-2&starting-point-node-id=68-2) | Which groups need attention first? | 16 of 31 groups at risk; 248 of 284 records on time (87.3%) |
| [Computing](https://www.figma.com/proto/XTq5hgKjSCTvnDoUXtBeXt?node-id=68-419&starting-point-node-id=68-2) | Which `FC` groups are at risk? | 4 of 12 groups |
| [Electrical Engineering](https://www.figma.com/proto/XTq5hgKjSCTvnDoUXtBeXt?node-id=68-904&starting-point-node-id=68-2) | Which `FKE` groups are at risk? | 6 of 10 groups |
| [Mechanical Engineering](https://www.figma.com/proto/XTq5hgKjSCTvnDoUXtBeXt?node-id=68-1345&starting-point-node-id=68-2) | Which `FKM` groups are at risk? | 6 of 9 groups |
| [Group S03-G2](https://www.figma.com/proto/XTq5hgKjSCTvnDoUXtBeXt?node-id=68-1764&starting-point-node-id=68-2) | Why is this group at risk? | One member has a 12% share, below the 15% minimum |
| [Data quality](https://www.figma.com/proto/XTq5hgKjSCTvnDoUXtBeXt?node-id=68-2167&starting-point-node-id=68-2) | Which records need fixing? | 9 records: 5 with marks outside the limit and 4 with a student ID problem |

### Faculty Comparison

| Faculty | Groups | Groups at Risk | Students Under 15% | On Time | Average Balance |
|---|---|---|---|---|---|
| **FC** Computing | 12 | 4 | 4 of 48 | 91.8% | 89.3% |
| **FKE** Electrical Engineering | 10 | 6 | 6 of 40 | 82.6% | 80.8% |
| **FKM** Mechanical Engineering | 9 | 6 | 6 of 36 | 86.6% | 77.0% |
| **All faculties** | 31 | 16 | 16 of 124 | 87.3% | 83.0% |

- **At risk:** one member has under 15% of the group's verified marks.
- **Balance:** 100% minus the gap between the highest and lowest share.
- **Privacy:** student IDs are hashed and no student names appear.

> **Simulated data:** All dashboard values come from the sample CSV files (312 raw and 284 valid records). They are not real UTM student results.

---

## 8. Phase Transition Check (Prototype → Test)

- [x] Four wireframes, each with one question and one or two user needs.
- [x] Level 0 and Level 1 Data Flow Diagrams with matching data flows and an editable draw.io file.
- [x] Data Engineering Lifecycle Architecture with five stages, ETL, ELT and six undercurrents.
- [x] Data template, ingestion plan, six cleaning rules and sample data before and after cleaning.
- [x] Governance, access control and PDPA 2010 rules.
- [x] Ten-screen prototype and six-screen dashboard ready for [Phase 5 testing](05-test.md).
- [x] Work recorded in [`LOG_ACTIVITY.md`](../LOG_ACTIVITY.md).

## References

- Databricks (n.d.). [What is the medallion lakehouse architecture?](https://docs.databricks.com/aws/en/lakehouse/medallion)
- Personal Data Protection Act 2010 (Act 709), Laws of Malaysia. [pdp.gov.my](https://www.pdp.gov.my/)
- Reis, J. and Housley, M. (2022). *Fundamentals of Data Engineering: Plan and Build Robust Data Systems*. Sebastopol, CA: O'Reilly Media.

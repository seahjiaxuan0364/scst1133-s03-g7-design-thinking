# Phase 3 — Ideate

**Project:** Group Assignment & Contribution Workspace (JomKerja) · **Group:** S03-G7 (Tech Titans)  
**Navigation:** [← 02 Define](02-define.md) · **03 Ideate** · [04 Prototype →](04-prototype.md)

> **Phase Goal:** Conduct divergent brainstorming, evaluate **3–5 data-based solution concepts** that address the defined user needs and justify the selected solution for prototyping.

---

## 1. Divergent Brainstorming Notes & Proof

- **Session Date:** 26 Dec 2026
- **Participants:** Siti Nuraishah binti Mohd Hatta (`A26CS0377`, Group S03-G7) + 2 UTM Student Stakeholders (Survey Respondents, FC & FKE)
- **Technique Used:** In-Person Stakeholder Co-Design / HMW Brainstorming Session *(findings brought back to Group S03-G7 for Three Lenses scoring)*

**Brainstorming Rules Followed (Topic 4):**
- [x] One conversation at a time
- [x] Go for quantity
- [x] Headline
- [x] Build on ideas of others
- [x] Encourage wild ideas
- [x] Be visual
- [x] Stay on topic / keep POV visible
- [x] Defer judgement

**Raw Ideas Captured:**
- Automated weekly WhatsApp reminder for overdue tasks
- Simple task weight percentage split right from Week 1
- One link to view GitHub, Google Docs and Figma progress without switching apps

---

## 2. Data-Based Solution Comparison (3–5 Ideas)

| Idea # | Solution Concept | Data Inputs & Processing | Pros | Cons / Risks | Three Lenses (Desirable / Feasible / Viable) | Weighted Score (Scale 1–5) |
|---|---|---|---|---|---|---|
| **1** | **WhatsApp Contribution Bot** | Chat check-in messages parsed into a simple tally | Zero setup; uses WhatsApp (`78.4%`) | Self-reported replies & message counts only; no actual work quality, GitHub/Docs/Figma proof or lecturer report | Desirable: Low · Feasible: High · Viable: Low | **2.50** (4th) |
| **2** | **Shared Excel Weighted Tracker** | Manual spreadsheet rows updated by group leaders across faculties | Familiar format; simple weighted formula | Relies on manual entry; lacks authentication of recorded activities; broken formats and conflicting copies across sites | Desirable: Low · Feasible: High · Viable: Medium | **2.40** (5th) |
| **3** | **UTM e-Learning Peer Plugin** | End-of-semester peer rating forms exported from UTM e-Learning | Direct lecturer integration | Captures subjective end-of-semester ratings only; no live task tracking or multi-tool work logs | Desirable: Medium · Feasible: Medium · Viable: High | **2.70** (2nd) |
| **4** | **GitHub-Only Commit Dashboard** | Automated read-only GitHub API commit & PR counts | Objective code logs with low manual entry | Fits Computing (`FC`) coding courses only; unsuitable for non-coding roles and excludes `FKE`/`FKM` Docs, CAD and Excel work | Desirable: Low · Feasible: Medium · Viable: Low | **2.65** (3rd) |
| **5** | **JomKerja Unified Workspace (Selected)** | Room tasks + read-only GitHub, Google Docs, Figma APIs, weekly Excel/Forms/CAD uploads & e-Learning rosters standardized by `site_id` + SHA-256 hashing | Connects all faculty tools; automated ingestion, cleaning & PDPA 2010 privacy; A4 Lecturer Report + Cross-Faculty Dashboard | Requires initial room setup and student consent on join | Desirable: High (`83.7%` value) · Feasible: High (standard template + read-only sync) · Viable: High (scales across `FC`/`FKE`/`FKM`) | **4.80** (1st — Selected) |

**Weighted Scoring Breakdown (Table 6 — Scale 1–5):**

| Solution Idea | Fairness (25%) | Easy to Use (20%) | Multi-Tool (20%) | Lecturer Review (20%) | Campus Fit (15%) | Total Score |
|---|---|---|---|---|---|---|
| **1. WhatsApp Contribution Bot** | 2 | 5 | 1 | 1 | 4 | **2.50** (4th) |
| **2. Shared Excel Weighted Tracker** | 3 | 2 | 1 | 3 | 3 | **2.40** (5th) |
| **3. UTM e-Learning Peer Plugin** | 2 | 3 | 1 | 4 | 4 | **2.70** (2nd) |
| **4. GitHub-Only Commit Dashboard** | 3 | 2 | 2 | 4 | 2 | **2.65** (3rd) |
| **5. JomKerja Unified Workspace (Selected)** | 5 | 4 | 5 | 5 | 5 | **4.80** (1st) |

![Ideation Rules, Three Lenses & Solution Evaluation Matrix](../assets/diagrams/ideation-matrix.png)

---

## 3. Selected Solution Rationale

During Ideate, our team generated multiple concepts and narrowed them down using eight brainstorming rules (including deferring judgement, aiming for quantity and staying on topic). We shortlisted the most rational, most likely to delight and most unexpected options before comparing five data-driven solutions across Desirable, Feasible and Viable criteria: a WhatsApp Contribution Bot, a Shared Excel Weighted Tracker, a UTM e-Learning Peer Plugin, a GitHub-Only Commit Dashboard and **JomKerja Unified Workspace**. JomKerja ranked first (`4.80/5.00`) because it scored highest for fairness, multi-tool support, lecturer review and campus fit.

- **Shortlist Voting Mix (Topic 4):** Most Rational — *UTM e-Learning Peer Plugin* (`2.70`) · Most Unexpected — *GitHub-Only Commit Dashboard* (`2.65`) · Most Likely to Delight — **JomKerja Unified Workspace** (`4.80`, Selected).
- **Selected Solution:** **JomKerja Unified Workspace** — a multi-faculty project workspace and data pipeline that standardises tasks, schedules and read-only tool activity under a shared faculty code (`site_id`).
- **Needs Addressed (from `docs/02-define.md`):** Directly covers `N1` (Communicate), `N2` (Decompose), `N3` (Track), `N4` (Remind), `N5` (Quantify), `N6` (Verify) and `N7` (Audit).
- **Data Engineering Justification (from Team Report):**
  - The four alternative concepts fell short against multi-faculty requirements (`N1–N7`): the **Shared Excel Tracker** (`2.40/5.00`) relies on manual entry without activity authentication; the **WhatsApp Bot** (`2.50/5.00`) counts messages rather than work quality; the **GitHub-Only Dashboard** (`2.65/5.00`) fits coding courses in `FC` but excludes non-coding roles plus `FKE` and `FKM`; and the **e-Learning Peer Plugin** (`2.70/5.00`) captures subjective end-of-semester ratings instead of live evidence.
  - **JomKerja (`4.80/5.00`)** solves the problem through a structured data engineering pipeline: it ingests read-only activity logs from **GitHub, Google Docs, Figma and Excel/CAD uploads** via APIs and batch imports, cleans and organises them under one shared `site_id` schema, protects student privacy using **SHA-256 hashing (`PDPA 2010`)** and serves results as both a printable **A4 Lecturer Report** and a **Cross-Faculty Dashboard**.
- **Why This Solution Won:**
  - **Highest Overall Score (`4.80 / 5.00`):** Outperformed all single-tool alternatives on Fairness (`5/5`), Multi-Tool Consolidation (`5/5`), Lecturer Review (`5/5`) and Campus Fit (`5/5`).
  - **Cross-Faculty Scalability:** Works across `FC`, `FKE` and `FKM` by unifying GitHub, Google Docs, Figma, Excel/Forms/CAD uploads and e-Learning rosters instead of locking into code-only metrics.
  - **Low Manual Overhead & Objective Proof:** Replaces chat-based guesswork (`59.5%`) with automated daily ingestion, data cleaning, PDPA privacy safeguards and a printable A4 Lecturer Report.

---

## 4. Phase Transition Assessment (Ideate → Prototype)

- **Checklist / Readiness Note:** Five data-based solution ideas were compared using weighted criteria and Three Lenses evaluation; JomKerja (`4.80/5.00`) was selected and mapped directly to user needs (`N1–N7`) and multi-faculty data flows for Phase 4 prototyping.
- **Logged in [`LOG_ACTIVITY.md`](../LOG_ACTIVITY.md):** [x] Yes

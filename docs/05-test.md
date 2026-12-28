# Phase 5 — Test

**Project:** Group Assignment & Contribution Workspace (JomKerja) · **Group:** S03-G7 (Tech Titans)  
**Navigation:** [← 04 Prototype](04-prototype.md) · **05 Test** · [06 Reflections →](06-reflections.md)

> **Phase Goal:** Evaluate the usability, functionality and multi-faculty data template fit of the JomKerja prototype through structured tasks, record feedback and define concrete refinements.

---

## 1. Usability Testing Protocol

The Test phase evaluates whether JomKerja meets users' needs and solves the problems identified during Empathize and Define. Five usability testing tasks cover task allocation, work submission and approval, contribution tracking, meeting scheduling and lecturer reporting across `FC`, `FKE` and `FKM`.

- **Test Period:** 26 Dec 2026 – 28 Dec 2026
- **Prototype Tested:** [Figma Interactive Prototype — JomKerja](https://www.figma.com/proto/XTq5hgKjSCTvnDoUXtBeXt?node-id=6-2&starting-point-node-id=6-2) · [Multi-Faculty Comparison Dashboard](../assets/diagrams/faculty-comparison-dashboard.png) · [Anonymous Test Survey (Google Form)](https://docs.google.com/forms/d/e/1FAIpQLSdelgrrZ_X4d0I7y_JCgINLhlOCjC5MGFBJuaT2pqOCmtmSKg/viewform)
- **Facilitators:** Nur Amni Najiha binti Nor Hizam (Test Lead) · Muhammad Amir Mujahid Nasrullah bin Imam Sunaryo (Prototype & Evaluation Form Setup)
- **Evidence Photos Slot:** `![Usability Test](../assets/evidence/usability-test-01.jpg)` *(pending live session photo)*

**Facilitator Testing Guidelines (Topic 4):**
- Let users experience the prototype without explaining it first.
- Observe what they do and ask open-ended "why" questions.
- Prototype as if you are right, test as if you are wrong — use findings to refine the prototype or redefine the problem.
- **Multi-Site Accuracy Check (Data Engineering):** Check whether users across faculties (`FC`, `FKE` and `FKM`) can find their answer, verify how figures match their records and flag template, rule or dashboard gaps.

![Five-Task Usability Test Plan and Feedback Loop](../assets/diagrams/testing-feedback-loop.png)

| Task # | Scenario / Prompt Given to Participant | Target | Evaluation Result (Simulated, `n = 12`) |
|---|---|---|---|
| **T1** | Open project room & split brief into weighted tasks | Completion `>= 85%`, Ease `>= 4.0/5` | `100%` completed, Ease `4.42/5` *(Pass)* |
| **T2** | Submit link & review Sifu rubric + leader approval | Completion `>= 85%`, Clarity `>= 4.0/5` | `100%` completed, Clarity `4.33/5` *(Pass)* |
| **T3** | Check Contribution Record & explain member `%` share | Fairness Trust `>= 4.2/5` | Fairness `4.75/5`, PDPA Trust `4.42/5` *(Pass)* |
| **T4** | Navigate full workflow including *Bila Free?* without help | Completion `>= 90%` | `100%` completed (`75%` easy, `25%` minor hesitation) *(Pass)* |
| **T5** | Review A4 Lecturer Report & Multi-Faculty Dashboard | Clarity `>= 4.2/5` | A4 Report `4.67/5`, Dashboard `4.25/5` *(Pass)* |

---

## 2. Evaluation Results Summary (`n = 12`, Simulated Sample)

> **Simulated Sample Notice:** As permitted by the SCST1133 Data Engineering Guide when clearly disclosed, an anonymous multi-faculty evaluation sample (`n = 12` simulated responses across `FC`: 5, `FKE`: 4 and `FKM`: 3 — comprising 4 Group Leaders, 6 Team Members and 2 Course Lecturers) was collected via the project Google Form to validate usability, standard template fit and PDPA governance clarity.

![Usability Testing and Feedback Results (Simulated Sample, n = 12)](../assets/diagrams/testing-results.png)

| Evaluation Dimension | Result (`n = 12`) | Target / Benchmark | Status |
|---|---|---|---|
| **Fairer Than WhatsApp / Chat** | `4.75 / 5.00` | `>= 4.20 / 5.00` | Pass |
| **A4 Lecturer Report Usefulness** | `4.67 / 5.00` | `>= 4.20 / 5.00` | Pass |
| **Task Split Ease (`T1`)** | `4.42 / 5.00` | `>= 4.00 / 5.00` | Pass |
| **PDPA Privacy & Hashing Trust (`T3`)** | `4.42 / 5.00` | `>= 4.20 / 5.00` | Pass |
| **Work Review & Approval Clarity (`T2`)** | `4.33 / 5.00` | `>= 4.00 / 5.00` | Pass |
| **Multi-Faculty Dashboard Readability (`T5`)** | `4.25 / 5.00` | `>= 4.20 / 5.00` | Pass |
| **End-to-End Prototype Navigation (`T4`)** | `75.0%` easy · `25.0%` minor hesitation · `0%` stuck | `>= 90%` completion | Pass (`100%`) |
| **Faculty Template Fit (`FC`, `FKE` and `FKM`)** | `33.3%` close fit · `50.0%` minor tweaks · `16.7%` partial (`FKM` CAD/lab proof) | Actionable gaps captured | Validated |

**Overall Patterns Identified:**
- **Strengths:** Respondents rated verified contribution tracking (`4.75/5`) and the printable A4 Lecturer Report (`4.67/5`) highest, confirming strong value over informal chat updates. All 12 responses completed the full workflow with `0%` stuck users and strong PDPA trust (`4.42/5`).
- **Key Improvement Requests:** Half of respondents (`50.0%`) asked for a weekly contribution trend view, `33.3%` asked for a clearer explanation of the `< 15%` free-riding risk badge, `33.3%` (`FKM`/`FKE`) requested CAD, MATLAB and lab file types in the template, `25.0%` requested CSV/Excel export and `16.7%` suggested simpler DFD labels.

---

## 3. Final Refinements & Recommendations

| Priority | Issue Found in Testing | Proposed Refinement / Action | Status |
|---|---|---|---|
| **High** | `FKM` and `FKE` projects use CAD drawings, MATLAB scripts and lab sheets not listed in the original source types (`33.3%`) | Add `CAD_LAB_UPLOAD` as an accepted `source_type` in the standard `site_id` data template | Applied in Template |
| **High** | Users wanted clearer explanation of what triggers the `< 15%` Free-Riding Risk flag (`33.3%`) | Add an explicit `< 15%` threshold legend and tooltip on the Comparison Dashboard and A4 Lecturer Report | Applied in Spec |
| **Medium** | Lecturers and coordinators requested weekly progress trends (`50.0%`) and raw table export (`25.0%`) | Add a weekly contribution trend chart and CSV/Excel download action to the Serving layer | Planned — Next Release |
| **Low / Future** | Minor technical phrasing in diagram labels slowed first-time readers (`16.7%`) | Replace technical terms with plain stakeholder labels across Level-0 and Level-1 DFDs | Applied in DFD |

---

## 4. End-of-Project Demonstration Assessment

- **End-of-Project Assessment Note:** All five usability targets passed across the simulated `n = 12` multi-faculty evaluation sample (`FC`, `FKE` and `FKM`), validating problem-solution fit and yielding four targeted improvements to the data template, dashboard clarity and DFD readability prior to final report and video submission.
- **Logged in [`LOG_ACTIVITY.md`](../LOG_ACTIVITY.md):** [x] Yes

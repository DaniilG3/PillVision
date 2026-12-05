# PillVision

**Team:** PillVision  
**Members:** Daniil Goncharuk, Nekruz Ashrapov, Max Shapiro

## 1. Task List

| Task ID | Task | Owner |
| --- | --- | --- |
| T1 | Design the C6 Counting Tray and C7 Lighting Assembly layout, including mounting interfaces with C3 Camera, C4 Hardware Controller, and C5 Vibration Assembly | Daniil Goncharuk |
| T2 | Develop C3 Camera mounts and a capture adapter compatible with the C6 Counting Tray and C7 Lighting Assembly layout | Max Shapiro |
| T3 | Specify the /api/v1 endpoints and I1–I6/I12–I13 message contracts for C2 Vision Coordinator | Daniil Goncharuk |
| T4 | Develop the C2 Vision Coordinator classify/count workflow, result acceptance, MongoDB persistence, and bounded three-pulse retry logic | Daniil Goncharuk |
| T5 | Research and prepare labeled pill-image datasets for C8 Inference Model / Software | Max Shapiro |
| T6 | Develop and benchmark the YOLO11n-seg pill instance-counting model for C8 Inference Model / Software | Max Shapiro |
| T7 | Develop and benchmark the YOLO11n-cls cluttered-versus-flat classifier for C8 Inference Model / Software | Max Shapiro |
| T8 | Specify D1 CountingSession, Observation, and InferenceResult records and MongoDB/CSV export mapping for C2 Vision Coordinator | Daniil Goncharuk |
| T9 | Develop the C1 User Interface for start/reset, count/confidence display, manual review, and session history/export | Nekruz Ashrapov |
| T10 | Design the C6 Counting Tray isolation from C3 Camera during C5 Vibration Assembly pulses | Daniil Goncharuk |
| T11 | Validate C2/C8 pill-count accuracy and confidence for empty, touching, and overlapping scenes under C7 Lighting Assembly conditions and after vibration | Nekruz Ashrapov |
| T12 | Develop C4 Hardware Controller bounded motor-control firmware and C5 Vibration Assembly actuator mounting for the C6 Counting Tray | Max Shapiro |
| T13 | Test C2 Vision Coordinator error paths, C4 Hardware Controller drive-off cutoff, stale C8 Inference Model / Software results, and bounded retries | Nekruz Ashrapov |
| T14 | Test the integrated C1–C8 capture, classify, vibrate-if-needed, settle, recapture, count, and operator-review sequence | Nekruz Ashrapov |
| T15 | Document C1–C8 validation evidence, risk outcomes, and the final demonstration procedure | Nekruz Ashrapov |

**Primary task counts:** Daniil Goncharuk — 5 (T1, T3, T4, T8, T10); Nekruz Ashrapov — 5 (T9, T11, T13, T14, T15); Max Shapiro — 5 (T2, T5, T6, T7, T12).

These are implementation task owners, while D0 lists subsystem responsibilities. The plan keeps core subsystem development aligned with D0; shared contributions appear in Table 2.

## 2. Milestones List

Course deliverables are listed by course week. Dates for upcoming deliverables and implementation milestones are team planning dates.

### Course deliverables

| ID | Milestone / deliverable | Due date / week | Status | Demonstration; evidence; verifier |
| --- | --- | --- | --- | --- |
| CM01 | Project-Description.md and team formation | Week 1, Fall 2026 | Complete | Defines project, team, and advisor; verify against repository project description; team + advisor. |
| CM02 | D0 high-level architecture | Week 5, Fall 2026 | Complete | Defines C1–C8 and I1–I13, data flow, physical arrangement, and original subsystem ownership; verify by D0 PDF and walkthrough; team + advisor. |
| CM03 | D1 detailed design | Week 6, Fall 2026 | Complete | Describes C2/C8 model, session data entities, algorithm, APIs, and technology choices; verify by D1 artifact and review; team + advisor. |
| CM04 | D2 detailed design and peer review | Week 7, Fall 2026 | Complete | Documents edge handling, revised operational flow, decisions, and review questions; verify by D2 PDF and review notes; team + advisor. |
| CM05 | Task List and project plan | Nov 13, 2026 (Week 8) | Planned | Contains the 15-task list, milestone checks, timeline, effort totals, WBS, and risks; verify the Markdown and PDF deliverables; team + instructor. |
| CM06 | Requirements and technical specification | Nov 20, 2026 (Week 9) | Planned | Maps functional/nonfunctional requirements to measurable design and API specifications; verify both reviewed documents; team + instructor. |
| CM07 | Test and validation plan | Nov 27, 2026 (Week 10) | Planned | Documents counting, lighting, clustering, uncertainty, motion cutoff, and failure test cases; verify a reviewable test matrix; team + instructor. |
| CM08 | Ethics and constraints review | Dec 4, 2026 (Week 11) | Planned | Addresses safety, data/images, limitations and implementation constraints; verify written review; team + instructor. |
| CM09 | Technical communication materials | Dec 11, 2026 (Week 12) | Planned | Explains scope, architecture and test intentions; verify slide/communication drafts and review feedback; team + instructor. |
| CM10 | Oral presentation I | Dec 16, 2026 (Week 13) | Planned | Presents the design and engineering tradeoffs; verify slides, presentation and feedback; team + instructor. |
| CM11 | Oral presentation II | Dec 18, 2026 (Week 14) | Planned | Presents the design revision and implementation plan; verify slides, presentation and feedback; team + instructor. |


### Implementation milestones (CS 5002)

| ID | Checkable milestone | Planned date | Demonstration; evidence; verifier |
| --- | --- | --- | --- |
| M1 | Physical concept approved | Nov 25, 2026 | T1 produces tray/lighting envelope and mounting interfaces; inspect layout, clearance checklist, and component list; Daniil + Max + team. |
| M2 | Dataset and coordinator contract ready | Dec 4, 2026 | T3/T5 provide approved API/message contracts and representative dataset selections; inspect interface mapping, labels and source log; Daniil + Max + advisor. |
| M3 | Session and isolation design reviewed | Dec 18, 2026 | T8/T10 specify session data/CSV mapping and camera-to-tray isolation; walk through schemas and isolation drawing; Daniil + team. |
| M4 | Bench prototype alpha | Jan 29, 2027 | T2/T4/T6/T12 demonstrate C3 image acquisition, C8 segmentation result, C2 orchestration and a C4 bounded motor pulse; observe live bench run and log; team + advisor. |
| M5 | Classifier readiness check | Feb 12, 2027 | T7 distinguishes flat/cluttered test scenes and records accuracy/latency; inspect held-out examples, metric sheet, and model revision; Max + team. |
| M6 | UI and accuracy baseline reviewed | Feb 26, 2027 | T9/T11 show C1 count/review displays and known-count test results under varied conditions; review test sheet and recorded UI run; Nekruz + Max + Daniil + advisor. |
| M7 | Failure-path check | Mar 12, 2027 | T13 verifies invalid frames, stale C8 output, hardware timeout, I6 drive-off and retry limit; run fault-injection checklist; Nekruz + Max + Daniil. |
| M8 | Integrated counting demonstration | Apr 1, 2027 | T14 demonstrates C1–C8 capture, classify, optional vibration, settling and review; inspect end-to-end recording/log; team + advisor. |
| M9 | Final test documentation ready | Apr 13, 2027 | T15 delivers reproducible test records, risk outcomes, and demo steps; review signed-off test package; Nekruz + team. |
| M10 | Final demonstration / expo target | Apr 16, 2027 | Present working prototype and measured counts, uncertainty and controlled vibration after protected rehearsal; live demonstration and reviewer questions; team + advisor. |


Milestones M1–M10 are spaced at approximately 1–3-week checkpoints where practicable, with the long winter pause explicitly excluded from active work. The milestones are *planned*, not claims of finished implementation.

## 3. Table 1 - Timeline

**Scheduling assumptions:** Nonworking periods are Nov 26–27, 2026 (Thanksgiving team break), Dec 21, 2026–Jan 10, 2027 (winter break), and Mar 15–19, 2027 (spring break). A task’s **work finish** excludes its own buffer; **committed finish** is after the reserved buffer. Every task has 5 or 10 active workdays plus 1 or 2 **additional working buffer days (20%)**. Team members may perform separate, nonconflicting work simultaneously. The protected milestone blocks are additional no-new-feature periods and are not counted as task buffer.

| ID | Task statement (D0 module) | Owner | Start | Work finish | Task buffer (20%) | Committed finish | Depends on | Risks |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | Design the C6 Counting Tray and C7 Lighting Assembly layout, including mounting interfaces with C3 Camera, C4 Hardware Controller, and C5 Vibration Assembly | Daniil Goncharuk | Nov 16, 2026 | Nov 20, 2026 | Nov 23 (1 day) | Nov 23, 2026 | None | R2, R3, R6 |
| T2 | Develop C3 Camera mounts and a capture adapter compatible with the C6 Counting Tray and C7 Lighting Assembly layout | Max Shapiro | Dec 9, 2026 | Jan 12, 2027 | Jan 13–14 (2 days) | Jan 14, 2027 | T1, T10 | R3, R6 |
| T3 | Specify the /api/v1 endpoints and I1–I6/I12–I13 message contracts for C2 Vision Coordinator | Daniil Goncharuk | Nov 16, 2026 | Nov 20, 2026 | Nov 23 (1 day) | Nov 23, 2026 | None | R5 |
| T4 | Develop the C2 Vision Coordinator classify/count workflow, result acceptance, MongoDB persistence, and bounded three-pulse retry logic | Daniil Goncharuk | Jan 11, 2027 | Jan 22, 2027 | Jan 25–26 (2 days) | Jan 26, 2027 | T3, T8 | R5 |
| T5 | Research and prepare labeled pill-image datasets for C8 Inference Model / Software | Max Shapiro | Nov 16, 2026 | Nov 20, 2026 | Nov 23 (1 day) | Nov 23, 2026 | None | R1, R4, R9 |
| T6 | Develop and benchmark the YOLO11n-seg pill instance-counting model for C8 Inference Model / Software | Max Shapiro | Jan 11, 2027 | Jan 22, 2027 | Jan 25–26 (2 days) | Jan 26, 2027 | T5 | R1, R4, R9 |
| T7 | Develop and benchmark the YOLO11n-cls cluttered-versus-flat classifier for C8 Inference Model / Software | Max Shapiro | Feb 1, 2027 | Feb 5, 2027 | Feb 8 (1 day) | Feb 8, 2027 | T5, T6 | R1, R4, R9 |
| T8 | Specify D1 CountingSession, Observation, and InferenceResult records and MongoDB/CSV export mapping for C2 Vision Coordinator | Daniil Goncharuk | Nov 24, 2026 | Dec 9, 2026 | Dec 10–11 (2 days) | Dec 11, 2026 | T3 | R5 |
| T9 | Develop the C1 User Interface for start/reset, count/confidence display, manual review, and session history/export | Nekruz Ashrapov | Feb 8, 2027 | Feb 19, 2027 | Feb 22–23 (2 days) | Feb 23, 2027 | T3, T4 | R5, R7 |
| T10 | Design the C6 Counting Tray isolation from C3 Camera during C5 Vibration Assembly pulses | Daniil Goncharuk | Nov 30, 2026 | Dec 4, 2026 | Dec 7 (1 day) | Dec 7, 2026 | T1 | R2, R3, R6 |
| T11 | Validate C2/C8 pill-count accuracy and confidence for empty, touching, and overlapping scenes under C7 Lighting Assembly conditions and after vibration | Nekruz Ashrapov | Feb 9, 2027 | Feb 22, 2027 | Feb 23–24 (2 days) | Feb 24, 2027 | T6, T7, T12 | R1, R3, R4, R7 |
| T12 | Develop C4 Hardware Controller bounded motor-control firmware and C5 Vibration Assembly actuator mounting for the C6 Counting Tray | Max Shapiro | Jan 15, 2027 | Jan 21, 2027 | Jan 22 (1 day) | Jan 22, 2027 | T2, T10 | R2, R6, R8 |
| T13 | Test C2 Vision Coordinator error paths, C4 Hardware Controller drive-off cutoff, stale C8 Inference Model / Software results, and bounded retries | Nekruz Ashrapov | Mar 1, 2027 | Mar 5, 2027 | Mar 8 (1 day) | Mar 8, 2027 | T4, T9, T12 | R5, R7, R8 |
| T14 | Test the integrated C1–C8 capture, classify, vibrate-if-needed, settle, recapture, count, and operator-review sequence | Nekruz Ashrapov | Mar 22, 2027 | Mar 26, 2027 | Mar 29 (1 day) | Mar 29, 2027 | T11, T12, T13 | R1, R2, R3, R5, R6, R7, R8, R9 |
| T15 | Document C1–C8 validation evidence, risk outcomes, and the final demonstration procedure | Nekruz Ashrapov | Apr 2, 2027 | Apr 8, 2027 | Apr 9 (1 day) | Apr 9, 2027 | T14 | R5, R7 |


**Schedule-driving dependencies:** T3 → T8 → T4 → T9 → T13 → T14 → T15; model chain T5 → T6 → T7 → T11 → T14; physical chain T1 → T10 → T2 → T12 → T11/T13/T14. Parallel branches converge at the integrated test, and all dependency predecessors finish before their successor starts.

### Planned milestone completion dates and protected time

| ID | Milestone / reserved period | Date / interval | Verification / purpose |
| --- | --- | --- | --- |
| M1 | Physical concept approved | Nov 25, 2026 | Acceptance check; see Section 2 |
| M2 | Dataset and coordinator contract ready | Dec 4, 2026 | Acceptance check; see Section 2 |
| M3 | Session and isolation design reviewed | Dec 18, 2026 | Acceptance check; see Section 2 |
| M4 | Bench prototype alpha | Jan 29, 2027 | Acceptance check; see Section 2 |
| M5 | Classifier readiness check | Feb 12, 2027 | Acceptance check; see Section 2 |
| M6 | UI and accuracy baseline reviewed | Feb 26, 2027 | Acceptance check; see Section 2 |
| M7 | Failure-path check | Mar 12, 2027 | Acceptance check; see Section 2 |
| M8 | Integrated counting demonstration | Apr 1, 2027 | Acceptance check; see Section 2 |
| M9 | Final test documentation ready | Apr 13, 2027 | Acceptance check; see Section 2 |
| M10 | Final demonstration / expo target | Apr 16, 2027 | Acceptance check; see Section 2 |
| B0 | Protected / nonworking period | Nov 26–27, 2026 | Thanksgiving team break; no implementation work scheduled (verify course submission CM07 separately). |
| B1 | Protected / nonworking period | Nov 24, 2026 | Protected design review before M1 (Nov 25); no new physical-scope additions. |
| B2 | Protected / nonworking period | Dec 2–3, 2026 | Protected dataset/API review before M2 (Dec 4); resolve evidence gaps only. |
| B3 | Protected / nonworking period | Dec 16–17, 2026 | Protected session/isolation review before M3 (Dec 18); T2’s unrelated camera-adapter work may continue. |
| B4 | Protected / nonworking period | Dec 21, 2026–Jan 10, 2027 | Winter break; no implementation work planned. |
| B5 | Protected / nonworking period | Jan 27–28, 2027 | Protected bench-alpha stabilization before M4 (Jan 29); no new alpha features. |
| B6 | Protected / nonworking period | Feb 9–11, 2027 | Protected classifier release review before M5 (Feb 12); validation work on separate tasks may continue. |
| B7 | Protected / nonworking period | Feb 25, 2027 | Protected UI/count-baseline retests before M6 (Feb 26). |
| B8 | Protected / nonworking period | Mar 9–11, 2027 | Protected failure-path retest/repairs before M7 (Mar 12). |
| B9 | Protected / nonworking period | Mar 15–19, 2027 | Spring break; no implementation work planned. |
| B10 | Protected / nonworking period | Mar 30–31, 2027 | Protected integrated-demo stabilization before M8 (Apr 1). |
| B11 | Protected / nonworking period | Apr 12, 2027 | Protected final documentation review before M9 (Apr 13). |
| B12 | Protected / nonworking period | Apr 14–15, 2027 | Protected final demo repair/rehearsal before M10 (Apr 16). |


**Course-milestone dates in Table 1:** CM05 Task List and project plan — Nov 13, 2026 (Week 8); CM06 Requirements and technical specification — Nov 20, 2026 (Week 9); CM07 Test and validation plan — Nov 27, 2026 (Week 10); CM08 Ethics and constraints review — Dec 4, 2026 (Week 11); CM09 Technical communication materials — Dec 11, 2026 (Week 12); CM10 Oral presentation I — Dec 16, 2026 (Week 13); CM11 Oral presentation II — Dec 18, 2026 (Week 14).

## 4. Table 2 - Effort Matrix

Hours are estimated **person-hours**, not elapsed calendar hours. **(P)** marks the single primary task owner, who has the largest share in that task.

| ID | Task | Daniil (h) | Nekruz (h) | Max (h) | Total (h) |
| --- | --- | --- | --- | --- | --- |
| T1 | Design the C6 Counting Tray and C7 Lighting Assembly layout, including mounting interfaces with C3 Camera, C4 Hardware Controller, and C5 Vibration Assembly | 17 **(P)** | 0 | 7 | 24 |
| T2 | Develop C3 Camera mounts and a capture adapter compatible with the C6 Counting Tray and C7 Lighting Assembly layout | 6 | 5 | 19 **(P)** | 30 |
| T3 | Specify the /api/v1 endpoints and I1–I6/I12–I13 message contracts for C2 Vision Coordinator | 16 **(P)** | 5 | 4 | 25 |
| T4 | Develop the C2 Vision Coordinator classify/count workflow, result acceptance, MongoDB persistence, and bounded three-pulse retry logic | 22 **(P)** | 10 | 6 | 38 |
| T5 | Research and prepare labeled pill-image datasets for C8 Inference Model / Software | 2 | 8 | 11 **(P)** | 21 |
| T6 | Develop and benchmark the YOLO11n-seg pill instance-counting model for C8 Inference Model / Software | 3 | 15 | 21 **(P)** | 39 |
| T7 | Develop and benchmark the YOLO11n-cls cluttered-versus-flat classifier for C8 Inference Model / Software | 3 | 12 | 18 **(P)** | 33 |
| T8 | Specify D1 CountingSession, Observation, and InferenceResult records and MongoDB/CSV export mapping for C2 Vision Coordinator | 14 **(P)** | 6 | 2 | 22 |
| T9 | Develop the C1 User Interface for start/reset, count/confidence display, manual review, and session history/export | 3 | 18 **(P)** | 2 | 23 |
| T10 | Design the C6 Counting Tray isolation from C3 Camera during C5 Vibration Assembly pulses | 10 **(P)** | 1 | 3 | 14 |
| T11 | Validate C2/C8 pill-count accuracy and confidence for empty, touching, and overlapping scenes under C7 Lighting Assembly conditions and after vibration | 5 | 12 **(P)** | 4 | 21 |
| T12 | Develop C4 Hardware Controller bounded motor-control firmware and C5 Vibration Assembly actuator mounting for the C6 Counting Tray | 7 | 5 | 13 **(P)** | 25 |
| T13 | Test C2 Vision Coordinator error paths, C4 Hardware Controller drive-off cutoff, stale C8 Inference Model / Software results, and bounded retries | 4 | 8 **(P)** | 1 | 13 |
| T14 | Test the integrated C1–C8 capture, classify, vibrate-if-needed, settle, recapture, count, and operator-review sequence | 5 | 9 **(P)** | 3 | 17 |
| T15 | Document C1–C8 validation evidence, risk outcomes, and the final demonstration procedure | 2 | 6 **(P)** | 2 | 10 |
| **Total** |  | **119** | **120** | **116** | **355** |


**Totals:** 355 person-hours; Daniil 119 h (33.5%); Nekruz 120 h (33.8%); Max 116 h (32.7%). The range is 4 hours, so workload is approximately even. At weekly check-ins, reallocate supporting test/documentation hours if actual hours drift; preserve each task’s one primary owner unless the team formally revises all tables.

## 5. Work Breakdown Structure (WBS)

The phases are level one; the numbered tasks under each phase are level two. Every Task List item appears exactly once.

### 1. Physical design and hardware

- **1.1 — T1:** Design the C6 Counting Tray and C7 Lighting Assembly layout, including mounting interfaces with C3 Camera, C4 Hardware Controller, and C5 Vibration Assembly — **Daniil Goncharuk**.
- **1.2 — T2:** Develop C3 Camera mounts and a capture adapter compatible with the C6 Counting Tray and C7 Lighting Assembly layout — **Max Shapiro**.
- **1.3 — T10:** Design the C6 Counting Tray isolation from C3 Camera during C5 Vibration Assembly pulses — **Daniil Goncharuk**.
- **1.4 — T12:** Develop C4 Hardware Controller bounded motor-control firmware and C5 Vibration Assembly actuator mounting for the C6 Counting Tray — **Max Shapiro**.

### 2. Coordinator, data model, and user interface

- **2.1 — T3:** Specify the /api/v1 endpoints and I1–I6/I12–I13 message contracts for C2 Vision Coordinator — **Daniil Goncharuk**.
- **2.2 — T4:** Develop the C2 Vision Coordinator classify/count workflow, result acceptance, MongoDB persistence, and bounded three-pulse retry logic — **Daniil Goncharuk**.
- **2.3 — T8:** Specify D1 CountingSession, Observation, and InferenceResult records and MongoDB/CSV export mapping for C2 Vision Coordinator — **Daniil Goncharuk**.
- **2.4 — T9:** Develop the C1 User Interface for start/reset, count/confidence display, manual review, and session history/export — **Nekruz Ashrapov**.

### 3. Inference models and datasets

- **3.1 — T5:** Research and prepare labeled pill-image datasets for C8 Inference Model / Software — **Max Shapiro**.
- **3.2 — T6:** Develop and benchmark the YOLO11n-seg pill instance-counting model for C8 Inference Model / Software — **Max Shapiro**.
- **3.3 — T7:** Develop and benchmark the YOLO11n-cls cluttered-versus-flat classifier for C8 Inference Model / Software — **Max Shapiro**.

### 4. Testing, integration, and reporting

- **4.1 — T11:** Validate C2/C8 pill-count accuracy and confidence for empty, touching, and overlapping scenes under C7 Lighting Assembly conditions and after vibration — **Nekruz Ashrapov**.
- **4.2 — T13:** Test C2 Vision Coordinator error paths, C4 Hardware Controller drive-off cutoff, stale C8 Inference Model / Software results, and bounded retries — **Nekruz Ashrapov**.
- **4.3 — T14:** Test the integrated C1–C8 capture, classify, vibrate-if-needed, settle, recapture, count, and operator-review sequence — **Nekruz Ashrapov**.
- **4.4 — T15:** Document C1–C8 validation evidence, risk outcomes, and the final demonstration procedure — **Nekruz Ashrapov**.

## 6. Risk Register

The team reviews triggers at weekly check-ins and milestone acceptance checks. **High-impact risks are all linked to their affected tasks in Table 1** using the same risk IDs. “Reduce” means lower likelihood/impact; “Avoid” means enforce an interlock so the unsafe scenario cannot proceed.

| ID | Category | Risk | Likelihood | Impact | Strategy | Mitigation | Owner | Trigger | Affected tasks |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R1 | Technical | C8 merges touching pills or double-counts partially overlapping pills. | Medium | High | Reduce | Train and benchmark on held-out clustered tray scenes; inspect masks, log disagreement, and route uncertain estimates to C1 review. | Max Shapiro | Known-count testing repeatedly shows merged masks, missed pills, or double counts. | T5, T6, T7, T11, T14 |
| R2 | Technical | C5 vibration fails to spread clusters or ejects pills from C6 Counting Tray. | Medium | High | Reduce | Tune tray geometry and bounded C4 pulses; restrict attempts to three and inspect tray retention before further trials. | Max Shapiro | Pills leave the active tray area or severe clustering persists after the retry limit. | T1, T10, T12, T14 |
| R3 | Technical | C3 camera movement, poor C7 lighting, blur, or glare makes images unreliable. | Medium | Medium | Reduce | Use a stationary bridge, diffuse lighting, image-quality checks, and a post-pulse settling gate. | Daniil Goncharuk | Test frames repeatedly fail sharpness, brightness, glare, or settling checks. | T1, T2, T10, T11, T14 |
| R4 | External | Public training images lack representative overlaps or usable labels. | Medium | High | Reduce | Audit datasets early; capture, label, and hold out representative tray images; track sources and rights. | Max Shapiro | Dataset review finds too few overlap cases or insufficient annotation quality. | T5, T6, T7, T11 |
| R5 | Team | Handoffs among C2, C8, and C1 contributors delay integration. | Medium | High | Reduce | Hold weekly interface reviews, keep small merged changes, and cross-train a backup reviewer for each handoff. | Nekruz Ashrapov | A dependent task remains blocked at two successive team check-ins. | T3, T4, T8, T9, T13, T14, T15 |
| R6 | External | Camera, lighting, motor-driver, or mechanical parts arrive late. | Medium | High | Reduce | Confirm parts and delivery dates before fabrication; prepare compatible substitutes and use protected prototype time only for recovery. | Max Shapiro | Supplier delivery slips beyond the planned start of T2 or T12. | T1, T2, T10, T12, T14 |
| R7 | Team | Classes, exams, interviews, or breaks reduce available development time. | Medium | Medium | Reduce | Review capacity weekly; respect declared nonworking blocks and shift support hours before milestone buffers are consumed. | Daniil Goncharuk | A planned week loses two or more available person-days. | T9, T11, T13, T14, T15 |
| R8 | Technical | C4 pulse cutoff or I6 drive-off acknowledgment fails, allowing a premature recapture. | Medium | High | Avoid | Enforce an independent hardware timeout; block final-image capture until drive-off and settling are confirmed; test missing status and stop cases. | Max Shapiro | Motor drive exceeds the requested pulse or the drive-off status cannot be confirmed. | T12, T13, T14 |
| R9 | External | C8 library or model licensing prevents an intended distribution or demonstration. | Low | High | Reduce | Review Ultralytics and dataset license terms before distribution; use only permitted assets or select a compatible replacement. | Max Shapiro | A planned public release or outside deployment cannot satisfy a dependency license. | T5, T6, T7, T14 |


**Escalation and schedule rule:** When a trigger occurs, the named risk owner records the event, starts the mitigation, and tells the owners of the affected tasks. The team assesses impact on dependencies and dates in Table 1, uses task buffer first, and only then uses protected milestone contingency with a documented change. Never shorten independent motor cutoff or settling checks to recover schedule.


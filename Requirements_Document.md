# PillVision — Requirements Document
 
**Course:** CS 5001 — Senior Design I, Assignment 9  
**Team:** Daniil Goncharuk, Nekruz Ashrapov, Max Shapiro  
**Document version:** 1.1 (2026-11-27)  
**Source documents:** Assignment 4 User Stories and Use Cases ([User_Stories.md](User_Stories.md)); D0 Architecture and Design; D1 Data Model, Core Algorithms and API; D2 Edge Cases and Traceability; Week 8 plan  
**Diagrams:** [Design_Diagrams/](Design_Diagrams/) — D0 block diagram (Fig. 1), assembled concept (Fig. 2), data flow (Fig. 4), D1 data-model diagram, D2 error paths (Fig. 3-A)  
**Traced by:** [Technical_Specification.md](Technical_Specification.md) v1.0 (2026-11-27)
 
---
 
## 1. Version and Change Log
 
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-11-23 | First draft. Brought US-01–US-03 and UC-01, the D0 components C1–C8 and interfaces I1–I13, the D1 data model and `/api/v1` contract, the D2 requirements F01–F10 and N01–N04 with edge cases EC01–EC32, and the Week 8 plan into one document. | D. Goncharuk, N. Ashrapov, M. Shapiro |
| 0.2 | 2026-11-23 | Renumbered D2 IDs into stable IDs: F01–F10 became REQ-01–REQ-10, and N01–N04 became NFR-01–NFR-04. Added REQ-11 (CSV export, which D1 had listed as an optional feature) and NFR-05–NFR-08 (performance, security, usability, reliability). Added a measurable condition and a verification method to every row. | D. Goncharuk, N. Ashrapov, M. Shapiro |
| 0.3 | 2026-11-24 | Changed priorities for release 1. REQ-04, REQ-05, REQ-06, and REQ-10 went from Must (D2) to Should: the core count can still run, and fail safely to review, without decluttering. N02 (now NFR-02) went from Must to Should. Recorded the Won't list. UC-01 steps that depend on login, PMS, barcode, and manual entry moved to Won't (see §2.4). | D. Goncharuk, N. Ashrapov, M. Shapiro |
| 1.0 | 2026-11-24 | Added CON-01–CON-08, glossary, stakeholders, assumptions, and open questions. | D. Goncharuk, N. Ashrapov, M. Shapiro |
| 1.1 | 2026-11-27 | Consolidated the Requirements Document, removed duplicated sections, aligned stack decisions and references to Technical Specification v1.0, and updated open questions Q-04–Q-06. The REQ, NFR, and CON identifiers remain unchanged. | PillVision team |
 
**ID policy:** REQ-##, NFR-##, and CON-## IDs are stable and are never reused. If a requirement is dropped, its row stays with the status **Withdrawn**, and the change is recorded in this log. Remaining requirements are not renumbered.
 
---
 
## 2. Purpose and Scope
 
### 2.1 Purpose
 
This document states **what** the PillVision prototype must do and **for whom**. It is the single baseline for requirements. Technical Specification v1.0 traces to this document, and the Week 10 test plan will verify each REQ, NFR, and CON ID defined here.
 
### 2.2 Product summary
 
PillVision estimates the number of pills on a tray that a camera can see, including pills that touch or partly overlap. It flags uncertain results for operator review instead of asserting an exact count (D0 goal).
 
- **Hardware:** one fixed overhead camera (C3) and a diffuse lighting assembly (C7) are mounted on a stationary bridge above a removable counting tray (C6). The tray sits on an isolated carrier. A two-motor vibration assembly (C5) can shake the carrier in short pulses. A hardware controller (C4, ESP32 microcontroller) enforces the pulse limits independently of the software.
- **Software on a laptop:**
  - the user interface (C1);
  - the vision coordinator (C2), which validates frames, decides whether to accept a result, and manages retries;
  - the inference model (C8), fine-tuned YOLO11n-cls for the clutter decision and YOLO11n-seg for counting.
Each counting session ends with one of three statuses:
 
- **complete**, with an accepted count and its confidence;
- **review**, with no count, when the evidence is insufficient;
- **error**, with no count, when a fault occurs.
### 2.3 In scope (release 1)
 
- Start and reset a counting session from C1.
- Capture the whole tray under controlled lighting. Check image quality, framing, and motion before inference.
- Classify each image as flat or cluttered. Apply up to three bounded vibration pulses, and recapture only after drive-off is confirmed and the tray has settled.
- Estimate the count and confidence. Accept the result, or return review or error.
- Store sessions locally in MongoDB with links to the model version. Retrieve them, and optionally export them to CSV.
- Fail-safe motor cutoff in C4. A local API that only the host can reach.
### 2.4 Out of scope (release 1)
 
UC-01 (Week 4) describes the full pharmacy workflow. Release 1 implements its counting core only: main-flow step 4, alternate flow A1 (with vibration replacing hand spreading), and E1 steps 1–2.
 
The following parts of UC-01 are **not** built in release 1 and appear on the Won't list (§7):
 
- technician login and technician ID (precondition 1, step 8);
- barcode scanning, PMS lookup, and PMS write-back (precondition 3, steps 1–2 and 8);
- the "count matches" comparison against a prescribed quantity (steps 5–6);
- manual count entry with a reason (E1 steps 3–4, AC-01.2).
Also out of scope:
 
- dispensing and dosage advice;
- clinical or regulatory certification (CON-08);
- a second camera;
- any guarantee that stuck or stacked pills will be separated.
---
 
## 3. Stakeholders and User Goals (from Week 4)
 
| Category | Stakeholder | Interest in PillVision | User goal | Source | Release-1 coverage |
|---|---|---|---|---|---|
| Primary | **Pharmacy technician** (operator) | Fills about 100–200 pills a day; wants speed without double counting | Count tablets without counting them by hand, so each prescription is filled faster and trays are not counted twice. | US-01; UC-01; AC-01.1 | Full for the counting core (REQ-01–REQ-08, REQ-10; NFR-03–NFR-05, NFR-07) |
| Secondary | **Pharmacy manager** | Must justify the cost of the station in staff hours | Know how many counts needed correction and how long each count took, to show whether PillVision saves money. | US-02 | Partial: session status (complete/review/error) and timestamps are stored and exported (REQ-09, REQ-11). Manual correction entries are Won't. |
| Hidden | **Pharmacist-in-charge** for controlled substances (Schedule records) | Must show the board or inspectors proof of compliance | Retrieve old records of who counted pills and when. | US-03 | Partial: *when* and *how* (session, observation, model version) are traceable (REQ-09, NFR-02). *Who* needs staff login, which is Won't (CON-08). |
| Internal | **Capstone team** — Daniil Goncharuk, Nekruz Ashrapov, Max Shapiro | Build, test, and demonstrate within two semesters | Have a scope the team can build and safe hardware. | CON-01; D0 §3 | — |
| Internal | **Faculty advisor** | Evaluates the design | Trace requirements from stories through D0–D2 to the Week 10 tests. | Assignments 9–10 | — |
 
---
 
## 4. Glossary
 
The Technical Specification uses these terms with the same meaning.
 
| Term | Definition |
|---|---|
| **Accepted count** | The final whole-number count that C2 accepts and publishes on I2 with `status: complete`. In every other outcome, `count` is `null`. |
| **AC-##** | A Week 4 acceptance criterion, for example AC-01.1 (a count of 30 within 2 s). |
| **Advisor** | The faculty member who reviews the team's design documents. |
| **C1–C8** | The D0 components: C1 User Interface, C2 Vision Coordinator, C3 Camera, C4 Hardware Controller, C5 Vibration Assembly, C6 Counting Tray, C7 Lighting Assembly, C8 Inference Model / Software. |
| **Capstone team** | The three team members who build and test PillVision. The component owners are listed in D0 §3. |
| **Cluttered / flat** | The two image states that the YOLO11n-cls classifier returns. *Cluttered* means pills are stacked or clumped and may need vibration. *Flat* means pills lie in one layer and can be passed to counting. |
| **Confidence** | A real number from 0 to 1 that comes with an estimate. It shows how certain C8 or C2 is about the count. |
| **Count aggregation** | The D1 procedure in C2 that groups valid inference results by predicted count and selects the group with the highest average confidence. |
| **CountingSession** | The D1 MongoDB document for one counting attempt. It holds the status, start time, retry count, final count, and confidence. It is the parent of its Observations. |
| **Counting tray** | C6: the removable tray, liner, and stops, mounted on a carrier that is isolated from the camera bridge. |
| **D0 / D1 / D2** | Earlier design deliverables. D0 covers architecture, components, and interfaces. D1 covers the data model, core algorithms, API, and technology. D2 covers edge cases EC01–EC32, traceability, and decisions. |
| **Decluttering pulse** | One vibration command sent through I5 and `POST /api/v1/sessions/{id}/declutter`. Its duration is 50–1000 ms and its intensity is 0–1. At most three are allowed per session. |
| **`drive_off`** | A boolean field in the I6 HardwareStatus message. `true` confirms that the motor drive is disabled. |
| **EC-##** | A D2 edge case. |
| **F-## / N-##** | The D2 requirement IDs. They were replaced by REQ-## and NFR-## in this document (see §1). |
| **Hardware controller** | C4: ESP32 firmware, or a laptop-connected backend, that validates I5 commands, drives the motor and lights, and cuts off the motor locally. |
| **I1–I13** | The D0 interfaces between components, for example I2 CountResult and I12/I13 inference request and estimate. |
| **InferenceResult** | The D1 document holding one C8 output for one Observation: count, confidence, state, issues, and `model_version`. Each Observation has zero or one InferenceResult. |
| **Loopback interface** | The host's local-only network address (127.0.0.1 or ::1), which other devices cannot reach. |
| **`model_version`** | The identifier of the model weights that produced a result, for example `pv-seg-0.1`. |
| **MoSCoW** | Prioritization scheme: Must, Should, Could, and Won't (for this release). |
| **Observation** | The D1 document for one captured or uploaded image and its quality status. Each CountingSession has many Observations. |
| **Operator** | The person who runs a session at C1. In practice this is the pharmacy technician, or a first-time test operator during evaluation. |
| **Pharmacist-in-charge** | The pharmacist responsible for records of controlled-substance (Schedule) counts (US-03). |
| **Pharmacy manager** | The person responsible for staffing and cost decisions (US-02). |
| **Pharmacy technician** | The primary user, who fills prescriptions (US-01). |
| **PMS** | Pharmacy management system. It is external, and it is not integrated in release 1. |
| **Probe** | `POST /api/v1/sessions/{id}/probe`: runs C8 on one Observation and returns its state, count, confidence, issues, and `model_version`. |
| **Quality gate** | The OpenCV checks in C2/C3 for brightness, sharpness, framing, and motion. Every image must pass them before C8 runs. |
| **Review** | A session status with `count: null`. It means the evidence is insufficient (low confidence, unresolved overlap, or retries used up) and a person must count by hand. It corresponds to "Manual count required" in UC-01 E1. |
| **Error** | A session status with `count: null`. It means a camera, model, database, or motor fault stopped the session. |
| **Settling check** | After a pulse, C2 compares new frames and confirms there is no residual motion before re-inference (EC10, EC22). |
| **US-## / UC-##** | Week 4 user story and use case. |
| **YOLO11n-cls / YOLO11n-seg** | Ultralytics models fine-tuned for the clutter decision (classification) and for counting individual pills (instance segmentation). |
 
---
 
## 5. Functional Requirements
 
Each functional requirement describes behavior that can be observed and has a stable `REQ-##` identifier. `REQ-01` through `REQ-10` correspond to D2 `F01` through `F10` in the same order.
 
| ID | "The system shall" statement | Priority | Source story/use case | Verification method |
|---|---|---|---|---|
| REQ-01 | The system shall create one uniquely identified counting session when Start is selected and shall cancel the current session when Reset is selected; a second Start during an active session shall not create another session. | Must | US-01; UC-01 | Test Start, duplicate Start, and Reset; inspect session IDs and states. |
| REQ-02 | The system shall capture at least one image containing the entire counting area for each initiated scan or return an explicit capture error if the camera is unavailable. | Must | US-01; UC-01 step 4 | Run successful whole-tray capture and camera-disconnect tests. |
| REQ-03 | The system shall reject images that are unreadable, blurred, underlit, or cropped before inference, and provide a recapture instruction for every rejected image in a predefined 20-image invalid-input set. | Must | US-01; UC-01 A1 | Test 20 invalid images and verify that no accepted counts are produced. |
| REQ-04 | The system shall classify each quality-approved image as either flat or cluttered, correctly identifying at least 85% of each class on a held-out test set of 40 flat and 40 cluttered images. | Should | US-01; UC-01 A1 | Test 40 labeled images per class; confirm at least 34 correct classifications for each class and verify the returned state. |
| REQ-05 | The system shall request vibration only for a cluttered or unresolved observation and shall permit no more than three pulses in one counting session. | Should | US-01; UC-01 A1 | Inspect command logs for flat and clustered runs, including a fourth-pulse attempt. |
| REQ-06 | The system shall permit an image recapture after a pulse only when hardware status confirms drive_off=true and a new frame passes the settling check. | Should | US-01; UC-01 A1 | Attempt capture with the motor running and after drive-off/settling. |
| REQ-07 | The system shall return a non-negative whole-number pill-count estimate and a confidence value in the range 0 to 1 for each valid inference result. | Must | US-01; UC-01 step 4 | Check types and ranges on 100 labeled inference samples. |
| REQ-08 | The system shall display an accepted count only when the coordinator accepts the observations; otherwise it shall show review or error with no accepted count, including when retries are exhausted. | Must | US-01; UC-01 E1 | Test valid, low-confidence, no-valid-image, and exhausted-retry flows. |
| REQ-09 | The system shall save a session with its observation IDs, available inference results, timestamps, and final status, and shall retrieve the same saved information by session ID. | Should | US-02; US-03 (partial) | Save/retrieve 20 sessions and compare the returned fields with the records. |
| REQ-10 | The system shall illuminate the counting tray during automated captures and shall reject a frame when the tray is outside the visible region or fails the lighting-quality check. | Should | US-01; UC-01 step 4 | Test complete/partial framing and sufficient/insufficient light. |
| REQ-11 | The system shall export saved session-level counts, confidence values, statuses, and timestamps to a CSV file on operator request. | Could | US-02 | Export five known sessions and compare CSV rows/fields with stored records. |
 
---
 
## 6. Non-Functional Requirements
 
These requirements cover hardware safety, traceability, failure handling, accuracy, performance, security, usability, and reliability.
 
| ID | "The system shall" statement | Priority | Source story/use case | Verification method |
|---|---|---|---|---|
| NFR-01 | The system shall accept motor-pulse duration only from 50 to 1000 ms and intensity only from 0 to 1; the controller shall enforce cutoff independently of the coordinator in 20 of 20 fault-injection trials. | Must | US-01; UC-01 A1 | Boundary tests plus 20 injected controller-link failures; measure cutoff. |
| NFR-02 | The system shall retain a valid session ID, observation ID, and model-version reference for 100% of 20 persisted inference results. | Should | US-03 (partial) | Inspect 20 persisted records and verify links and version fields. |
| NFR-03 | The system shall display an error or review status, with count=null, for 100% of 20 injected camera, model, database, or motor faults. | Must | US-01; UC-01 E1 | Inject 20 failures across the four fault categories and inspect responses. |
| NFR-04 | The system shall provide an exact count for at least 90% of accepted results while accepting at least 80% of a held-out set of 100 labeled trays covering isolated, touching, and partially overlapping tablets. | Must | US-01; UC-01 | Compare outputs with ground-truth counts and compute coverage and exact-match rate. |
| NFR-05 | The system shall return an image-based count or review result within 2 seconds of capturing a flat, non-touching 30-tablet tray in at least 95% of 30 trials on the designated test computer. | Should | US-01; AC-01.1 (partial) | Time 30 controlled 30-tablet cases from frame capture to result display. |
| NFR-06 | The system shall bind its local prototype API to the host loopback interface by default and refuse 100% of 20 connection attempts from other devices. | Must | US-03 (indirect) | Check listener binding and attempt 20 off-device connections. |
| NFR-07 | The system shall allow at least 4 of 5 first-time test operators to start a session and locate the count or review status in 2 minutes or less without assistance, once the tray is loaded. | Should | US-01 | Observe five first-time operators and time both tasks. |
| NFR-08 | The system shall finish at least 19 of 20 consecutive valid-input counting sessions without a process crash or unintended session termination. | Should | US-01; US-02 | Run 20 controlled sessions and log crashes or unexpected termination. |
 
---
 
## 7. MoSCoW Summary
 
Release 1 puts core image counting, safe hardware operation, clear handling of uncertain results, and protection of local data first.
 
**Must have**
- **REQ-01** — Start/reset session.
- **REQ-02** — Capture tray image.
- **REQ-03** — Reject bad images.
- **REQ-07** — Estimate count/confidence.
- **REQ-08** — Present accepted count or review.
- **NFR-01** — Bound and cut off motor output.
- **NFR-03** — Show errors rather than false results.
- **NFR-04** — Meet counting benchmark.
- **NFR-06** — Protect local prototype API.
**Should have**
- **REQ-04** — Classify clutter.
- **REQ-05** — Apply conditional vibration.
- **REQ-06** — Settle and recapture.
- **REQ-09** — Save/retrieve sessions.
- **REQ-10** — Provide suitable lighting.
- **NFR-02** — Trace results to model/version.
- **NFR-05** — Meet result-latency benchmark.
- **NFR-07** — Meet usability benchmark.
- **NFR-08** — Complete repeated sessions reliably.
**Could have**
- **REQ-11** — Export session CSV.
**Won't have / not committed for release 1**
- Shipping an automated medication dispenser, dosage recommender, or certified clinical/pharmacy counter.
- Promising that severe overlapping or stuck pills are always separated successfully.
- Requiring a second camera or an industrial counting machine in the initial prototype.
- Barcode scanning, pharmacy-management-system integration, staff login, prescription matching, regulatory audit reports, and manual-count entry.
---
 
## 8. Inherited Constraints
 
| Constraint ID | Area | Constraint | What it forces / rules out | Existing design basis |
|---|---|---|---|---|
| CON-01 | Prototype scope | Build must be feasible for a three-person two-semester capstone team. | Rules out a production pharmacy platform for the initial release. | Week 8 plan; D0 deployment alternatives |
| CON-02 | Camera isolation | The camera and lighting are stationary while the counting tray can be vibrated. | Forces a mechanically isolated tray/carrier so actuation does not shake the optical reference. | D0 Fig. 2, decisions D1-D2 |
| CON-03 | Actuation bounds | Pulse duration is 50–1000 ms; intensity is 0–1; at most three decluttering pulses per session. | Rules out unrestricted/continuous motor actuation; forces a local controller cutoff and feedback. | D1 and D2 EC13–EC18 |
| CON-04 | Capture conditions | The entire tray must be visible and a capture is not accepted during motion or inadequate illumination. | Forces image-quality checks, stable framing, lighting, and post-pulse settling. | D1 input rules; D2 EC09–EC12, EC21–EC28 |
| CON-05 | Uncertainty handling | Unresolved overlaps, invalid images, or inference failures cannot be silently promoted to an exact accepted count. | Forces review/error status with an absent accepted count when evidence is insufficient. | D0 goal; D2 F08, EC05, EC29–EC32 |
| CON-06 | Local-first deployment | D0 prefers a laptop-hosted interface/coordinator/inference, with controller safeguards independent of inference; an external inference service remains an alternative. | Avoids dependence on external cloud availability for the baseline; any external API requires a new documented privacy/latency decision. | D0 p. 1, decisions D3-D4 |
| CON-07 | Third-party licensing | Third-party model weights, libraries, and image datasets must be used under their applicable terms. | Forces license checks and attribution before distributing models or datasets; the D1 Ultralytics choice is listed as AGPL-3.0. | D1 build-versus-reuse table |
| CON-08 | Non-clinical prototype | The current D0–D2 design has not established certification, regulatory audit completeness, or production PMS integration. | Rules out presenting this release as a certified dispensing or compliance system. | D0 system boundary vs. Week 4 UC-01/US-03 |
 
---
 
## 9. Assumptions and Open Questions
 
### 9.1 Assumptions
 
If an assumption proves false, the affected rows are re-examined and the change is recorded in §1.
 
| ID | Assumption | Owner | Date |
|---|---|---|---|
| A-01 | All pills in one session fit on the tray without being stacked in multiple layers. | Max Shapiro (C8) | 2026-11-24 |
| A-02 | Test pills are dry. Water or sticky pills are not part of the test trials; if they occur, they are routed to review. | Daniil Goncharuk (C6) | 2026-11-24 |
| A-03 | C7 diffuse lighting is the main light source. Ambient light is used only if the frame passes the same quality gate. | Daniil Goncharuk (C7) | 2026-11-24 |
| A-04 | The operator pours the pills and roughly spreads them before pressing Start. Loading time is not counted in NFR-05 or NFR-07. | Nekruz Ashrapov (C1) | 2026-11-24 |
| A-05 | No patient data, prescription number, or technician ID is captured or stored, because release 1 has no login or PMS integration. | Nekruz Ashrapov (C1) | 2026-11-24 |
| A-06 | The "designated test computer" in NFR-05 is the team laptop running C1, C2, and C8 locally. Its specifications will be recorded as part of the Week 10 performance test setup. | Max Shapiro (C8) | 2026-11-24 |
| A-07 | Selected pill-image datasets and the team's own tray images will provide training examples, subject to license checks (CON-07). The ground truth for the held-out set is hand-counted. | Max Shapiro (C8) | 2026-11-24 |

### 9.2 Open questions
 
| ID | Open question | Owner | Raised | Resolve by |
|---|---|---|---|---|
| Q-01 | The final camera count and placement are not locked. D0/D2 choose one fixed overhead camera, but D1 §6 mentions a camera "from an angle". Which do we use? | Max Shapiro | 2026-11-24 | 2026-12-01 |
| Q-02 | What acceptance threshold should C2 use? UC-01 A1 uses 0.80 per region, and D1 uses `clutter_score` > 0.2 for decluttering. The threshold must let NFR-04 reach at least 90% exact counts and at least 80% coverage at the same time. | Max Shapiro with Daniil Goncharuk | 2026-11-24 | 2026-12-04 |
| Q-03 | Will short pulses actually spread the pills? Which default duration and intensity should we use, and what frame-difference threshold should the settling check use? | Max Shapiro (C4/C5) | 2026-11-24 | 2026-12-04 |
| Q-04 | The UI will run locally under CON-06. Should it use plain HTML/CSS/JavaScript, React, or Angular? | Nekruz Ashrapov (C1) | 2026-11-24 | 2026-12-01 |
| Q-05 | FastAPI is the release-1 backend choice; which request-validation models and route schemas need to be finalized during implementation? | Daniil Goncharuk (C2) | 2026-11-24 | 2026-12-01 |
| Q-06 | Local MongoDB is the release-1 persistence choice. What backup, database access, and retention settings will the test installation use? The MongoDB server license must be evaluated separately from the PyMongo driver. | Daniil Goncharuk (C2) | 2026-11-24 | 2026-12-01 |
| Q-07 | Does the AGPL-3.0 license of Ultralytics YOLO11 allow the way we will distribute the repository and the trained weights? | Max Shapiro (C8) | 2026-11-24 | 2026-12-01 |
| Q-08 | US-02 asks how many counts needed correction and how long each count took. Should REQ-09 store an explicit session duration, and is the review/error status a sufficient stand-in for "needed correction"? | Nekruz Ashrapov | 2026-11-24 | 2026-12-01 (advisor review) |
| Q-09 | US-03 needs to record *who* counted, but staff login is Won't. Do we keep US-03 as partial, or formally defer it to a later release? | Daniil Goncharuk | 2026-11-24 | 2026-12-01 (advisor review) |
| Q-10 | A reviewer asked about flat pills and pills of mixed shapes and sizes. Which pill shapes go into the 100-tray NFR-04 set, and how many trays per layout (isolated, touching, overlapping)? | Max Shapiro | 2026-11-24 | 2026-12-04 |
| Q-11 | The tray and overall dimensions are not yet selected (D0). What tray size gives the camera the field of view it needs? | Daniil Goncharuk (C6) | 2026-11-24 | 2026-12-04 |

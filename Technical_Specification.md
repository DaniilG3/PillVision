# PillVision — Technical Specification Document

**Course:** CS 5001 — Assignment 9  
**Team:** Daniil Goncharuk, Nekruz Ashrapov, Max Shapiro  
**Version:** 1.0 (2026-11-27)  
**Requirements baseline:** [Requirements_Document.md](Requirements_Document.md) v1.1 (2026-11-27)  
**Design references:** [Design_Diagrams/](Design_Diagrams/) (D0 block and data-flow diagrams; D1 data model; D2 failure paths)

## 1. Version and Change Log

| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-11-16 | Drafted architecture, interface contracts, technology choices, and constraints using D0–D2. | PillVision team |
| 1.0 | 2026-11-27 | Consolidated the technical specification with the requirements baseline; restored D0 C8/I12/I13; aligned D1 data model, endpoints and count-aggregation rule; added complete traceability and review record. | PillVision team |

## 2. Architecture Summary

PillVision is a **local-first, non-clinical pill-counting prototype**. Its purpose is to estimate the number of tablets in a removable tray from overhead camera images, using short vibration pulses only when images remain cluttered or unresolved. The baseline runs the user interface, coordinator, image processing, and inference on a laptop or comparable local computer. An ESP32-based C4 controller independently operates the motor driver and lighting. The baseline does not depend on a cloud service or a second camera (CON-01, CON-02, CON-06, CON-08).

The architecture follows the eight components and thirteen interfaces in the D0 block diagram: **C1 User Interface**, **C2 Vision Coordinator**, **C3 Camera**, **C4 Hardware Controller**, **C5 Vibration Assembly**, **C6 Counting Tray**, **C7 Lighting Assembly**, and **C8 Inference Model / Software**. C2 manages the counting session, image-quality checks, acceptance and bounded retries; C8 runs the YOLO11n-cls clutter classifier and YOLO11n-seg pill segmenter through I12 (request) and I13 (result). These two components are distinct even when they run on the same laptop.

An operator loads the tray and starts a session in C1. C2 creates a session ID, requests lighting and an image, and validates framing, brightness, and sharpness. Quality-rejected images are not used for counting. For valid images, C8 estimates the pill count and confidence. If the scene is cluttered or the observation remains unresolved, and fewer than three pulses have been used, C2 may ask C4 for a bounded vibration pulse. C4 cuts off the drive locally, reports `drive_off=true`, and C2 uses preview frames to confirm settling before capturing a new countable frame. For accepted observations, C2 presents an integer count and confidence through C1; otherwise it presents `review` or `error` with `count=null`. If persistence is enabled, session metadata, observations, timestamps, results, and model versions are kept in a local MongoDB database. CSV export is optional for release 1 (REQ-01–REQ-11; NFR-01–NFR-08).

### 2.1 Deployment and Data Flow

| Element               | Baseline deployment                                   | Notes                                                                                                                                         |
| --------------------- | ----------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| C1, C2 and C8 software | Same local computer                                   | Browser-based interface and Python application; API listens on host loopback by default (NFR-06).                                             |
| C3 camera             | Fixed overhead camera connected to the local computer | Camera and optical reference remain mechanically separate from the vibrating carrier (CON-02).                                                |
| C4 microcontroller    | Separate locally connected controller                 | Enforces motor timing and cutoff independently of the host (NFR-01).                                                                          |
| C5, C6, C7 hardware   | Local prototype assembly                              | Motor-driven carrier with removable tray and diffuse illumination.                                                                            |
| Persistence           | Local MongoDB instance, accessed via PyMongo          | Supports saved sessions and model traceability; not a remote pharmacy database (REQ-09, NFR-02).                                              |
| External dependencies | None at runtime in the baseline                       | External model inference is only a design alternative; it would require a separate privacy, licensing, and latency decision (CON-06, CON-07). |

## 3. Component Interfaces and Data Formats

The table covers all thirteen D0 interfaces (I1–I13) and the local persistence boundary. Electrical and mechanical links are identified separately from software APIs; they do not pretend to exchange JSON.

| D0 link / boundary                             | Inputs → outputs                                                                                                                                  | Format and protocol                                                              | Error and safe behavior                                                                                                                                                                     |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **I1: C1 → C2, operator commands**             | Start, Reset, Scan → session ID or current status                                                                                                 | Local HTTP request; JSON response                                                | Duplicate Start does not create a second active session; invalid session or state returns an error (REQ-01).                                                                                |
| **I2: C2 → C1, operator results**              | Status, count, confidence, reason → displayed result                                                                                              | Local HTTP JSON                                                                  | On `review` or `error`, `count` is `null`; never present a provisional value as accepted (REQ-08, NFR-03).                                                                                  |
| **I3–I4: C2 ↔ C3, capture**                    | Capture request → image and camera status                                                                                                         | Local camera driver/OpenCV; in-memory image frame with timestamp and dimensions  | Unavailable camera, malformed image, crop, insufficient light, or blur causes explicit capture/quality rejection and recapture guidance (REQ-02, REQ-03, REQ-10).                           |
| **C2 internal image-quality gate → inference** | Image → quality result, then binary `flat`/`cluttered` classification, separate resolution state, detection masks, candidate count and confidence | Python in-process structures; RGB/BGR image arrays and structured result objects | Rejected frames do not reach count acceptance. Model failure returns `error`, not an accepted count (REQ-03, REQ-04, REQ-07, NFR-03).                                                       |
| **I5–I6: C2 ↔ C4, actuation request/status**   | Pulse request (duration and intensity) → acknowledgement, completion status, `drive_off`                                                          | Proposed USB serial connection; newline-delimited JSON messages                  | Controller rejects out-of-range requests, enforces independent cutoff, and reports failure. No countable recapture without confirmed drive-off and image settling (REQ-05, REQ-06, NFR-01). |
| **I7: C4 → C5, motor drive**                   | Motor channel enable/intensity → motor operation                                                                                                  | Controller GPIO/PWM to motor driver; electrical signal                           | Controller disables motor channels after at most the allowed duration; uncontrolled continuous drive is disallowed (CON-03).                                                                |
| **I8: C5 → C6, tray motion**                   | Bounded actuator excitation → pill rearrangement                                                                                                  | Mechanical coupling, no digital data format                                      | No fourth pulse is issued; uncertainty after the retry limit goes to `review` (REQ-05, CON-05).                                                                                             |
| **I9: C7 → C6, illumination**                  | Diffuse light → illuminated tray                                                                                                                  | Optical interface, no message payload                                            | Underlit or glared frames fail image-quality validation (REQ-10, CON-04).                                                                                                                   |
| **I10: C6 → C3, reflected image**              | Visible tray and tablets → camera scene                                                                                                           | Optical image, sampled by C3                                                     | Incomplete tray visibility or excessive movement makes the frame invalid (REQ-02, REQ-10).                                                                                                  |
| **I11: C4 → C7, light control**                | Lighting enable/disable → illumination state                                                                                                      | GPIO/PWM or chosen lighting-driver control                                       | If illumination is inadequate, capture is rejected instead of trusting the count (REQ-10).                                                                                                  |
| **I12: C2 → C8, inference request** | Validated RGB image, request ID and dimensions → inference request | In-process Python model adapter; optional future HTTPS JSON/image adapter | Invalid images do not reach C8. Model unavailability returns a structured failure and no accepted count (REQ-04, REQ-07, CON-05). |
| **I13: C8 → C2, inference result** | Request ID, candidate count, confidence, image issues and uncertainty → C2 acceptance decision | Typed Python result; JSON if using an external adapter | Reject stale or malformed results and missing confidence; C2 returns review/error rather than inventing a verified count (REQ-07, REQ-08). |
| **C2 ↔ local database (D1 persistence)**       | Session/observation records → stored records or retrieval results                                                                                 | PyMongo driver; MongoDB BSON documents                                           | A write/read failure produces explicit `error` or `review` with no newly accepted result (REQ-09, NFR-02, NFR-03).                                                                          |
| **C2 → CSV export (optional)**                 | Saved sessions → downloadable/exported file                                                                                                       | Python `csv` module; UTF-8 `text/csv`                                            | Export reports an explicit failure if storage is unavailable; it does not invent missing records (REQ-11).                                                                                  |

### 3.1 Local API Endpoints

The API uses the D1 `/api/v1` versioned contract. Routes for Reset, an integrated scan, retrieval by ID, and direct CSV export extend the D1 contract to cover the Requirements Document. The local service listens on loopback by default (NFR-06).

| Method and endpoint | Input | Success output | Error behavior | Linked IDs |
|---|---|---|---|---|
| `POST /api/v1/sessions` | Optional operator note, JSON | `201`: `session_id`, `status=active`, `started_at` | `400` invalid body; `409` active session | REQ-01 |
| `POST /api/v1/sessions/{id}/images` | PNG/JPEG image and session ID | `200`: observation ID, capture status | `400` invalid image, `404` unknown session | REQ-02, REQ-03 |
| `POST /api/v1/sessions/{id}/probe` | JSON observation ID | `200`: state, count, confidence, issues, model version | `404` missing image/session; `503` model failure | REQ-04, REQ-07 |
| `POST /api/v1/sessions/{id}/declutter` | `duration_ms` 50–1000, `intensity` 0–1, reason | `200`: event ID, status, `drive_off` | `400` invalid range, `404` unknown, `409` busy or limit reached | REQ-05, REQ-06, NFR-01 |
| `POST /api/v1/sessions/{id}/save` | Session ID | `200`: ID, `complete/review/error`, CSV export flag | `404` unknown, `409` already saved, `500` storage failure | REQ-09, NFR-02 |
| `GET /api/v1/sessions` | Optional status, limit 1–100 and cursor | `200`: session summaries, next cursor | `400` invalid query, `500` database failure | REQ-09 |
| `POST /api/v1/sessions/{id}/reset` | Session ID; added contract route | `200`: `status=cancelled` | `404` unknown; `409` invalid transition | REQ-01 |
| `POST /api/v1/sessions/{id}/scan` | Session ID; added coordinator route | `200`: count/confidence or null, status, observation IDs | `404`, `409`, `503` with `count=null` | REQ-02–REQ-08, REQ-10 |
| `GET /api/v1/sessions/{id}` | Session ID; added record lookup | `200`: session and observation references | `404` unknown; `500` database unavailable | REQ-09 |
| `GET /api/v1/exports/sessions.csv` | Optional filters; optional feature | `200`: UTF-8 CSV of saved sessions | `500` export or storage failure | REQ-11 |

**Common error shape:** `{"status":"error","count":null,"error_code":"CAMERA_UNAVAILABLE","message":"Check the camera connection and retry."}`. Other expected codes include `INVALID_IMAGE`, `MOTOR_TIMEOUT`, `SETTLING_FAILED`, `MODEL_FAILURE`, `STORAGE_FAILURE`, `INVALID_SESSION`, and `INVALID_STATE`. An HTTP failure never carries a non-null accepted count (NFR-03). The API version prefix provides a place for future incompatible changes while retaining the original contract for existing clients.

### 3.2 Data Models

The D1 design has three MongoDB collections/entities. The relationship is one `CountingSession` to many `Observation` records, and one `Observation` to zero or one `InferenceResult`. `session_id` on observations and `created_at` on sessions are indexed. Images can be stored as an image reference and validated metadata.

| Record | Required fields / types | Relationship and rules |
|---|---|---|
| `CountingSession` | `session_id` (unique string), `created_at` (UTC timestamp), `status` (`active/complete/review/error/cancelled`), `pulse_count` (0–3), `accepted_count` (integer or null), `confidence` (0–1 or null) | Parent of observations; final accepted count is null unless status is `complete`. |
| `Observation` | `observation_id` (unique string), `session_id` (FK), `captured_at` (timestamp), image reference, `quality_status` (`passed/rejected`) | Belongs to exactly one counting session; quality-rejected images do not create an accepted count. |
| `InferenceResult` | `observation_id` (FK), `count` (integer or null), `confidence` (0–1 or null), `clutter_score` (0–1 where available), `image_condition`, `model_version` (string) | At most one result for each observation. Missing or malformed results are never accepted. |

**Count aggregation:** D1 groups valid observations by candidate count, calculates the average confidence for each count group, and selects the group with the **highest average confidence**. C2 still applies the acceptance, image-quality, and retry rules; agreement or confidence alone does not prove accuracy (REQ-08, CON-05).

### 3.3 Controller Protocol and Safety Interlock

A controller request is `{"command_id":"<id>","action":"pulse","duration_ms":200,"intensity":0.5}`; values shown are example parameters, not the selected operating preset. The protocol accepts `duration_ms` **50–1000** and normalized `intensity` **0–1**. C2 permits at most three pulses per session and only when an observation is cluttered or unresolved. C4 validates both ranges, turns the motor off independently of C2, and returns a status such as `{"command_id":"<id>","status":"completed","drive_off":true}`. A malformed or timed-out command is rejected/treated as failed, not retried indefinitely (REQ-05, NFR-01, CON-03).

After every pulse, C2 requires a confirmed `drive_off=true` and a passing settling check using fresh preview imagery before accepting another counting capture (REQ-06). The threshold for frame-to-frame motion/settling and the acknowledgement timeout are calibration parameters to be set and recorded in the test setup (CON-04).

## 4. Technology Stack and Justification

| Layer                          | Choice / status                                                                        | Justification tied to requirement or constraint                                                                                                                |
| ------------------------------ | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Interface                      | Local browser UI with HTML/CSS/JavaScript                | Simple Start, Reset, count/review displays support REQ-01, REQ-08 and the five-operator usability study in NFR-07.                                             |
| Application / local API        | Python 3 with FastAPI (chosen from the D1 FastAPI/Flask options)                               | Keeps session coordination and JSON endpoints together on one host; loopback binding supports NFR-06 and avoids external deployment in CON-06.                 |
| Image acquisition / validation | OpenCV 4.5+                                                                            | Provides frame acquisition, resizing and brightness/sharpness checks for REQ-02, REQ-03, REQ-10 and CON-04.                                                    |
| Clutter classification         | Fine-tuned Ultralytics YOLO11n-cls                                                     | Candidate for flat/cluttered classification in REQ-04 and conditional actuation in REQ-05.                                                                     |
| Pill segmentation and count    | Fine-tuned Ultralytics YOLO11n-seg                                                     | Candidate instance-mask model for REQ-07 and the accuracy benchmark in NFR-04.                                                                                 |
| Model execution                | PyTorch                                                                                | Shared CPU/GPU execution framework; measure performance against NFR-05 on the designated test computer.                                                        |
| Coordinator / aggregation      | Team-written Python logic                                                              | Implements acceptance, bounded retries, settling, count selection, and non-silent failures (REQ-05, REQ-06, REQ-08, NFR-03, CON-05).                           |
| Database and driver            | Local MongoDB + PyMongo                                                                | Supports session/observation records and model-version traceability (REQ-09, NFR-02), without a cloud database dependency (CON-06).                            |
| Controller firmware and link   | Team firmware on ESP32; local USB serial messages               | Enforces independent actuation limits and reports stopped state (NFR-01, REQ-06, CON-03). ESP32 pin assignments and drivers are set during hardware integration.           |
| Motors and lighting            | Two controlled vibration channels and diffuse LED illumination; component selection is part of hardware integration | Separates optical support from tray motion and supports stable, illuminated captures (REQ-10, CON-02, CON-04).                                                 |
| CSV output (optional)          | Python standard-library `csv` module                                                   | Produces REQ-11 export without another package dependency; remains Could for release 1.                                                                        |
| Dependency and data governance | Version-pinned packages, recorded checkpoints, license review and attribution          | Reproduces tests and satisfies third-party licensing obligations (CON-07). Ultralytics' stated AGPL-3.0/Enterprise options require review before distribution. |

## 5. Known Constraints and Design Consequences

| Constraint ID | Inherited constraint                                                        | What the specification forces / rules out                                                                                           |
| ------------- | --------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| **CON-01**    | Feasible for a three-person, two-semester capstone                          | One prototype and focused count workflow; no production pharmacy suite, dispenser, or broad integrations.                           |
| **CON-02**    | Camera/light fixed; tray may vibrate                                        | Rigid camera bridge separated from the moving tray carrier; never mount the optical reference on the shaking platform.              |
| **CON-03**    | Pulse duration 50–1000 ms, intensity 0–1, maximum three pulses              | Validate in host and independently in C4; no continuous drive or uncontrolled retry loop.                                           |
| **CON-04**    | Entire tray visible; no accepted capture during motion or poor illumination | Framing/lighting quality gate, motor-off acknowledgement, fresh-frame settling checks, and rejected-frame handling.                 |
| **CON-05**    | Uncertainty may not become a falsely accepted exact count                   | `review`/`error` statuses and `count=null` on unresolved observations, faults, or exhausted retries.                                |
| **CON-06**    | Local-first application and independent controller safety                   | Local API/model/database at baseline; no mandatory internet. Any remote inference proposal needs documented privacy/latency review. |
| **CON-07**    | Libraries, model weights, and datasets must comply with licenses            | Check Ultralytics licensing, dataset attribution, third-party terms and redistributed artifacts before release.                     |
| **CON-08**    | Non-clinical, uncertified prototype                                         | No claim of regulatory certification, approved dispensing use, comprehensive audit trail, or pharmacy-management integration.       |

## 6. Traceability Matrix

**Requirements baseline:** [Requirements_Document.md](Requirements_Document.md) v1.1 (2026-11-27). **Test IDs:** TC-01–TC-27 are the identifiers planned for the Week 10 validation plan. Status means design maturity, not implementation completion.

| Req ID | Description | Design Component (D0/D1/D2) | Status | Test Case |
|---|---|---|---|---|
| REQ-01 | Start/reset exactly one session | D0 C1/C2, I1/I2; D1 CountingSession, /sessions; D2 EC01–03 | In progress | TC-01 |
| REQ-02 | Capture whole-tray image or report failure | D0 C3, I3/I4; D1 Observation; D2 EC09, EC12 | Designed | TC-02 |
| REQ-03 | Reject invalid images before inference | D1 OpenCV quality gate; D2 EC09, EC11, EC25 | Designed | TC-03 |
| REQ-04 | Classify flat/cluttered with ≥85% per class | D0 C8, I12/I13; D1 YOLO11n-cls; D2 F04 | In progress | TC-04 |
| REQ-05 | Conditional vibration; ≤3 pulses per session | D0 C2/C4/C5, I5–I8; D1 declutter API; D2 EC13–20 | Designed | TC-05 |
| REQ-06 | Recapture only after drive-off and settling | D0 I6; D2 EC10, EC16, EC18, EC22 | In progress | TC-06 |
| REQ-07 | Return integer count and confidence 0–1 | D0 C8, I13; D1 YOLO11n-seg, InferenceResult | Designed | TC-07 |
| REQ-08 | Accepted count or review/error with null count | D0 C1/C2, I2; D1 aggregation; D2 EC05, EC29 | In progress | TC-08 |
| REQ-09 | Save and retrieve sessions and observations | D1 MongoDB entities, /save, /sessions; D2 EC08, EC30 | In progress | TC-09 |
| REQ-10 | Illuminate tray; reject bad framing/lighting | D0 C7/C6, I9–I11; D2 EC21, EC25–28 | Designed | TC-10 |
| REQ-11 | Export saved sessions as CSV | D1 CSV export decision; D2 reverse traceability | Planned | TC-11 |
| NFR-01 | Bound motor pulse and independent cutoff | D0 C4, I5–I7; D2 EC13–18 | Designed | TC-12 |
| NFR-02 | Retain links and model version on stored results | D1 3-entity data model; D2 N02, EC30 | Designed | TC-13 |
| NFR-03 | Faults yield review/error and null count | D0 I2; D2 EC04, EC08, EC12, EC20, EC32 | Designed | TC-14 |
| NFR-04 | ≥90% exact among accepted at ≥80% coverage | D0 C2/C8; D1 YOLO11n-seg; D2 N04 | In progress | TC-15 |
| NFR-05 | 2-second p95 benchmark on 30-tablet trays | D0 C1/C2/C8 local deployment; D1 local inference | In progress | TC-16 |
| NFR-06 | Local API refuses off-device connections | D0 local deployment; D1 /api/v1 API; local loopback binding | In progress | TC-17 |
| NFR-07 | ≥4/5 first-time users succeed within 2 minutes | D0 C1 I1/I2; D2 EC01, EC04 | Planned | TC-18 |
| NFR-08 | ≥19/20 sessions without crash | D0 C2 state workflow; D2 EC02, EC06, EC30 | Planned | TC-19 |
| CON-01 | Three-person two-semester prototype scope | D0 C1–C8, deployment decisions; Week 8 plan | Designed | TC-20 (inspection) |
| CON-02 | Stationary optics and isolated moving tray | D0 Fig. 2, C3/C5/C6/C7, D1–D2 decisions | Designed | TC-21 (inspection) [TC-06, TC-10] |
| CON-03 | 50–1000 ms, 0–1 intensity, ≤3 pulses | D0 C4/I5–I7; D2 EC13–18 | Designed | TC-22 (inspection) [TC-05, TC-12] |
| CON-04 | Whole tray visible, settled and illuminated | D0 I9/I10; D2 EC09–12, EC21–28 | Designed | TC-23 (inspection) [TC-03, TC-06, TC-10] |
| CON-05 | Uncertainty must not become accepted count | D0 I2/I13; D2 EC05, EC23, EC29–32 | Designed | TC-24 (inspection) [TC-08, TC-14] |
| CON-06 | Local-first system; separate controller safeguards | D0 deployment decision D3, C4/C8 | In progress | TC-25 (inspection) [TC-16, TC-17] |
| CON-07 | Follow third-party software and dataset licenses | D1 §4 build-vs-reuse and dataset list | In progress | TC-26 (license audit) |
| CON-08 | Non-clinical prototype, no PMS/certification | D0 system boundary; Requirements §2.4 | Designed | TC-27 (inspection of UI text and docs) |

All 27 requirement and constraint IDs map to named D0/D1/D2 elements; no row is orphaned. The reset, record-by-ID and integrated-scan endpoints in §3.1 extend the D1 draft. Model acceptance and settling thresholds remain under calibration.

## 7. Advisor Review Record

| Date | Review | Discussion and outcome |
|---|---|---|
| Not recorded in the provided materials | Faculty advisor review of these documents | No dated advisor-review meeting or feedback for this requirements/specification package is documented. No advisor approval is claimed. |
| Week 7, Fall 2026 (date not recorded) | Team/peer design review (D2 §6) | Reviewers questioned vibration feasibility and pill shape/size variation. The team retained the isolated camera arrangement, bounded vibration with operator review, and a plan to test varied pill shapes and clustering conditions. |

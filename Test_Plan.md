# PillVision — Test and Validation Plan

**CS 5001 — Assignment 10 | November 27, 2026**  
**Team:** Daniil Goncharuk, Nekruz Ashrapov, Max Shapiro  
**Baseline:** Requirements Document v1.1; Technical Specification v1.0 (both November 27, 2026)  
**Test execution:** CS 5002, Spring 2027

## 1. Scope of Testing

PillVision's release-1 counting prototype will be tested against the **Week 9 requirement IDs and priorities**. Unit, integration, bench and user checks cover its C1–C8 components. Test evidence is planned, not yet collected.

| ID (priority) | Component(s) | In-scope verification |
|---|---|---|
| REQ-01 (Must) | C1, C2 | Start/reset one session; TC-01 |
| REQ-02 (Must) | C2, C3 | Whole-tray capture or error; TC-02 |
| REQ-03 (Must) | C2, C3 | Reject unusable frames; TC-03 |
| REQ-04 (Should) | C2, C8 | Flat/cluttered classification; TC-04 |
| REQ-05 (Should) | C2, C4, C5 | Conditional vibration, ≤3 pulses; TC-05 |
| REQ-06 (Should) | C2, C3, C4, C6 | Drive-off and settling before recapture; TC-06 |
| REQ-07 (Must) | C2, C8 | Nonnegative integer count, confidence 0–1; TC-07 |
| REQ-08 (Must) | C1, C2, C8 | Count versus review/error with null count; TC-08 |
| REQ-09 (Should) | C2, MongoDB | Save/retrieve sessions and observations; TC-09 |
| REQ-10 (Should) | C3, C6, C7 | Lighting and tray framing; TC-10 |
| NFR-01 (Must) | C2, C4, C5 | Motor range/interlock/cutoff; TC-12 |
| NFR-02 (Should) | C2, C8, MongoDB | Stored model/session traceability; TC-13 |
| NFR-03 (Must) | C1–C4, C8, MongoDB | Faults yield error/review, never false accepted count; TC-14 |
| NFR-04 (Must) | C2, C8 | Count coverage and exact-match accuracy; TC-15 |
| NFR-05 (Should) | C1, C2, C8 | 2-second result timing; TC-16 |
| NFR-06 (Must) | C2, local API | Refuse off-device connections; TC-17 |
| NFR-07 (Should) | C1, C2 | First-time operator usability; TC-18 |
| NFR-08 (Should) | C2, system | Repeat-session stability; TC-19 |
| CON-01–CON-08 | C1–C8 / deployment | Scope, isolation, safety, licensing, non-clinical claims; TC-20–TC-27 |

**Test order:** motor safety and uncertainty first, then count accuracy, image failures, persistence, integrated workflow and usability. The D2 **EC01–EC32** edge-case list supplies boundary and failure conditions.

| Out of scope | Reason / test boundary |
|---|---|
| **Could: REQ-11**, CSV export (TC-11 reserved) | Deferred; REQ-09 save/retrieve remains tested. |
| **Won't:** PMS/barcode integration, employee login, prescription matching, manual-count entry, regulatory audit reporting | Not included in the release-1 C1–C8 counting core. |
| **Won't:** certified dispensing, dosage recommendations, automatic drug authentication or guaranteed damaged-pill identification | Student prototype; no validated clinical or drug-identity reference. |
| **Deferred alternative:** second camera, alternative angles, cloud deployment | Single fixed overhead camera and local inference are the release baseline. |
| **Limitations:** stuck/wet tablets, heavy stacks, occluded trays, untested shapes/lighting | Tests require safe **review/rejection**, not guaranteed automatic counts. |
| **Third-party internals:** purchased camera firmware, Ultralytics/YOLO, PyTorch, OpenCV, MongoDB | Verify PillVision's integration, faults and licensing, not supplier internal test suites. |

## 2. Verification and Validation Strategy

The team **verifies** REQ-01–REQ-10, NFR-01–NFR-08 and CON-01–CON-08 against the Week 9 specifications by code inspection, unit, integration, system, and hardware tests; REQ-11 is deferred. The team and advisor **validate** the complete counting/review behavior against the operator's needs, while five first-time test operators check Start, result reading and recognition of manual review. This is not a clinical validation.

| Layer | Approx. cases | Focus |
|---|---:|---|
| Unit | 22 | Validators, quality gates, state transitions, model response and pulse limits |
| Integration | 16 | C1↔C2, camera/model/controller/database contracts and injected faults |
| System | 12 | Complete runs, accuracy, cutoff, latency and repeated-session reliability |
| Acceptance | 8 | Operator tasks, count/review demonstration, advisor review |

These **58 planned executable cases** are TC-01–TC-19; **8 constraint inspections** are TC-20–TC-27. Test layer assignments are finalized before execution.

The controlled **independent variables** are pill quantity/layout (separated, touching, partial overlap), sample type, lighting, vibration command and injected failures. Measured **dependent variables** are counts, coverage, exact-match rate, model classification, cutoff, latency and task completion. Hold camera position and model weights fixed during the benchmark. Use 40 flat and 40 cluttered held-out images; 100 hand-counted tray layouts; 15 motor-pulse trials; 20 link-fault trials; 30 timing trials; 20 reliability sessions; and five users. Apply the thresholds in Section 3. Q-02 confidence and Q-03 settling thresholds are approved and frozen in the test configuration **before** dependent tests run.

## 3. Measurable Success Criteria

| Metric / Week 9 ID | Pass threshold | Measurement |
|---|---|---|
| Sessions / REQ-01 | 1 active session; 0 extra on duplicate Start | TC-01 session IDs/states |
| Complete image / REQ-02 | 100% accepted captures show all 4 tray corners | TC-02 image inspection |
| Quality gate / REQ-03 | 20/20 invalid rejected; 20/20 valid accepted | TC-03 labeled fixtures |
| Clutter classifier / REQ-04 | ≥34/40 flat and ≥34/40 cluttered correct | TC-04 held-out labels |
| Vibration / REQ-05 | 0 pulses for flat; ≤3 for cluttered, 4th rejected | TC-05 command logs |
| Recapture / REQ-06 | 100% after `drive_off=true` and passed settling | TC-06 timestamps/logs |
| Count schema / REQ-07 | 100/100 valid responses: integer ≥0, confidence 0–1 | TC-07 schema validation |
| Acceptance / REQ-08 | 0 unsupported accepted counts; review/error has `count:null` | TC-08 logs/UI |
| Storage / REQ-09 | 20/20 records save/retrieve identically | TC-09 readback |
| Lighting / REQ-10 | 100% accepted frames pass light/framing gate | TC-10 C7 and image logs |
| Safety / NFR-01 | 50–1000 ms, intensity 0–1, cutoff ≤command+10 ms; 20/20 link faults safe | TC-12 analyzer |
| Traceability / NFR-02 | 20/20 stored results link session, observation and model version | TC-13 database check |
| Safe errors / NFR-03 | 20/20 injected faults return error/review with null accepted count | TC-14 fault log |
| Accuracy / NFR-04 | ≥80/100 trays accepted; ≥90% exact among accepted | TC-15 ground truth |
| Latency / NFR-05 | ≥29/30 results (count **or review**) in ≤2 s after image capture | TC-16 event times |
| Local API / NFR-06 | 20/20 off-device attempts blocked; localhost works | TC-17 network checks |
| Usability / NFR-07 | ≥4/5 unaided users start and read status within 2 min each | TC-18 observation |
| Reliability / NFR-08 | ≥19/20 valid sessions without unexpected termination | TC-19 logs |

Use a disjoint training/test split, record counts by pill arrangement, and freeze model and device settings. The acceptance-confidence (Q-02) and settling (Q-03) thresholds are still calibration parameters: tests depending on them remain **Blocked** until specified and recorded; these values are not fabricated here.

## 4. Test Cases

The five columns below follow the assignment template. Suffixes such as **TC-01.1** are execution cases within the **TC-01** group in Technical Specification v1.0. At least three cases (including an edge/failure case) cover each in-scope REQ/NFR group. Each test starts with the named data fixture, clean session and frozen configuration; the steps are followed in order. **All statuses are Not Run** because this is a pre-implementation plan.

| ID | Description | Numbered steps | Expected result | Status |
|---|---|---|---|---|
| TC-01.1 | REQ-01 Start | 1) Clear sessions; 2) load 10-pill tray; 3) Start; 4) list sessions. | Exactly one new active session and unique ID. | Not Run |
| TC-01.2 | REQ-01 [Edge] duplicate Start | 1) Start; 2) press Start five more times within 1 s; 3) list sessions. | Exactly one active ID; duplicates ignored or rejected (409). | Not Run |
| TC-01.3 | REQ-01 [Edge] Reset mid-pulse | 1) Start cluttered run; 2) Reset during pulse; 3) inspect I6, UI, session. | Motor stops; session cancelled; old result not displayed. | Not Run |
| TC-01.4 | REQ-01 [Edge] malformed action | 1) Send action `pause`; 2) reset without session ID; 3) check C4 log. | Both rejected (400); no hardware command or state change. | Not Run |
| TC-02.1 | REQ-02 whole tray | 1) Mark tray corners; 2) load 20 pills; 3) capture; 4) inspect image. | All four markers and pills in frame; timestamp recorded. | Not Run |
| TC-02.2 | REQ-02 [Edge] camera disconnected | 1) Disconnect camera; 2) Start; 3) check I2; 4) reconnect/retry. | Error/null count; no inference; retry captures normally. | Not Run |
| TC-02.3 | REQ-02 [Edge] invalid upload | 1) Upload disguised text, truncated JPEG and BMP via `/images`. | 3/3 rejected (400); no valid observation. | Not Run |
| TC-03.1 | REQ-03 invalid frames | 1) Submit 20 invalid fixture frames; 2) check C8 invocation log. | 20/20 rejected; 0 C8 calls and accepted counts. | Not Run |
| TC-03.2 | REQ-03 valid control | 1) Submit 20 labeled valid frames; 2) examine quality-gate outcomes. | 20/20 pass through to C8. | Not Run |
| TC-03.3 | REQ-03 [Edge] brightness boundary | 1) With frozen brightness cutoff, submit images just below/at/above cutoff; 2) repeat 3 times. | Below rejected; at/above accepted, consistently. | Not Run |
| TC-04.1 | REQ-04 flat classification | 1) Probe 40 unseen flat images; 2) compare model labels. | At least 34/40 flat; record version/confusion matrix. | Not Run |
| TC-04.2 | REQ-04 clutter classification | 1) Probe 40 unseen cluttered images; 2) compare labels. | At least 34/40 cluttered; save wrong-label cases. | Not Run |
| TC-04.3 | REQ-04 [Edge] invalid image | 1) Upload five underlit frames; 2) attempt probe; 3) check C8 calls. | 5/5 rejected upstream; 0 classifier invocations. | Not Run |
| TC-05.1 | REQ-05 flat control | 1) Mock C8 `flat`; 2) run session; 3) inspect C4 log. | 0 pulse commands. | Not Run |
| TC-05.2 | REQ-05 clutter control | 1) Mock C8 `cluttered`; 2) run until resolution/limit; 3) inspect commands. | 1–3 pulses, each tied to clutter; never >3. | Not Run |
| TC-05.3 | REQ-05 [Edge] fourth pulse | 1) Keep C8 mock cluttered; 2) issue 3 pulses; 3) request fourth. | 409; no fourth C4 command; status review/null. | Not Run |
| TC-06.1 | REQ-06 [Edge] motor on | 1) Hold simulated I6 `drive_off=false`; 2) request recapture. | No accepted frame or inference while drive is on. | Not Run |
| TC-06.2 | REQ-06 settled recapture | 1) Run one pulse; 2) log I6 stop, settling and capture times. | Capture after drive-off **and** successful settling. | Not Run |
| TC-06.3 | REQ-06 [Edge] disturbed tray | 1) After motor stops, disturb tray; 2) inspect motion and recapture logs. | Moving frame discarded; capture only after settled. | Not Run |
| TC-07.1 | REQ-07 schema | 1) Infer on 100 valid labeled samples; 2) validate result schema. | 100/100 nonnegative integers, confidence in [0,1]. | Not Run |
| TC-07.2 | REQ-07 [Edge] false zero | 1) Test 5 verified empty trays; 2) inject 5 zero detections on labeled nonempty images. | Supported empty may return 0; 5 unsupported zeros go to review. | Not Run |
| TC-07.3 | REQ-07 [Edge] malformed model | 1) Mock counts −1 and "abc", then confidence 1.4; 2) probe each. | 3/3 rejected; 0 invalid results aggregated. | Not Run |
| TC-08.1 | REQ-08 accepted count | 1) Load flat 30-pill tray; 2) run; 3) inspect I2/UI. | With sufficient evidence, status complete and count 30. | Not Run |
| TC-08.2 | REQ-08 [Edge] low confidence | 1) Mock a count with confidence below frozen acceptance cutoff; 2) run. | Review with `count:null`; no accepted number. | Not Run |
| TC-08.3 | REQ-08 [Edge] no valid images | 1) Simulate only blank captures; 2) run; 3) inspect final state. | Review/null count; zero accepted inference results. | Not Run |
| TC-08.4 | REQ-08 [Edge] retry exhausted | 1) Keep C8 cluttered; 2) run 3 pulses; 3) inspect final I2. | Review/null count after pulse limit. | Not Run |
| TC-09.1 | REQ-09 save/readback | 1) Run/save 20 mixed-outcome sessions; 2) retrieve each by ID. | 20/20 stored fields match ground-truth records. | Not Run |
| TC-09.2 | REQ-09 [Edge] DB down | 1) Stop MongoDB before save; 2) save; 3) restart and retry. | 500 and not-saved warning; retry succeeds. | Not Run |
| TC-09.3 | REQ-09 [Edge] unknown ID | 1) GET an absent valid ID; 2) GET malformed ID. | 404 and 400 respectively; no new session. | Not Run |
| TC-10.1 | REQ-10 lamp enabled | 1) Run 10 normal captures with working C7; 2) check light/image logs. | All accepted frames well lit; C7 on during capture. | Not Run |
| TC-10.2 | REQ-10 [Edge] tray cropped | 1) Shift tray edge outside field of view; 2) Start. | Frame rejected; reposition prompt; no accepted count. | Not Run |
| TC-10.3 | REQ-10 [Edge] LED off | 1) Disable C7; 2) capture in dim and sufficient ambient light. | Accept only frames passing same illumination quality gate. | Not Run |
| TC-12.1 | NFR-01 [Edge] command bounds | 1) Send 49/50/1000/1001 ms, −0.01/0/1/1.01 intensity, then missing `command_id`. | Valid bounds accepted; all invalid commands 400 and no drive. | Not Run |
| TC-12.2 | NFR-01 measured cutoff | 1) Measure 50/500/1000 ms pulses, 5 each, at intensity 0.5. | All 15 energize then turn off by command+10 ms. | Not Run |
| TC-12.3 | NFR-01 [Edge] link cut | 1) Start 1000 ms pulse; 2) drop USB link at 100 ms; 3) repeat 20 times. | 20/20 cut off locally by allowed time; capture blocked. | Not Run |
| TC-12.4 | NFR-01 [Edge] overlapping pulses | 1) Start 1000 ms pulse; 2) send another at 200 ms. | 409; no overlapping or extended motor drive. | Not Run |
| TC-13.1 | NFR-02 stored links | 1) Fetch 20 stored inference records; 2) resolve session/observation/version links. | 20/20 valid links and nonempty model version. | Not Run |
| TC-13.2 | NFR-02 model changed | 1) Run 3 sessions with model A; 2) switch to B; 3) run 3. | 6/6 results identify correct model version. | Not Run |
| TC-13.3 | NFR-02 [Edge] stale result | 1) Delay inference; 2) Reset; 3) start another session; 4) release result. | Old output discarded/kept with old ID; no cross-session overwrite. | Not Run |
| TC-14.1 | NFR-03 [Edge] camera faults | 1) Inject five disconnect/capture faults; 2) inspect I2/UI. | 5/5 error/review with `count:null`. | Not Run |
| TC-14.2 | NFR-03 [Edge] model faults | 1) Inject five crash/timeout/503 faults; 2) inspect I2/UI. | 5/5 error/review with `count:null`. | Not Run |
| TC-14.3 | NFR-03 [Edge] database faults | 1) Inject five write failures before completion/save; 2) inspect I2/UI. | 5/5 show failure with no newly accepted count. | Not Run |
| TC-14.4 | NFR-03 [Edge] actuator faults | 1) Use bench-safe simulator to inject five stall/drive failures; 2) inspect I2/UI. | 5/5 error/review with `count:null`; no assumed movement. | Not Run |
| TC-15.1 | NFR-04 benchmark coverage | 1) Run 100 frozen-layout trays; 2) count `complete` statuses. | At least 80/100 accepted. | Not Run |
| TC-15.2 | NFR-04 benchmark accuracy | 1) Compare all accepted TC-15.1 counts to independently hand-counted truth. | At least 90% exact among accepted; report by layout. | Not Run |
| TC-15.3 | NFR-04 [Edge] stuck/stacked | 1) Run 10 out-of-benchmark stuck/stacked layouts; 2) compare outcomes. | Each exact count correct or review; 0 wrong accepted counts. | Not Run |
| TC-16.1 | NFR-05 frame-to-result time | 1) Run 30 flat 30-tablet trials; 2) subtract frame time from UI time. | At least 29/30 count-or-review results in ≤2 s. | Not Run |
| TC-16.2 | NFR-05 AC-01.1 demonstration | 1) During 30 timing trials, record accepted counts and display times. | At least 29/30 show accepted count 30 within 2 s. | Not Run |
| TC-16.3 | NFR-05 [Edge] cold model | 1) Reboot host; 2) open app; 3) run first scan when ready. | Start gated until ready; capture-to-result ≤2 s. | Not Run |
| TC-17.1 | NFR-06 local bind | 1) Start app; 2) inspect listener IP using `ss` or `netstat`. | API binds 127.0.0.1/::1, not LAN/0.0.0.0. | Not Run |
| TC-17.2 | NFR-06 [Edge] off-device | 1) Send 20 requests to host LAN IP from second device; 2) inspect logs. | 20/20 blocked; zero requests processed. | Not Run |
| TC-17.3 | NFR-06 localhost request | 1) GET `/api/v1/sessions` from 127.0.0.1. | 200 and valid session-list schema. | Not Run |
| TC-18.1 | NFR-07 new user Start | 1) Give 5 first-time users loaded trays; 2) ask them to Start unaided. | At least 4/5 start within 2 min. | Not Run |
| TC-18.2 | NFR-07 user reads result | 1) Ask same 5 users to locate count/status; 2) time each. | At least 4/5 identify it within 2 min. | Not Run |
| TC-18.3 | NFR-07 [Edge] review meaning | 1) Show same users a `review` screen; 2) ask what action is required. | At least 4/5 identify need for manual count/review. | Not Run |
| TC-19.1 | NFR-08 repeated sessions | 1) Run 20 valid sessions without restart; 2) log crashes/terminations. | At least 19/20 finish without unintended termination. | Not Run |
| TC-19.2 | NFR-08 [Edge] Reset stress | 1) Reset midway through 5 of 20 sessions; 2) inspect all states. | 0 crashes; only targeted sessions cancelled. | Not Run |
| TC-19.3 | NFR-08 terminal state | 1) Query all 20 TC-19.1 sessions after run. | 20/20 terminal: complete/review/error/cancelled. | Not Run |
| TC-20 | CON-01 scope inspection | 1) Compare C1–C8 release build with prohibited production features. | Counting works with 0 PMS/cloud/dispensing dependencies. | Not Run |
| TC-21 | CON-02 optics isolation | 1) Inspect bridge and carrier; 2) run valid pulse. | Camera/light remain fixed; only tray carrier moves. | Not Run |
| TC-22 | CON-03 actuation inspection | 1) Review firmware and TC-05/TC-12 evidence. | 50–1000 ms, intensity 0–1, ≤3 pulses; no continuous drive. | Not Run |
| TC-23 | CON-04 frame inspection | 1) Review framing, lighting and motion logs (TC-03/06/10). | 0 invalid or unsettled frames accepted. | Not Run |
| TC-24 | CON-05 uncertainty inspection | 1) Inspect all TC-08/14 review and error outputs. | Every review/error has `count:null`; no false accepted results. | Not Run |
| TC-25 | CON-06 local-first inspection | 1) Disconnect internet; 2) run localhost and independent C4 safety checks. | Core workflow works offline; host-only API and local motor cutoff. | Not Run |
| TC-26 | CON-07 license audit | 1) Inventory libraries, weights and images; 2) verify licenses/attribution. | 0 redistributed items with unresolved permissions. | Not Run |
| TC-27 | CON-08 nonclinical inspection | 1) Search UI, README and demo for medical/certification claims. | 0 clinical approval claims; prototype limits disclosed. | Not Run |

**TC-11 (REQ-11, Could):** reserved for CSV export, deferred and **Not Run**; no Pass is claimed. Owners: **Daniil Goncharuk** coordinates C2, safety and system tests; **Nekruz Ashrapov** handles C1, model implementation and storage tests; **Max Shapiro** handles C3–C5 hardware and reviews C8. Each owner provides evidence for their components.

## 5. Test Environment

| Environment | Software / hardware | Test data and network |
|---|---|---|
| **Development** | Team laptops; Python 3.11, FastAPI, `pytest`, camera/C4/C8 mocks, local MongoDB or `mongomock` | Seeded fixtures; unit tests and injected failures; no external network dependency |
| **Staging** | Designated laptop; C3 overhead USB camera, C7 diffuse light, C6 isolated tray, C5 two motors, ESP32 C4, logic analyzer; OpenCV 4.5+, YOLO11n-cls/seg, PyTorch, local MongoDB/PyMongo | Frozen held-out images and 100 ground-truth trays; loopback API; separate LAN denial test |
| **Pilot** | Same fixed rig and release-candidate model; browser-based C1 interface | Placebo/vitamin tablets; five users and advisor; no prescription/patient records or cloud inference |

Before M4, capture **exact OS/build, Chrome/Firefox browser build, camera model/resolution/fps, CPU/GPU/RAM, ESP32 firmware, Python and package versions, model hashes and Git commit** in the version-controlled test environment manifest. Their final values are not known at plan time and must not be represented as already tested. Technical Specification v1.0 selects a local HTML/CSS/JavaScript UI and **FastAPI**. Lock focus/exposure where possible, track light levels, model and session IDs, and record the approved Q-02 confidence and Q-03 settling settings before use. Run physical tests with limited power and simulated motor faults where possible; never stall an energized motor by hand. Record test ID, operator, data version, logs, observed result and status for every trial.

## 6. Pass and Fail Criteria

**Individual:** A case is **Pass** only when *every* outcome in its Section 4 Expected Result cell meets the Section 3 threshold. It is **Fail** if any stated condition fails; **Blocked** when a dependency, calibrated setting or required device is unavailable; and **Not Run** before execution. No Blocked/Not Run case is counted as passed. Quantitative thresholds are inclusive (for example, ≥34/40; ≥80/100; 29/30; ≤2 s). A wrong accepted count in the 10 unsafe-layout cases is a failure even if aggregate accuracy passes.

**Whole plan:** all nine **Must** requirement groups (REQ-01/02/03/07/08 and NFR-01/03/04/06), their individual cases, and **TC-20–TC-27** constraint inspections must pass. In particular: 20/20 safe controller link failures; no unsupported accepted counts; ≥80% coverage and ≥90% exact among accepted. Complete the integration/system demo, publish evidence, and close all critical/high defects. **Should** targets (including classification, latency, usability and reliability) are measured and must pass to be claimed achieved; any failed Should is explicitly documented for advisor review and release decision, never silently passed. The deferred Could REQ-11 is excluded. A failing/blocked required safety or Must case, open high/critical defect, absent evidence, or missing advisor sign-off means **not done**.

## 7. Test Schedule

This schedule uses the Week 8 **CM07 and M1–M10** milestones. Unit/integration tests run during development; system and acceptance tests precede review/demo.

| Milestone | Test activity / layer | Owner | Required evidence |
|---|---|---|---|
| CM07 · Fall 2026 W10 | Review test IDs, thresholds, scope and owners (planning) | Daniil; team | `Test_Plan.md`, test coverage review |
| M1 · Nov 24, 2026 | Inspect stationary optics, isolated tray and motor-stop design | Max, Daniil | Drawings and safety checklist |
| M2 · Dec 4, 2026 | Freeze dataset split, test fixtures and API contracts | Max, Nekruz | Data manifest; interface review |
| M3 · Dec 18, 2026 | Inspect session records, isolation and persistence fixtures | Nekruz, Daniil | Model/schema and fixture review |
| M4 · Jan 29, 2027 | Unit + integration: C2/C3/C4/C8, model adapter and pulse cutoff | Max, Nekruz, Daniil | `pytest` report, integration logs, analyzer traces |
| M5 · Feb 12, 2027 | Held-out clutter-classifier evaluation | Nekruz | Confusion matrix, model hash |
| M6 · Feb 26, 2027 | UI/inference integration, accuracy baseline, timing | Nekruz, Daniil | Screenshots, counts, timing sheet |
| M7 · Mar 12, 2027 | Fault-injection integration/system; drive-off, retries and stale data | Daniil, Max | Failure logs, fixes and retests |
| M8 · Apr 2, 2027 | Whole-system counting and advisor preliminary acceptance | Whole team; advisor | End-to-end log, demo record, feedback |
| M9 · Apr 12, 2027 | Regression, requirements and constraint inspection, final report | Daniil; component owners | Test results, traceability, defect list |
| M10 · Apr 16, 2027 | Final system/acceptance demonstration and sign-off | Whole team; advisor | Acceptance checklist, demo, sign-off |

## 8. Definition of Done

### Feature level

- [ ] Linked to an approved Week 9 REQ/NFR and matching test-case IDs.
- [ ] Unit/integration tests and an edge/failure case pass, with saved evidence.
- [ ] Applicable metric, motor-safety and error-handling checks pass.
- [ ] Another teammate reviews code/tests; interfaces and documentation are updated.
- [ ] No critical/high defects remain; minor defects are logged with an owner.
- [ ] Feature owner and reviewer approve the change.

### Project level

- [ ] Every Must group has ≥3 test cases with a failure/edge case; all Must tests and TC-20–TC-27 pass.
- [ ] Required unit, integration, system and acceptance evidence is recorded; failed Should metrics are disclosed.
- [ ] Full C1–C8 count/vibrate/settle/review flow works; uncertain outcomes never claim an accepted count.
- [ ] Motor bounds (50–1000 ms, 0–1 intensity, ≤3 pulses), independent cutoff and settling gates pass.
- [ ] No critical/high defects remain; limitations and deferred REQ-11 are recorded.
- [ ] Test results, traceability, README Section 3, design-report appendix and demo steps are current.
- [ ] All three team members review the results and the faculty advisor records acceptance or conditions.


# PillVision — Presentation Run Sheet

**Course:** CS 5001 — Senior Design I | Assignment 13  
**Team:** Daniil Goncharuk, Nekruz Ashrapov, Max Shapiro  
**Presentation limit:** 10 minutes + 5 minutes of Q&A (confirm with instructor)  
**Planned presentation:** 9 minutes 30 seconds (30-second buffer)  
**Proposed timekeeper:** Max Shapiro; Daniil Goncharuk takes over while Max presents.  
**Status:** Proposed run sheet based on the earlier nine-slide deck plan. Confirm slide titles, speaker assignments and timing against the final recording/deck before committing. Actual rehearsal data must be entered by the team.

## 1. Slide Schedule and Hand-offs

Times are elapsed from the beginning of the presentation, not clock times. Backup slides are reserved for Q&A.

| Slide | Topic | Speaker | Start | Duration | Hand-off / transition line |
|---|---|---|---|---|---|
| 1 | PillVision — Project Purpose and Goals | Daniil Goncharuk | 0:00 | 0:55 | “Now that we have introduced the problem, let me introduce the team behind PillVision.” |
| 2 | Our Team — Team Members and Advisor | Daniil Goncharuk | 0:55 | 0:40 | “Next, I’ll explain how the proposed system addresses the counting problem.” |
| 3 | Project Abstract | Daniil Goncharuk | 1:35 | 1:35 | “That is our overall approach. Nekruz will now walk through the user needs and system design.” |
| 4 | Users & System Design | Nekruz Ashrapov | 3:10 | 1:05 | “With that workflow in mind, here are the constraints that shaped our design.” |
| 5 | Design Constraints | Nekruz Ashrapov | 4:15 | 0:55 | “These constraints guide what we have designed so far and what still needs to be tested.” |
| 6 | Project Progress | Nekruz Ashrapov | 5:10 | 1:10 | “Max will explain what we plan to accomplish next and how we will divide the remaining work.” |
| 7 | End-of-Term Accomplishments | Max Shapiro | 6:20 | 1:05 | “To reach these milestones, we have divided the implementation and testing responsibilities across the team.” |
| 8 | Division of Work | Max Shapiro | 7:25 | 1:00 | “Finally, here is what we expect to demonstrate at the Expo.” |
| 9 | Expected Expo Demo | Max Shapiro | 8:25 | 1:05 | “That concludes our presentation. Thank you for listening. We are happy to answer your questions.” |
| — | Timing buffer | Team | 9:30 | 0:30 | Finish by 10:00; transition to Q&A. |

## 2. Speaking Roles and Timekeeping

| Member | Presentation responsibility | Planned speaking time | Q&A focus |
|---|---|---|---|
| Daniil Goncharuk | Introduction, problem framing, team and project approach (slides 1–3) | 3:10 | Vision coordination, uncertainty, accuracy and validation |
| Nekruz Ashrapov | User stories, architecture, constraints and progress (slides 4–6) | 3:10 | ML models, user interface, data storage and evaluation |
| Max Shapiro | Milestones, work allocation, Expo demonstration and closing (slides 7–9) | 3:10 | Camera, hardware, vibration, implementation schedule |
| **Total** | | **9:30** | |

- Max starts the timer on slide 1 and monitors elapsed time through slide 6. Daniil monitors slides 7–9.
- Speaker hand-offs occur at 3:10 and 6:20. If running behind, shorten examples and avoid repeating slide content; do not skip safety limitations or the closing.
- Aim to finish at 9:30. The remaining 30 seconds absorb transitions or minor delays.
- During Q&A, the designated owner answers first; other teammates add details only when needed. Keep the five-minute limit in mind.

## 3. Anticipated Questions and Answers

These answers describe the documented design and planned validation, not demonstrated performance. Owners are proposed for the presentation.

| # | Anticipated question | Owner | Short answer |
|---|---|---|---|
| 1 | What problem does PillVision solve, and who is the intended user? | Daniil | It estimates pill counts from tray images to reduce manual counting effort for pharmacy technicians. Touching or overlapping pills can cause counting errors; uncertain results are sent for operator review. |
| 2 | Why use computer vision rather than mechanical separation alone? | Daniil | Instance segmentation is intended to distinguish individual pills, including some touching pills. Short vibration pulses are used only when clutter remains unresolved, avoiding unnecessary motion. The approach must be validated on representative tray layouts. |
| 3 | What machine learning models are you planning to use? | Nekruz | YOLO11n-cls for flat-versus-cluttered classification and YOLO11n-seg for instance segmentation and counting, with OpenCV image-quality checks. We plan to fine-tune and evaluate the models using pill-image datasets. |
| 4 | Why use one overhead camera instead of multiple cameras? | Max | The release-1 baseline uses a fixed overhead camera and diffuse lighting to keep hardware and processing manageable. The camera remains separate from the moving tray. Alternative views or a second camera are deferred unless later evidence justifies them. |
| 5 | How do you prevent the vibration system from running continuously? | Max | The ESP32 controller independently limits pulses to 50–1000 ms and enforces motor cutoff. The coordinator permits at most three decluttering pulses and requires drive-off confirmation and settling before recapture (REQ-05, REQ-06, NFR-01). |
| 6 | What happens if the camera cannot see all the pills or the model is uncertain? | Daniil | Invalid or moving frames are rejected. If evidence remains insufficient, the system returns review or error with no accepted count, rather than presenting an unsupported result (REQ-03, REQ-08, NFR-03). |
| 7 | How will you measure counting accuracy? | Daniil | TC-15 uses 100 hand-counted tray layouts, including separated, touching and partially overlapping pills. The target is at least 80 accepted layouts out of 100, with at least 90% exact counts among accepted layouts (NFR-04). These are planned thresholds, not results. |
| 8 | How will the system store results and protect data? | Nekruz | The baseline processes images locally and uses a local API restricted to the host. MongoDB is planned for session, observation and model-version records; CSV export is optional (REQ-09, REQ-11, NFR-06). |
| 9 | What confidence threshold will you use to accept a count? | Nekruz | **Open item:** the threshold is not finalized. We will calibrate it on representative labeled images, review it with the team/advisor and freeze it before the dependent validation tests. |
| 10 | How will you choose the motor intensity and determine when the tray has settled? | Max | **Open item:** the exact settings and settling threshold still require bench testing. We will vary bounded pulse settings, inspect motion and camera frames, and select repeatable settings before integrated testing. |
| 11 | Is PillVision ready for clinical use or able to identify incorrect medications? | Daniil | No. It is a non-clinical counting prototype. Drug authentication, guaranteed damaged-pill detection, pharmacy management system integration and certified dispensing are outside release-1 scope (CON-08). |
| 12 | What will you demonstrate at the Expo? | Max | The planned demo is a complete operator workflow: load the tray, capture an image, classify clutter, vibrate and recapture if needed, then display a count or request review. We will also show measured validation results and known limitations once testing is complete. |

## 4. Full-Group Timed Rehearsal Log

**Required:** Record at least one actual full-group timed rehearsal. The table below is a template, not evidence that a rehearsal occurred. Enter measured times and observations after rehearsal (or from a documented rehearsal record).

| Field | Rehearsal 1 |
|---|---|
| Date / time | TBD |
| Participants present | TBD |
| Deck version used | TBD |
| Timekeeper | TBD |
| Location / recording method | TBD |
| Total measured presentation time | TBD |
| Within 10-minute limit? | TBD |

| Section | Speaker | Planned | Actual measured | Notes / adjustments |
|---|---|---|---|---|
| Slides 1–3 | Daniil Goncharuk | 3:10 | TBD | TBD |
| Slides 4–6 | Nekruz Ashrapov | 3:10 | TBD | TBD |
| Slides 7–9 | Max Shapiro | 3:10 | TBD | TBD |
| **Total** | All | **9:30** | **TBD** | Include transitions in measured time. |
| Practice Q&A (if rehearsed) | All | Up to 5:00 | TBD | TBD |

**Rehearsal observations and follow-up actions:**

- Timing / pacing: TBD
- Slide readability, hand-offs and audio: TBD
- Questions or issues identified: TBD
- Changes to make, responsible member and completion status: TBD

## 5. Presentation-Day Checklist

- [ ] Confirm final deck order and speaker assignments; update this run sheet to match.
- [ ] Complete and record the full-group timed rehearsal.
- [ ] Review advisor feedback and close or consciously defer remaining issues.
- [ ] Export final deck as `PillVision_Presentation_Final.pdf` or `.pptx`.
- [ ] Confirm backup deck opens on another computer and the AI-use disclosure backup slide is included if applicable.
- [ ] Test recording audio and share permissions; post final deck and video links in the team spreadsheet.
- [ ] Confirm presentation slot and time limit with the instructor.

## 6. Design References

- PillVision D0 High-Level Design, D1 Detailed Design and D2 Detailed Design.
- PillVision Requirements Document v1.1 (November 27, 2026).
- PillVision Technical Specification v1.0 (November 27, 2026).
- PillVision Test and Validation Plan (November 27, 2026).
- Assignment 8 project management plan and earlier nine-slide presentation outline.

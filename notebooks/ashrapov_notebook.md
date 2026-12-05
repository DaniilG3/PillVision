# PillVision — Individual Design Notebook
**Student:** Nekruz Ashrapov  
**Course:** CS 5001 — Senior Design I | Fall 2026  
**Team:** Daniil Goncharuk, Nekruz Ashrapov, Max Shapiro  
**Advisor:** Dr. Hrishikesh Vinayak Bhide

**Documented responsibilities:** D0: C1 User Interface. Implementation plan: T6–T9 (segmentation, clutter classification, session data and user interface).

**Record note:** All weekly entries were reconstructed from the meeting notebook and project documents. Weekly hours are estimates pending individual confirmation; Weeks 1–4 lack dated personal records. December 1 is included in Week 14 as a closeout.

## Weeks 1–3

### Week 1 — Team formation

**Work / individual focus:** Team formation was the course focus; no individual early-week activity is identified in the meeting notes.  
**Decision:** Confirm my role in agreeing to team expectations and the division of work.  
**Blocker / open issue:** No dated personal activity or meeting duration is available.  
**Hours:** 2 h  

### Week 2 — Problem framing

**Work / individual focus:** The course emphasized problem framing. The eventual project created a need for image recognition and a usable counting interface.  
**Decision:** The pill-counting topic was documented later in September; my contribution to its early selection needs confirmation.  
**Blocker / open issue:** No individual early research record is available.  
**Hours:** 3 h  

### Week 3 — Advisor and constraints

**Work / individual focus:** The course addressed finding an advisor and identifying constraints. The later UI/model work depends on feasible data and reliable feedback.  
**Decision:** The team eventually selected Dr. Bhide; the first recorded advisor meeting was October 15.  
**Blocker / open issue:** Confirm my advisor outreach and constraints work.  
**Hours:** 2 h  

## Weeks 4–7

### Week 4 — User stories and use cases

**Work / individual focus:** Assignment 4 describes technician counting, manager oversight and pharmacist record access. These needs are relevant to the user interface.  
**Decision:** Design for clear counts and manual-review guidance; wider pharmacy integration was later deferred.  
**Blocker / open issue:** My individual user-story edits are not documented.  
**Hours:** 3 h  

### Week 5 — Project direction and user stories (September 22–28)

**Work / individual focus:** At the September 22 meeting the team discussed users and agreed to a weekly meeting schedule. The September 25 note records the project direction.  
**Decision:** The interface should serve the counting workflow and make uncertain results apparent.  
**Blocker / open issue:** Overlap and clustering can make a displayed count unreliable.  
**Hours:** 4 h  

### Week 6 — Task lists and system structure (September 29–October 5)

**Work / individual focus:** The team discussed task lists and component boundaries. D0 names me as the C1 User Interface owner.  
**Decision:** Keep the UI responsible for commands and result display while C2 handles counting decisions.  
**Blocker / open issue:** The UI depends on a defined session and result contract from C2.  
**Hours:** 3 h  

### Week 7 — Division of work (October 6–12)

**Work / individual focus:** The team discussed the effort matrix. The later plan assigns me T6–T9: both vision models, session records and UI.  
**Decision:** Separate classification and segmentation work and coordinate shared data boundaries.  
**Blocker / open issue:** Dataset quality and model training requirements are not yet established.  
**Hours:** 3 h  

## Weeks 8–11

### Week 8 — Constraints and first advisor meeting (October 13–19)

**Work / individual focus:** The team reviewed constraints and presented progress to the advisor on October 15. The design addresses overlap and image conditions.  
**Decision:** Use a flat/cluttered classifier and an instance-segmentation model, and display manual review when uncertain.  
**Blocker / open issue:** Touching pills, shadows and model confidence may affect predictions.  
**Hours:** 4 h  

### Week 9 — Presentation planning (October 20–26)

**Work / individual focus:** The presentation planning meeting organized stakeholder stories and the system flow. My documented planned presentation covers slides 4–6.  
**Decision:** Explain technician, manager and pharmacist needs along with the limits of automated counting.  
**Blocker / open issue:** Technical detail needs to fit a short presentation without overstating capability.  
**Hours:** 4 h  

### Week 10 — Slideshow and technical approach (October 27–November 2)

**Work / individual focus:** The slideshow discussion included D1 model selection and the MongoDB session structure. The presentation describes planned, not implemented, behavior.  
**Decision:** Use YOLO11n-cls for clutter and YOLO11n-seg for individual pill masks; retain separate observations and results.  
**Blocker / open issue:** Training data, model performance and the final UI behavior still require validation.  
**Hours:** 5 h  

### Week 11 — Presentation review and prototype resources (November 3–9)

**Work / individual focus:** The team reviewed presentation clarity and met with the advisor on November 6 about fabrication resources.  
**Decision:** The prototype plan can use campus 3D printing, while the software must communicate count or review clearly.  
**Blocker / open issue:** Model inputs depend on a stable camera, tray and lighting setup.  
**Hours:** 3 h  

## Weeks 12–14

### Week 12 — Design report organization (November 10–16)

**Work / individual focus:** The team organized final design documents. The model and UI contracts need to match the D1 data model and D2 error behavior.  
**Decision:** Use consistent session and inference terminology for the software handoff.  
**Blocker / open issue:** Version differences between design documents may cause interface confusion.  
**Hours:** 3 h  

### Week 13 — Requirements and scope (November 17–23)

**Work / individual focus:** The team reviewed measurable requirements and defined release-1 boundaries. Session history and UI behavior were included in the baseline.  
**Decision:** Keep the counting interface simple; defer employee login, barcode and pharmacy-system integration.  
**Blocker / open issue:** Confidence thresholds and usability targets are not verified yet.  
**Hours:** 4 h  

### Week 14 — Advisor feedback and final design (November 24–30; December 1 closeout)

**Work / individual focus:** The team presented to the advisor November 24 and finalized its requirements, specification and test plan November 27. December 1 covered closeout.  
**Decision:** Use planned held-out classifier and counting tests, and check operator recognition of review/error status.  
**Blocker / open issue:** Dataset selection, training, model accuracy and user testing remain future work.  
**Hours:** 6 h

## Total Hours

**Estimated total hours:** 49 h.

## Semester Summary

This semester, the team defined the user interface, computer vision approach and session-data structure for PillVision. My assigned responsibilities focus on the UI and the planned classification and segmentation models, with clear feedback when a count needs manual review. The design connects these software components to the Vision Coordinator and the physical capture setup. Next semester, my focus will be on preparing and validating the models, implementing the counting interface and checking that session records and uncertainty messages work as intended.

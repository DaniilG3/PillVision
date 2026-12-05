# PillVision — Individual Design Notebook
**Student:** Max Shapiro  
**Course:** CS 5001 — Senior Design I | Fall 2026  
**Team:** Daniil Goncharuk, Nekruz Ashrapov, Max Shapiro  
**Advisor:** Dr. Hrishikesh Vinayak Bhide

**Documented responsibilities:** D0: C3 Camera, C4 Hardware Controller, C5 Vibration Assembly, C8 Inference Model / Software. Implementation plan: T1–T5 (physical layout, mounts/camera, coordinator API/workflow and datasets).

**Record note:** All weekly entries were reconstructed from the meeting notebook and project documents. Weekly hours are estimates pending individual confirmation; Weeks 1–4 lack dated personal records. December 1 is included in Week 14 as a closeout.

## Weeks 1–3

### Week 1 — Team formation

**Work / individual focus:** The course began with team formation. The available log names the team but does not document my individual work that week.  
**Decision:** Confirm my involvement in forming the team and agreeing on responsibilities.  
**Blocker / open issue:** No dated early-week record or hours are available.  
**Hours:** 2 h  

### Week 2 — Problem framing

**Work / individual focus:** Problem framing was the course focus. The eventual design needed a feasible combination of camera capture and controlled mechanical motion.  
**Decision:** The project topic is documented later, on September 25; confirm my early input rather than assigning it retrospectively.  
**Blocker / open issue:** Initial research and decisions are not recorded individually.  
**Hours:** 3 h  

### Week 3 — Advisor and constraints

**Work / individual focus:** Advisor selection and design constraints were covered in class. Hardware availability and prototype feasibility became relevant to my later role.  
**Decision:** The team eventually worked with Dr. Bhide; the first logged meeting was October 15.  
**Blocker / open issue:** Confirm my own advisor-selection or constraints work.  
**Hours:** 3 h  

## Weeks 4–7

### Week 4 — User stories and use cases

**Work / individual focus:** The team defined user stories for a pharmacy counting workflow. The full tray must be visible to the camera for the counting use case.  
**Decision:** The design must support recapture or review instead of trusting unusable images.  
**Blocker / open issue:** My individual contributions to Assignment 4 need confirmation.  
**Hours:** 2 h  

### Week 5 — Project direction and user stories (September 22–28)

**Work / individual focus:** The September 22 meeting established weekly meetings and discussed user stories. The September 25 note records the proposal of controlled vibration.  
**Decision:** Keep camera angle and count configuration open during initial design exploration.  
**Blocker / open issue:** The best camera position and way to spread pills were not yet known.  
**Hours:** 3 h  

### Week 6 — Task lists and system structure (September 29–October 5)

**Work / individual focus:** The team divided the project into hardware and software tasks. D0 lists me as primary for camera, controller, vibration and inference.  
**Decision:** Separate camera capture, motor actuation and inference as logical components with defined interfaces.  
**Blocker / open issue:** Mechanical arrangement and device integration need to be worked out.  
**Hours:** 5 h  

### Week 7 — Division of work (October 6–12)

**Work / individual focus:** The team discussed task ownership and shared effort. The later plan assigns me T1–T5, including physical layout, camera adapter, coordinator contracts and datasets.  
**Decision:** Allow hardware and software planning to progress in parallel before integration.  
**Blocker / open issue:** The physical parts and model data are dependencies for later implementation.  
**Hours:** 4 h  

## Weeks 8–11

### Week 8 — Constraints and first advisor meeting (October 13–19)

**Work / individual focus:** The October 13 meeting discussed major constraints, and the October 15 advisor meeting reviewed feasibility.  
**Decision:** Use bounded vibration pulses and ensure the camera is stable before a new countable frame.  
**Blocker / open issue:** Motor behavior, lighting and camera mounting are not yet validated.  
**Hours:** 5 h  

### Week 9 — Presentation planning (October 20–26)

**Work / individual focus:** The team planned presentation slides to show how the stationary camera, lights, moving tray and control software connect.  
**Decision:** Explain the physical concept without claiming that the device has already been built.  
**Blocker / open issue:** Mount dimensions and the mechanical design remain open.  
**Hours:** 3 h  

### Week 10 — Slideshow and technical approach (October 27–November 2)

**Work / individual focus:** The team continued slideshow work, including the technical workflow and proposed model/data approach.  
**Decision:** Use a defined interface between the coordinator, capture adapter and inference; keep dataset preparation a separate task.  
**Blocker / open issue:** Dataset suitability and camera integration need investigation.  
**Hours:** 3 h  

### Week 11 — Presentation review and prototype resources (November 3–9)

**Work / individual focus:** The team reviewed slides and met the advisor on November 6. The advisor recommended the 1819 Innovation Hub for custom parts.  
**Decision:** Plan for 3D-printed camera mounts, tray supports or other structural pieces as required.  
**Blocker / open issue:** CAD dimensions, fabrication choices and component selection remain unresolved.  
**Hours:** 5 h  

## Weeks 12–14

### Week 12 — Design report organization (November 10–16)

**Work / individual focus:** The team organized the fall design reports and linked architectural interfaces to the implementation schedule.  
**Decision:** Keep the camera, motor controller and vibration assembly boundaries consistent with the coordinator contract.  
**Blocker / open issue:** Earlier diagrams and the final specification must be reconciled.  
**Hours:** 3 h  

### Week 13 — Requirements and scope (November 17–23)

**Work / individual focus:** The team reviewed the requirements and technical specification. The design was narrowed to the release-1 counting core.  
**Decision:** Use one fixed overhead camera, local inference and an independent controller as the baseline.  
**Blocker / open issue:** Camera selection, dataset licensing and the physical design still need confirmation.  
**Hours:** 4 h  

### Week 14 — Advisor feedback and final design (November 24–30; December 1 closeout)

**Work / individual focus:** The team presented to Dr. Bhide November 24. The November 27 design and test documents define motor and integration checks; the December 1 meeting addressed final documentation.  
**Decision:** Prioritize physical layout, capture adapter and coordinator interfaces for the spring handoff; use a confirmed drive-off signal before recapture.  
**Blocker / open issue:** Prototype fabrication, actuator cutoff testing and dataset preparation are still ahead.  
**Hours:** 6 h

## Total Hours

**Estimated total hours:** 51 h.

## Semester Summary

This semester, the PillVision design developed from a flexible camera concept into a planned prototype with a fixed overhead camera, lighting, a tray and bounded vibration. My assigned responsibilities cover physical layout, camera integration, controller interfaces and dataset preparation. The advisor’s recommendation to use campus fabrication resources gives the team a path toward custom mounts and supports. Next semester, my focus will be on moving the physical and software interface designs into an integrated prototype and checking that the camera and controller operate reliably.

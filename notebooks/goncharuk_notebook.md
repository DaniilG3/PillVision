# PillVision — Individual Design Notebook
**Student:** Daniil Goncharuk  
**Course:** CS 5001 — Senior Design I | Fall 2026  
**Team:** Daniil Goncharuk, Nekruz Ashrapov, Max Shapiro  
**Advisor:** Dr. Hrishikesh Vinayak Bhide

**Documented responsibilities:** D0: C2 Vision Coordinator, C6 Counting Tray, C7 Lighting Assembly. Implementation plan: T10–T15 (isolation, motor control, validation, integration and test documentation).

**Record note:** All weekly entries were reconstructed from the meeting notebook and project documents. Weekly hours are estimates pending individual confirmation; Weeks 1–4 lack dated personal records. December 1 is included in Week 14 as a closeout.

## Weeks 1–3

### Week 1 — Team formation

**Work / individual focus:** Team formation was the course focus. My individual roster/contract contributions are not recorded in the meeting log.  
**Decision:** The project ultimately had three CS students; confirm my part in establishing the team.  
**Blocker / open issue:** No dated early-week meeting or personal work record.  
**Hours:** 2 h  

### Week 2 — Problem framing

**Work / individual focus:** The course focused on selecting a meaningful problem. My proposal of camera-based pill counting is documented later, on September 25, not in this week.  
**Decision:** Explore pill-counting accuracy as a project direction; the final choice is recorded later.  
**Blocker / open issue:** The original early-week research and time spent are not documented.  
**Hours:** 3 h  

### Week 3 — Advisor and constraints

**Work / individual focus:** Advisor selection and design constraints were the course focus. For my eventual coordination role, feasibility and safety are especially relevant.  
**Decision:** Dr. Bhide was eventually selected as advisor; the first recorded meeting was October 15.  
**Blocker / open issue:** Early advisor outreach and individual decisions need confirmation.  
**Hours:** 2 h  

## Weeks 4–7

### Week 4 — User stories and use cases

**Work / individual focus:** The team user stories identify pharmacy technicians, managers and pharmacists. The counting workflow is relevant to my later C2 role.  
**Decision:** The initial use case includes manual review when the system cannot confirm a result.  
**Blocker / open issue:** My specific edits and early-week work are not recorded.  
**Hours:** 3 h  

### Week 5 — Project direction and user stories (September 22–28)

**Work / individual focus:** The team discussed user stories and agreed to meet Tuesdays at 3:30 PM. On September 25, I proposed the pill-counting system and chose the name PillVision.  
**Decision:** I suggested minimal controlled vibration for severe clustering, with vision handling remaining overlap; camera setup remained flexible.  
**Blocker / open issue:** Severe clusters can hide pills from the camera.  
**Hours:** 5 h  

### Week 6 — Task lists and system structure (September 29–October 5)

**Work / individual focus:** The team broke the system into software and hardware tasks. D0 identifies me as responsible for the Vision Coordinator, counting tray and lighting.  
**Decision:** C2 manages observations, acceptance and repeat captures, rather than relying directly on the model output.  
**Blocker / open issue:** Camera and tray dependencies must be resolved before integrated testing.  
**Hours:** 4 h  

### Week 7 — Division of work (October 6–12)

**Work / individual focus:** The team discussed distributing effort. Assignment 8 later assigns me T10–T15, including isolation, firmware and validation.  
**Decision:** Distinguish shared work and primary task ownership; keep testing and safety visible in the plan.  
**Blocker / open issue:** The implementation hours are estimates, not completed fall-semester hours.  
**Hours:** 3 h  

## Weeks 8–11

### Week 8 — Constraints and first advisor meeting (October 13–19)

**Work / individual focus:** The team discussed count accuracy, image quality and hardware limits. At the October 15 meeting we presented the idea to our advisor.  
**Decision:** D2 limits vibration to three pulses, requires settling and sends unresolved counts to review.  
**Blocker / open issue:** Effective vibration, stable images and model reliability still need validation.  
**Hours:** 4 h  

### Week 9 — Presentation planning (October 20–26)

**Work / individual focus:** The team organized presentation material explaining the physical architecture and capture-to-count workflow.  
**Decision:** Describe vibration as an aid to vision rather than the primary counting method.  
**Blocker / open issue:** The hardware/software interaction needs to be explained clearly to a nontechnical audience.  
**Hours:** 3 h  

### Week 10 — Slideshow and technical approach (October 27–November 2)

**Work / individual focus:** The team continued the slideshow. D1 describes C2 tracking observations, aggregating results and storing session data.  
**Decision:** Distinguish planned behavior from results; no count accuracy has been measured yet.  
**Blocker / open issue:** Confidence and observation acceptance thresholds still require evidence.  
**Hours:** 3 h  

### Week 11 — Presentation review and prototype resources (November 3–9)

**Work / individual focus:** The team reviewed slides and discussed fabrication with Dr. Bhide on November 6. The 1819 Innovation Hub was recommended.  
**Decision:** Plan to use campus 3D printing resources for prototype parts and keep the camera isolated from tray motion.  
**Blocker / open issue:** Dimensions and mount designs still need to be finalized.  
**Hours:** 4 h  

## Weeks 12–14

### Week 12 — Design report organization (November 10–16)

**Work / individual focus:** The team organized D0–D2 and the implementation plan for the fall design report.  
**Decision:** Keep component responsibilities, interfaces and test objectives consistent across documents.  
**Blocker / open issue:** Older design details need to agree with the later specification.  
**Hours:** 3 h  

### Week 13 — Requirements and scope (November 17–23)

**Work / individual focus:** The team reviewed the requirements and technical specification. The November 23 draft consolidated the earlier designs.  
**Decision:** Use stable requirement IDs and restrict release 1 to a feasible counting prototype.  
**Blocker / open issue:** Unresolved confidence and settling parameters will require testing.  
**Hours:** 5 h  

### Week 14 — Advisor feedback and final design (November 24–30; December 1 closeout)

**Work / individual focus:** The team presented to our advisor November 24. The November 27 baseline and test plan define the next build phase; December 1 covered final documentation.  
**Decision:** Plan the 100-layout accuracy test and failure-path checks; keep review/error distinct from an accepted count.  
**Blocker / open issue:** Counting accuracy, motor safety and integrated behavior remain untested.  
**Hours:** 6 h

## Total Hours

**Estimated total hours:** 50 h.

## Semester Summary

This semester, the design of PillVision developed from my original pill-counting proposal into a system that combines computer vision with controlled vibration. The project clarified how the Vision Coordinator, tray, lighting and safety checks need to work together. My planned implementation responsibilities include camera and tray isolation, bounded motor control, accuracy testing and integration. Next semester, the priority is to build the prototype, measure counting accuracy and validate the safety and manual-review behavior before accepting uncertain results.

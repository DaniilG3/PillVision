# PillVision — Individual Design Notebook

**Course:** CS 5001 — Senior Design I  
**Semester:** Fall 2026  
**Student:** Daniil Goncharuk  
**Team members:** Daniil Goncharuk, Nekruz Ashrapov, Max Shapiro

## Week 5 — September 22–28

**Team meeting: September 22, 2026 — 3:30 PM**

**Topic: User stories and design diagrams**

This was our first official team meeting. We started discussing the project and how we would organize our work throughout the semester. We agreed to meet every Tuesday at 3:30 PM to discuss the assignments, share our progress, and make decisions together.

The focus of the user stories was to understand who would use the system and what they would need from it. Our project documentation identifies pharmacy technicians as the primary users, pharmacy managers as secondary users, and pharmacists responsible for controlled-substance records as another stakeholder. The main goal is to make pill counting more efficient and reduce unnecessary manual recounting. We also needed to consider what should happen when the system is not confident about a count.

**September 25 — Project idea and direction**

I proposed a computer vision-based pill-counting system. One of the main problems I wanted to address was counting pills that touch or overlap. At first, I considered using only computer vision without any mechanical separation. However, when pills are poured onto a tray, they can form large clusters, making some pills difficult or impossible to see from a camera.

I suggested adding a small amount of controlled vibration to help spread the pills when necessary. The computer vision model would still be responsible for counting them and handling the remaining overlap. We kept the camera setup flexible at this stage because we did not yet know which arrangement would give us the best results. I also chose the name PillVision for our project.

## Week 6 — September 29–October 5

**Team meeting: September 29, 2026 — 3:30 PM**

**Topic: Task lists**

We focused on breaking the project into smaller tasks so that each part could be assigned and developed separately. PillVision requires both software and hardware, so the work needed to cover computer vision, the counting workflow, the user interface, camera integration, lighting, the tray, and the vibration mechanism.

The high-level design (D0) organizes these responsibilities into eight components and thirteen interfaces. My assigned component in that design is C2, the Vision Coordinator. It connects the camera, inference model, hardware controller, and user interface. It is responsible for managing observations, deciding whether to accept a result, and requesting another capture when needed.

The task list needed to reflect how these parts depend on each other. For example, the camera and counting tray need to be designed before the complete image-capture workflow can be tested. Model development and hardware development can progress separately before system integration.

## Week 7 — October 6–12

**Team meeting: October 6, 2026 — 3:30 PM**

**Topic: Effort matrix**

We discussed how to divide the workload between the three of us. The effort matrix helps us identify who is responsible for each task and where other team members will need to assist. Since some tasks are connected, assigning a primary owner does not mean that the person has to work on that component entirely alone.

Our eventual project plan includes fifteen tasks covering hardware design, software development, model training, testing, and documentation. My planned tasks (T10–T15) include designing the camera-to-tray isolation arrangement, validating counting accuracy, developing bounded motor control and actuator mounting, testing error handling, testing the complete system, and documenting the final test results.

Another consideration was how much work could be done during the design semester versus what would need to be implemented next semester. The main goal at this stage was to have a clear division of responsibilities and understand the dependencies between our tasks.

## Week 8 — October 13–19

**Team meeting: October 13, 2026 — 3:30 PM**

**Topic: Major project constraints**

We focused on the limitations and challenges that could affect the design of PillVision. Some of the most important ones are counting accuracy, image quality, hardware cost, available equipment, and the amount of time we have to develop the prototype.

Touching and overlapping pills remain a major technical challenge. We need to determine when the pills are too clustered for a reliable count and when vibration would be useful. Lighting and camera stability are also important because blurry images or shadows can make detection more difficult.

Our detailed design documents address these issues through a separate clutter classifier and segmentation model, image-quality checks, and rules for handling uncertain results. The D2 design also limits vibration attempts to three per session and requires the tray to settle before another countable image is captured. If the system cannot produce a reliable result, it should request manual review rather than display an unsupported count.

### Faculty advisor meeting — October 15, 2026

This was our first meeting with our faculty advisor. We introduced ourselves and explained the project, why we chose it, and what we had completed so far. We wanted to make sure that we were moving in the right direction and that our planned approach was reasonable for Senior Design.

We explained the idea behind combining computer vision with controlled vibration and gave an overview of our progress. Our advisor said that everything was looking good so far and encouraged us to continue working. He also told us to keep reaching out whenever we had questions or needed help with the project.

The meeting gave us more confidence in the direction of the project. We could continue developing the design while using future advisor meetings to discuss any technical problems or decisions we were unsure about.

## Week 9 — October 20–26

**Team meeting: October 20, 2026 — 3:30 PM**

**Topic: Slide presentations**

We focused on organizing the information we had developed so far into presentation slides. The presentation needed to explain the problem, our proposed solution, and the design of the system in a way that someone unfamiliar with the project could understand.

The high-level architecture and physical design are important parts of the presentation. They show how the camera, lighting, tray, vibration mechanism, controller, and software work together. The counting workflow can be explained by showing how the system captures an image, checks its quality, detects clustering, and either estimates a count or requests another observation.

We also needed to communicate why we selected this approach instead of relying only on mechanical separation or a camera. Controlled vibration is intended to assist computer vision when severe clustering occurs, not to replace it.

## Week 10 — October 27–November 2

**Team meeting: October 27, 2026 — 3:30 PM**

**Topic: Final slideshow**

We continued working on the presentation and organizing the main design information. The slides needed to connect our project goal with the actual system design, rather than presenting each assignment as a separate topic.

The presentation material needed to explain the technical approach without including unnecessary implementation details. Our D1 design proposes YOLO11n-cls for identifying whether pills are cluttered and YOLO11n-seg for estimating the number of individual pills. It also describes how the Vision Coordinator would manage multiple observations and how MongoDB would store session information.

Another important part of the slideshow was communicating what we planned to complete next semester. We were still in the design phase, so the presentation needed to distinguish proposed functionality from a working and tested prototype.

## Week 11 — November 3–9

**Team meeting: November 3, 2026 — 3:30 PM**

**Topic: Peer review of presentations**

Our focus was reviewing the presentation and identifying areas where the explanation could be clearer. The main challenge was communicating both the software and hardware parts of the project without making the presentation too complicated.

The presentation needed to make it clear how PillVision handles clustered pills, why vibration is used only when needed, and what the system does if a reliable count cannot be obtained. The diagrams and planned implementation also needed to be consistent with the project description.

We had questions about the physical prototype and how we would manufacture some of the custom parts. These were important issues to bring to our next meeting with the advisor.

### Faculty advisor meeting — November 6, 2026

During our second meeting with the advisor, we gave him an update on the work we had completed since our first meeting and shared our latest progress. We discussed the physical prototype and how we could turn the current design into an actual device.

One of our main questions was where we could manufacture the custom parts for the prototype. We knew that some components would need to be 3D printed, but we were not sure where we could access the necessary equipment. Our advisor recommended the University of Cincinnati's 1819 Innovation Hub and told us about the 3D printing resources available there.

We decided to plan on using the 1819 Hub for printing our prototype parts. Possible parts include the camera mount, tray supports, and other structural components, depending on the final design. Before printing, we will need to determine the dimensions of the parts and prepare the 3D models.

This meeting helped us understand how we could move from the design diagrams to building the physical prototype next semester.

## Week 12 — November 10–16

**Team meeting: November 10, 2026 — 3:30 PM**

**Topic: Final fall design reports**

The focus was organizing the design work completed throughout the semester into the final reports. The reports need to connect our original problem statement, user stories, architecture, detailed design, and implementation plan.

The high-level design describes the eight main system components and their connections. The detailed designs explain the data model, computer vision algorithms, interfaces, and error-handling behavior. These documents need to be consistent so that the team can use them during implementation next semester.

The project plan also includes milestones and an effort matrix. Together with the design reports, these establish what needs to be built, who will be responsible for it, and how we plan to evaluate the results.

## Week 13 — November 17–23

**Team meeting: November 17, 2026 — 3:30 PM**

**Topic: Project progress and remaining design documentation**

We continued reviewing the remaining work for the semester, including the requirements and technical specification. We needed to make sure that the proposed features and technical choices were consistent with the earlier design documents.

The requirements document explains what the system must do, while the technical specification describes how the system is planned to work. An important consideration was separating essential counting functionality from features that could be added later. This keeps the prototype realistic for the time we have available.

By November 23, the requirements document had a consolidated draft that brought together our earlier user stories, D0, D1, D2, and the project plan. The requirements were organized using stable identifiers and measurable conditions so they could be connected to the design and future testing.

## Week 14 — November 24–30

**Team meeting: November 24, 2026 — 3:30 PM**

**Topic: Presentation and end-of-semester progress**

Our focus was the final presentation material and the work remaining before the end of the semester. We needed to make sure the slides represented the current design and explained our plans for the prototype next semester.

### Faculty advisor meeting — November 24, 2026

During our third meeting with the advisor, we presented our final presentation and gave an overview of what we had completed throughout the semester. We explained the project goal, our design approach, and the planned implementation.

Our advisor gave us feedback about what could be improved in the presentation and what we should keep in mind when presenting the project. We also discussed how the project was progressing overall, what we expected to complete by the end of the semester, and the final reports that needed to be prepared.

The meeting helped us identify the remaining work before finishing Senior Design I. We needed to make sure that the presentation and documentation clearly described what had been designed and what would still need to be implemented and tested during Senior Design II.

### November 27 — Requirements, technical specification, and test plan

The updated requirements and technical specification establish a release-1 prototype with one fixed overhead camera, local computer vision processing, an ESP32 hardware controller, and controlled vibration. Features such as barcode scanning, employee login, and pharmacy management system integration are outside the scope of the first prototype.

The test and validation plan defines how we intend to evaluate the system next semester. It includes image quality, counting accuracy, vibration limits, motor safety, error handling, reliability, and usability. One planned accuracy test uses 100 manually counted tray layouts, with a target of at least 80 accepted counts and at least 90% exact matches among accepted counts. These are planned targets, not measured results.

My responsibilities in the plan include reviewing the test coverage with the team and carrying out several of the accuracy, safety, and failure-path tests next semester.

## Week 15 — December 1–2

**Team meeting: December 1, 2026 — 3:30 PM**

**Topic: Final documentation and presentation preparation**

The remaining focus for the semester is organizing the final design documentation and preparing for the course presentation. The documentation needs to describe the current design, responsibilities, limitations, and implementation plan clearly enough for us to use it when we start building the prototype.

Some of the important points to carry forward are the need to test the counting model on different pill arrangements, ensure the vibration mechanism operates safely, and avoid presenting an uncertain count as a reliable result. PillVision is a student prototype, so we also need to be clear about its limitations.

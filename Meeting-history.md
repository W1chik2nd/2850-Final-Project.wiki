# Meeting 1: Project Kick-off & Infrastructure Setup
**​Date**: 17/02/2026  
**Time**: 14:00 - 15:00  
**Location**: Laidlaw Library  
**Attendees**: Abdelrahman, Mohamed, Weize, Peijun  
**Meeting outcomes**:  

**1. Core Strategy & Foundations**
We met to establish our working practices and agree on the technical foundation for the Flight Booking System.

**Git Workflow Strategy:**

* Agreed to use a Feature Branching strategy.

* Decision: Direct pushes to the main branch are disabled to prevent breaking changes. All code must pass a Pull Request review before merging.

**Quality Assurance & Tooling:**

* We will enforce Kotlin Coding Conventions using Detekt/KLint.


* Decision: All Pull Requests must pass the Linter check to ensure code consistency across the team.


**Extension Feature Selection:**

* Reviewed options for the "High-Quality Additional Feature".

* Decision: We will implement the Visual Map with Stopovers. This will allow users to visualize multi-leg journeys and meets the requirement for a complex, integrated extension.



**2. Requirements Engineering**

We focused on defining our users to guide development and testing.

**Personas Defined:**

Created 4 distinct personas to cover all system aspects (Booking, Management, User Interaction):

Sam (Student): Focus on budget, mobile responsiveness, and sharing.

Amir (Business Traveller): Focus on comfort, efficiency and speed.

Alex (Staff/admin user): Focus on the management dashboard and the admin side.

Margaret (Accessibility User): Focus on high contrast and screen reader compatibility (meeting WCAG standards).

**User Stories:**

Drafted an initial backlog of 12 Job Stories covering the core search, booking flow, visual map, and admin management.

These stories have been prioritized to guide our first sprint.

**3. Action Items**

* Set up the repo and turn on branch protection rules.
* Set up the wiki and upload the personas and user stories to it.
* Create the kanban board and upload the user stories on the backlog.

**4. Next meeting**
* Discuss wireframes and start sketching them.

* Planning ahead: Discuss sprint goal so we can start working on it next time we meet.


---

# Meeting 2: Persona & Sprint Planning Review + Initial Database Design  
**Date**: 20/02/2026  
**Time**: 14:00 - 15:00  
**Location**: Laidlaw Library  
**Attendees**: Abdelrahman, Mohamed, Weize, Peijun  

**Meeting outcomes:**  
**1. Review & Finalisation of Requirements**  
We reviewed our previously defined personas and job stories to ensure they accurately represent our target users and cover the system’s core functionality.

**Personas Review:**  
Revisited the 4 personas and refined details to better align with project scope and testing goals.  
Confirmed they collectively cover booking needs, admin workflows, usability, and accessibility expectations.

**Job Stories Review:**  
Walked through the job story backlog and made final wording and scope adjustments.  
Ensured stories are clear, testable, and suitable for sprint planning.


**2. Sprint Goals & Interface Wireframing**  
We moved from requirements into sprint planning by mapping user stories into sprint goals and creating initial UI wireframes for the first development targets.

**Sprint Goal & Wireframing (Owner: Abdelrahman & Mohamed):**  
- Selected **2 sprint goals** to focus on first, based on user story priorities.  
- Produced **2 corresponding interface wireframes** (one per sprint goal) to guide early implementation and ensure the UI matches the intended user flow.


**3. Initial Database Diagram Setup**  
We started turning user stories into a data model by creating the first version of the system database diagram.

**Database Diagram (Owner: Weize & Peijun):**  
- Used **dbdiagram.io** to design the initial database diagram for the Flight Booking System.  
- Produced a first draft that supports the core booking flow and can be extended later as features grow.  
- Kept the diagram flexible for future expansion (e.g., stopovers/visual map integration, admin management features).


**Action Items**  
- Abdelrahman & Mohamed: Finalise the 2 sprint goals and clean up the 2 interface wireframes.  
- Weize & Peijun: Refine the first database diagram draft and prepare it for future extensions.  
- All members: Update the documentation so the final personas, job stories, sprint goals, and outputs are reflected in the wiki/board.


**Next Meeting**  
 
- Review the current project setup and confirm that sprint goals, wireframes, and the database diagram are ready to support implementation.  
- Agree on task allocation and workflow for the sprint.  
- Start coding after the meeting: create initial tickets, assign responsibilities, and begin implementation immediately after the session ends.  

---

# Meeting 3: Sprint 1 Planning & Role Allocation
**Date**: 20/23/2026  
**Time**: 14:00 - 15:00    
**Location**: EBL  
**Attendees**: Abdelrahman, Mohamed, Weize, Peijun  

**Objective**
The goal of this meeting was to split roles for Sprint 1 and ensure the repository is ready for everyone to start contributing.

**Role Allocation**
We have assigned the following roles for Sprint 1:


Abdelrahman (Backend): 
* Set up the Ktor framework
* Manage repository structure and Ktlint formatting.

Mohamed (Frontend - HTML/CSS):

* Code the two wireframes/pages for the flight search interface.
* Implement basic Pebble templates (.peb) for the home page.

Weize (Database & SQL):

* Design the initial flight database schema.
* Draft SQL DSL for basic flight insertion and search.

Peijun (Login System):

* Research Ktor's Authentication and Sessions plugins.
* Implement a simple login form using Password4j for secure hashing.

**Next Steps:**

* In-Person Product Owner Meeting: We will meet with the product owner to show our initial search prototype.

* Refinement: Implement the feedback we recieve from the product owner.

***


# Product Owner Check-in
**Date:** Thursday, 26th February

**Time:** 1:00 PM - 1:30 PM

**Location:** Bragg 2.23

**Attendees:** Abdelrahman, Mohammed, Weize, Peijun, Product Owner

**Purpose of the Meeting:**
We scheduled this meeting with the Product Owner to review our plans for the flight booking system and make sure we actually understood the requirements. We wanted to ask questions and clear up any misconceptions before we get too deep into coding and building the database.

**What We Discussed:**

* Reviewing the Sprint Goal: We showed them our Sprint 1 goal (building a responsive system for logging in, searching, and sharing flights). They confirmed we are on the right track and that the scope is good for this sprint.

* Clearing up Misconceptions: We asked specific questions to clarify some of the confusing parts of the assignment. For example, we got a better idea of exactly how the "sharing" feature should work and what the acceptance criteria should actually look like.

* Workflow Update: We briefly let them know we sorted out our technical setup, including fixing our JDK 25 issues and getting our GitHub branches and CI workflow ready to go.

**Next Steps / Action Items:**

* Expand Personas and Stories: We need to create more detailed user personas and additional user stories to make sure we’re covering all the different types of people who might use the system.

* Adopt a Design-Based Strategy: Even though we’re on the right track, we’re going to focus more on the design side first. This will help us make sure the whole team is on the same page and agrees on how the app should look and work before we get too deep into the code.

* Finish our Sprint 1 goal: Still our sprint goal is not yet complete, we aim to finish it off soon.

***
# Meeting 4: Sprint 2 Planning & Role Allocation
**​Date**: 05/03/2026  
**Time**: 16:00 - 17:00  
**Location**: Bragg
**Attendees**: Abdelrahman, Weize, Peijun  

**Meeting outcomes**:

**1. Sprint 2 Goal Definition**
We met to officially close out Sprint 1 and define the exact scope and deliverables for Sprint 2.

**Agreed Sprint 2 Goal:** Develop the core booking flow. A user must be able to select a flight, pick a specific seat from a visual map, finalize the booking, earn loyalty points, and receive confirmation of their booking.

**2. Role Assignments & Task Delegation**
To ensure efficient parallel development and CI/CD, we broke down the Sprint 2 goal and assigned roles to each person.

Abdelrahman: [Loyalty Points/Page Integration. Responsible for calculating the loyalty points earned per flight, writing the automated tests for the booking flow, and ensuring the confirmation page meets accessibility standards.] 

Weize: [Responsible for setting up the Bookings table, updating Tables.kt, and creating the FlightService logic for generating confirmation codes.]

Peijun: [ Responsible for designing the interactive Seat Map in a new checkout.peb file and handling the form submission logic.]

**3. Action Items**
* Close out all remaining Sprint 1 tickets on the Kanban board.
* Work on our assigned roles/tasks.


**4. Next meeting**
* Review the initial seat map wireframes and verify the backend database can store a booking.
* Planning ahead: Discuss how to implement race conditions, such as two users trying to book the same seat at the same time.

***
# Meeting 5: Sprint 3 Planning & Role Allocation
**​Date**: 08/03/2026  
**Time**: 15:00 - 16:00  
**Location**: Online (Teams)
**Attendees**: Abdelrahman, Weize, Peijun, Mohamed 

**Meeting outcomes**:

**1. Review Sprint 2 completion**

We met to officially review Sprint 2 and count it as done.

**2. Define Sprint 3 Goal**

Sprint 3 Goal: Develop a Manage Booking portal where passengers can self-manage their flights, and airline staff (Admins) can search and modify any booking to provide customer support.

**3. Assign roles and technical tasks.**

Each member got assigned a specific role/task to work on.

**4. Action Items**
* Close out all remaining Sprint 2 tickets on the Kanban board.
* Work on our assigned roles and have it done by the easter break.

**5. Next meeting**
* Review our progress on the sprint goal and discuss what we have done so far, a routine check-in basically.

***
# Meeting 6: Sprint 4 Planning & Role Allocation
**​Date**: 27/04/2026  
**Time**: 13:00 - 14:00  
**Location**: Online (Teams)
**Attendees**: Abdelrahman, Weize, Peijun, Mohamed 

**Meeting outcomes**:

**1. Review Sprint 3 completion**

We met to officially review Sprint 3 and count it as done.

**2. Define Sprint 4 Goal**

Sprint 4 Goal: Stabilise and polish the full system so it is ready for demo and presentation - fixing any bugs and making sure every documented feature works perfectly.

**3. Assign roles and technical tasks.**

Each member got assigned a specific role/task to work on to finish sprint 4 by the end of the week.

**4. Poster Discussion.**

We talked through what needs to go on the poster and who's responsible for putting it together.

**5. Final reflection and presentation discussion**

We briefly discussed what's after the poster and code submission.


**6. Action Items**
* Close out all remaining Sprint 3 tickets on the Kanban board.
* Work on our assigned roles and have it done by end of the week.

**7. Next meeting**
* Final review session before submission — check the main branch runs cleanly, everyone's happy with the poster, and we've practiced the demo at least once.


***
# Product Owner Check-in
**Date:** 01/05/2026

**Time:** 10:30 AM - 11:10 AM

**Location:** Bragg 2.23

**Attendees:** Abdelrahman, Peijun, and Product Owner

**Purpose of the Meeting:**
We scheduled this meeting with the Product Owner to review our final system and recieve feedback/suggestions on any final improvements before submitting.

**What We Discussed:**

* Improvements: We recieved a couple small suggestions on what to change to improve the website.

* System Feedback: Overall, we recieved positive feedback on our system.

* Demo Advice: Product Owner gave us some advice/tips on what to do during the demo.

**Next Steps / Action Items:**

* Implement Suggestions: We need to implement the suggestions that we recieved from the Product Owner.

* Discuss Demo Strategy: Discuss and prepare for the demo, as well creating a poster.

***
# Meeting 7: Poster & Demo Role Split Discussion
**​Date**: 05/05/2026  
**Time**: 15:00 - 16:00  
**Location**: Bragg 
**Attendees**: Abdelrahman, Weize, and Peijun 

**Meeting outcomes**:

**1. Poster Discussion**

We went through what should actually be on the poster. The main decision was to keep it focused and brief, don't try to include in every feature, just make the most important stuff show clearly.

**2. Demo Role Split**

We agreed on who's presenting which part of the demo on the 11th and briefly discussed/created a script.

**3. Assign roles and technical tasks.**

Each member got assigned a specific role/task to work on to finish sprint 4 by the end of the week.

**4. Poster Discussion.**

We talked through what needs to go on the poster and who's responsible for putting it together.


**5. Action Items**
* Finalize poster 
* Meet again to have a mock run of the demo

**6. Next meeting**
* Full mock demo run
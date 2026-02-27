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


# Meeting History: Product Owner Check-in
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
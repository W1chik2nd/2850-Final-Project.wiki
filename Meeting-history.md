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

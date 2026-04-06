# Milestone 3 – Developer Wiki (akif5298)

## Work Completed

### Implement Professor Dashboard UI
* Built the main dashboard interface for professors, consolidating the slot creation and appointment detail views into a cohesive professor-facing workflow. The dashboard provides a central entry point for instructors to manage their availability and review scheduled appointments.

### Front-End Workflow Integration & UI Consistency
* Connected the individual UI components (slot creation, appointment detail, dashboard) into a unified front-end flow, ensuring consistent styling, navigation, and component behaviour across the professor-facing interface. Currently under code review.

### Final Kanban Board Cleanup
* Reorganized and cleaned up the GitHub Projects Kanban board to accurately reflect the current state of all issues, ensuring statuses, assignees, and labels are up to date for the team going into the final milestone.

## Decisions Made

### Unified Dashboard as Entry Point
* The professor dashboard was designated as the primary entry point for the professor workflow rather than routing directly to individual views. This keeps navigation predictable and allows future features to be added to the dashboard without restructuring routes.

### Form Validation Strategy
* Front-end form validation was scoped to be handled client-side first, providing immediate user feedback independent of backend responses. This ensures a usable experience even while CRUD operations are still being finalized.

## Blockers and Resolutions

### Blocker: CRUD Operations Not Yet Fully Integrated
* Implementing full Create/Read/Update/Delete functionality for appointment data (#25) required coordination with backend endpoints that were not yet stable at the start of the milestone.

**Resolution:**
* Development proceeded against an agreed-upon API contract using mock responses, allowing front-end integration work to continue in parallel with backend development.

### Blocker: UI Inconsistencies Across Components
* As individual components were built separately across milestones, visual and behavioural inconsistencies emerged when they were composed together into the full workflow.

**Resolution:**
* A dedicated integration task (#22) was created and is currently in review to address styling alignment, shared component props, and navigation consistency across the entire professor-facing interface.

### Blocker: Form Validation Scope Creep
* Determining which fields required validation and what the error states should look like introduced delays, as requirements were not fully defined before implementation began.

**Resolution:**
* Validation was implemented for confirmed required fields first, with the component structured to allow additional rules to be added as requirements are finalized before the final milestone.
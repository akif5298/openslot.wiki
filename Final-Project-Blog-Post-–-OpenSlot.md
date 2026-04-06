## Summary of Progress

Over the course of this term, our team designed and developed **OpenSlot**, a full-stack office-hours appointment booking system that enables students to book time slots with professors through a structured and user-friendly workflow.

The project progressed across three milestones, moving from planning to implementation to full integration:

### Milestone 01 – Planning & Design
We established a clear and feasible project direction by selecting OpenSlot as our concept. The team defined the application scope, focusing on core appointment booking functionality while intentionally excluding features such as notifications and payments to maintain a realistic workload.

We developed:
- User stories with acceptance criteria
- Wireframes for key workflows
- Initial data planning (entities and relationships)
- GitHub repository, Kanban board, and activity blog

This milestone ensured the project had a strong foundation and clear direction.

### Milestone 02 – Front-End & Database Design
We transitioned into development by implementing core system components:

- **Front-end**: student booking interface, slot rendering, professor slot creation form, and appointment detail view
- **Back-end**: server setup with routes and controllers (initially using stubbed responses)
- **Database**: relational schema design and SQL table definitions

A key strategy was using **mock data and stubbed APIs**, allowing front-end and back-end development to proceed in parallel without blocking progress.

### Milestone 03 – Full Integration & Testing
In the final milestone, we integrated all system components into a working full-stack application:

- Connected front-end workflows to backend APIs
- Implemented database-backed CRUD operations (create, read, update, delete)
- Completed end-to-end booking workflow (student → slot selection → booking → professor view)
- Added client-side and server-side validation
- Conducted manual end-to-end testing to identify and resolve integration issues

At this stage, the application became fully functional and demonstrated complete data flow across all layers.

---

## Major Decisions

Several key decisions shaped the success of the project:

- **Scoped Simplicity**  
  Limiting features early (e.g., excluding notifications and payments) ensured we could fully complete a high-quality core system.

- **Mock-First Development**  
  Using mock data and stubbed API responses allowed parallel development and reduced bottlenecks between front-end and back-end work.

- **Schema-First Backend Approach**  
  Finalizing the database schema before connecting backend routes prevented rework and ensured consistent data handling.

- **Unified Dashboard Design**  
  The professor dashboard was selected as the central entry point, improving usability and future scalability.

- **Validation Strategy**  
  Implementing both client-side and server-side validation improved user experience while maintaining data integrity.

- **Manual End-to-End Testing**  
  Due to time constraints, manual testing was prioritized to validate the complete workflow and identify integration issues efficiently.

---

## Contribution Evidence

Team contributions are supported by Kanban task ownership, and activity blog documentation.

### Akif Rahman
- Developed the **professor-facing interface**, including:
  - Dashboard (central workflow entry point)
  - Slot creation form
  - Appointment detail view
- Integrated front-end components into a consistent workflow
- Maintained GitHub Project Kanban (task tracking, cleanup, status updates)
- Initialized and contributed to the activity blog/wiki
- Contributed to early data planning

### Dharmik Patel
- Designed the **relational database schema** and ER diagram
- Implemented backend architecture (routes and controllers)
- Connected API endpoints to database queries
- Developed update and cancellation functionality for appointments
- Conducted end-to-end testing and identified integration gaps
- Created system architecture documentation

### Benjamin Okojie
- Developed the **student booking workflow**, including:
  - Slot selection interaction
  - Schedule rendering
  - Booking interface
- Implemented navigation across student screens
- Integrated front-end booking flow with backend APIs
- Conducted UI testing and consistency reviews
- Implemented server-side validation for booking inputs
- Prepared deployment instructions in README

---

## Conclusion

The OpenSlot project demonstrates a complete full-stack development cycle, from initial planning to final integration. The application successfully supports an end-to-end booking workflow with database-backed CRUD operations, validation, and a consistent user interface.

Through effective collaboration, structured project management, and iterative development, the team delivered a functional and well-designed system within the given constraints. This project highlights both technical proficiency and the ability to apply software engineering practices in a team environment.
# Work Completed

- Set up backend project skeleton

- Initialized backend project with runnable server entry point.

- Created the foundation folder structure for routes/controllers to support future expansion.

- Implement Initial API Routes / Controllers (Stubs)

- Added initial routes/controllers for core resources (appointments/availability/professors as applicable).

- Stub endpoints return placeholder responses to support early front-end integration.

## Decisions Made

- Backend structure

- Adopted a clear separation of concerns (routes → controllers) to keep the project organized and make integration/testing easier later.

- Stub endpoints for Milestone 02

- Decided to ship endpoints as stubs for Milestone 02 to demonstrate server-side foundation while full DB integration is implemented next.

## Blockers & Resolutions

- Blocker: Database schema is still being finalized, so real queries are not ready.

- Resolution: Implemented stubbed controllers returning predictable mock JSON structures to unblock front-end development.

- Blocker: Aligning endpoint naming with front-end expectations.

- Resolution: Standardized route naming early and documented expected request/response shapes in comments for consistency.
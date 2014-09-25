# Ticket Lifecycle

1. Tickets that are being worked on are created/moved to the "Up Next" sprint, labelled `bug` or `enhancement` as appropriate. Assigned to the person who's working on them.

2. When they are completed, they are labelled `fixed` and assigned to someone to test in development (usually the creator).

3. When tested, they are marked `confirmed` and unassigned.

4. When we stage in preparation for a release, we mark tickets `staged` and move them to the "Current Release" milestone. Tickets should be reassigned for QA (ideally to different people to the first two stages).

5. When tickets have been QA-ed on staging, they are marked `accepted` and unassigned.

6. When deployed to production, all `accepted` tickets are closed.

If a ticket fails testing at any point (including after deployment to production), it's re-opened, re-assigned, all `fixed`/`confirmed`/`accepted` labels are cleared, and moved back to the "Up Next" milestone.
# Contributing

Thanks for considering a contribution to College Event Management.

## Run locally
Clone the repository and open `index.html` in a modern browser. No package installation or server is required for the current demo.

## Areas for contribution
- Event discovery, search and category filtering
- Registration validation and capacity handling
- Participant and registration exports
- Date handling and event calendar usability
- Responsive event cards and accessible dialogs

## Manual test checklist
- Create an event with a valid date, venue and capacity.
- Edit the event and verify its details are updated.
- Register a participant with a valid email address.
- Try registering the same email twice for one event.
- Fill an event to capacity and verify further registration is blocked.
- Search and filter the event list.
- Delete an event and verify its registrations are removed.
- Export registrations and inspect the CSV.

## Pull requests
Explain the problem and proposed change, list the checks you performed, and attach screenshots for interface changes. Keep changes small and focused.

## Project limitations
This is a front-end prototype using browser localStorage. It does not provide authentication, centralized data storage, or production-grade personal-data protection.

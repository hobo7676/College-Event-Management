# Event capacity policy

## Capacity rules
- Capacity must be a positive whole number.
- Current registrations must never exceed capacity.
- A full event must reject additional registrations.
- Capacity reductions must not be accepted when they would put the event over capacity.

## Availability calculation
Available seats = capacity minus registered attendees.

## Boundary tests
- Capacity one with zero registrations.
- Capacity one with one registration.
- Capacity ten with nine registrations.
- Capacity ten with ten registrations.
- Attempt to lower capacity while registrations exist.

Keep the attendee collection as the source of truth for registration counts where possible.

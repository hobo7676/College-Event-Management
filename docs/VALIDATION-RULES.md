# Event validation rules

## Event details
- Event title must contain non-whitespace text.
- Event date must be valid.
- Capacity must be a positive whole number.
- Registered attendee count must not exceed capacity.
- Required organizer and event details must be present.

## Registration behaviour
1. Prevent registration when an event is full.
2. Avoid duplicate registrations where attendee identity is available.
3. Keep attendee counts in sync after registration changes.
4. Reject capacity changes below the current attendee count.
5. Give clear feedback when an action cannot be completed.

## Regression checks
- Valid events can be created and edited.
- Invalid dates and capacities are rejected.
- Full events cannot accept additional registrations.
- Deleting an event removes it from the visible list.
- Event data persists after refreshing the page.

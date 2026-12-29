# Event management edge cases

- Event title contains only spaces.
- Event date is invalid or in the past.
- Capacity is zero, negative, or fractional.
- Event is already full.
- Only one seat remains.
- Organizer lowers capacity below current registrations.
- User attempts duplicate registration.
- Event is deleted while a detail view is open.
- Stored event data is malformed.

Verify that attendee counts and capacity remain consistent in every scenario.

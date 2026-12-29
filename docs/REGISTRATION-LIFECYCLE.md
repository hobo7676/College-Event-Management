# Registration lifecycle

## Registration flow
1. Identify the target event.
2. Confirm that the event exists.
3. Check whether capacity remains.
4. Validate attendee details.
5. Prevent duplicate registration when a stable attendee identity is available.
6. Save the attendee record and refresh the displayed count.

## Cancellation and edits
If cancellation is supported, remove the matching attendee record and recalculate availability. If event capacity changes, reject a value below the current registration count.

## Boundary cases
- Event has no remaining seats.
- Event has exactly one remaining seat.
- Two registration attempts occur close together.
- An event is edited after attendees have registered.
- An event is deleted while its detail view is open.

## Consistency rule
The number of registered attendees must never exceed the event capacity.

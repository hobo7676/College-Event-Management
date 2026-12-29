College Event Management — QA Test Plan

## Event lifecycle
- Create an event with a valid title, category, date, venue, and positive whole-number capacity.
- Try a zero, negative, decimal, and blank capacity; verify invalid values are rejected.
- Edit an event and verify its existing attendee list is preserved.
- Attempt to reduce capacity below the current registration count; verify the change is rejected.
- Delete an event and verify it disappears from the event list.

## Registration
- Register with a valid name and email; verify the attendee count increases.
- Register the same email twice for one event; verify the duplicate is rejected.
- Fill an event to capacity and verify further registration is disabled/rejected.
- Register the same email for a different event and verify the second event can accept it.

## Discovery and date handling
- Search by event title, venue, and category.
- Combine text search, category filter, and upcoming-only filter.
- Verify upcoming-only uses the device's local calendar date.
- Verify past events remain visible when upcoming-only is disabled.

## Export and persistence
- Refresh and verify events and registrations persist.
- Export registrations and verify each attendee is associated with the correct event.
- Test names and venues containing commas, quotes, and Unicode characters.
- Verify an empty registration set exports the header row.

## Environment
Run in a modern browser with JavaScript and localStorage enabled. These browser-only records are local to the current browser profile.
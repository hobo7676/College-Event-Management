# Event CSV export format

## Expected fields
The export should represent the event identifier, title, date, capacity, and attendee information supported by the application.

## Formatting guidance
- Include a header row.
- Quote values containing commas, quotes, or line breaks.
- Escape embedded quotes by doubling them.
- Keep dates consistent and understandable.
- Avoid exporting internal implementation details that organizers do not need.
- Neutralize spreadsheet formula-like text before export.

## Verification
Export an event with punctuation in its title and multiple attendees. Check that the CSV opens with correctly aligned columns and that attendee totals match the interface.

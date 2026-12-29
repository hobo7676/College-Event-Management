# Event data dictionary

| Field | Meaning | Validation guidance |
|---|---|---|
| id | Internal event identifier | Stable and unique |
| title | Event name | Non-empty after trimming |
| date | Event date | Valid date |
| capacity | Maximum attendee count | Positive integer |
| attendees | Registration records | Must not exceed capacity |

## Data integrity
Keep attendee count derived from the attendee collection where possible. Avoid maintaining two independent values that can drift apart.

## Change management
When adding event fields, update create, edit, display, filtering, persistence, and export behaviour together. Define defaults for older stored events.

# Security review notes

## Input handling
- Treat event titles, descriptions, and attendee details as untrusted input.
- Render user-provided text safely.
- Validate dates and capacity before saving.
- Do not rely on client-side checks as a security boundary for a future server-backed version.

## Personal information
- Collect only attendee information that is necessary.
- Avoid exposing attendee details in public event listings.
- Do not store sensitive identity information in browser local storage.

## Export
- Quote CSV fields correctly.
- Neutralize spreadsheet formula-like text.
- Review exported attendee data before sharing.

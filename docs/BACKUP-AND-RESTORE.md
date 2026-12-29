# Backup and Restore

## Purpose
Project-specific operating guidance for maintainers and contributors.

## Procedure and checks
Event and attendee information is stored in browser local storage. Export available event or attendee CSV, save it in a restricted location, include event name and export date, and verify row count. Treat exports as reports unless import is tested. Browser data clearing can remove records. Future import should validate, match events, detect duplicates, preview, and roll back.

## Review
Revisit this guidance whenever the relevant application behavior changes. Document checks actually performed; do not imply that an unrun test has passed.

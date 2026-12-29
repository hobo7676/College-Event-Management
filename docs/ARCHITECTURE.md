# College Event Management architecture

## Overview
The application manages event records in a browser. The UI collects event details and registration actions, application logic validates capacity and dates, and local storage persists the event collection.

## Main data flow
1. Organizer enters event details.
2. The application validates the title, date, and capacity.
3. A create or update operation changes the event collection.
4. Registration actions update attendee information and counts.
5. The collection is saved and the event list is rendered again.

## Core invariants
- Capacity must be a positive whole number.
- Registered attendees must not exceed capacity.
- Event edits must preserve the identity of the selected event.
- Registration counts must agree with attendee records.

## Limitations
Browser local storage does not provide shared live state across multiple organizers or devices.

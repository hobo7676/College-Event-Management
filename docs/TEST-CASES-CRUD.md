# College Event Management CRUD regression test cases

| Area | Test | Expected result |
|---|---|---|
| Create | Add valid event details | Event appears |
| Create | Submit an empty title | Save is rejected |
| Create | Enter zero or fractional capacity | Save is rejected |
| Read | Reload the page | Saved events are restored |
| Update | Change event details | Selected event is updated |
| Update | Reduce capacity below registrations | Change is rejected |
| Register | Register with seats available | Attendee count increases |
| Register | Register for a full event | Registration is blocked |
| Delete | Delete an event | Event is removed |
| Filter | Filter by date or keyword | Matching events appear |
| Export | Export event data | CSV includes current records |

Test capacity boundaries at zero, one remaining seat, and exactly full. Verify attendee counts after registration changes.

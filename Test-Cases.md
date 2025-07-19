This page documents test cases for validating the core features of the **Event Exchange Platform**. These cover login, dashboard, event handling, participant management, seat layout, seat allocation, and employee data. Use the empty columns for actual test execution tracking.

---

## Test Case Table

| Test Case ID | Module | Test Description | Expected Result | Actual Results | Status |
|--------------|--------|------------------|------------------|----------------|--------|
| TC001 | Login | Log in using Google account | User is redirected to the Dashboard with correct user info displayed |  |  |
| TC002 | Login | Log in using GitLab account | User is redirected to the Dashboard with correct user info displayed |  |  |
| TC003 | Dashboard | View event statistics (total events, participants, engagement) | Statistics match the actual event and participant data |  |  |
| TC004 | Dashboard | Click “View” on an event to access details | Redirects to the correct event detail page and displays all relevant info |  |  |
| TC005 | Events | Create and save a new event | Event appears in the "Upcoming Events" list with correct data |  |  |
| TC006 | Events | Edit event info (date, type, description) | Updates are saved successfully and reflected in the event detail page |  |  |
| TC007 | Events | Delete an existing event | Event is removed from the event list without error |  |  |
| TC008 | Participants | Import participants in bulk | Participants are imported successfully and listed |  |  |
| TC009 | Participants | Manually add a participant and guest | Participant and guest values are saved correctly |  |  |
| TC010 | Participants | Delete a participant from the event | Participant is removed from the list without issues |  |  |
| TC011 | Seat Layout | Add round tables, long tables, and chairs | Tables and chairs are added successfully and visually accurate |  |  |
| TC012 | Seat Layout | Drag and reposition tables and chairs | Layout elements can be freely moved and snapped into place |  |  |
| TC013 | Seat Layout | Test scroll/zoom support on large layouts | User can scroll or zoom to view the full layout without clipping |  |  |
| TC014 | Seat Allocation | Drag and drop employees to chairs | Employees are assigned successfully and removed from the unallocated list |  |  |
| TC015 | Seat Allocation | Auto-generate seating for all participants | Chairs are automatically filled with participant names logically |  |  |
| TC016 | Seat Allocation | Save seat allocation and refresh the page | Allocation data persists after saving and reloading |  |  |
| TC017 | Seat Allocation | Export seat allocation as file | File downloads correctly and contains all seating data |  |  |
| TC018 | Employees | Try adding an employee with missing required fields | Validation prevents submission and shows proper error messages |  |  |
| TC019 | Employees | Add a new employee with complete info | Employee is successfully added and appears in the employee list |  |  |
| TC020 | Employees | View employee details | Employee info is displayed correctly in detail view |  |  |
| TC021 | Employees | Validate event count per employee | Event count matches actual participation data for each employee |  |  |
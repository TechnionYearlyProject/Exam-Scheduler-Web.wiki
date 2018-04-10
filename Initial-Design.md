## General:
- Right now no interfacing with UG - We’ll check whether the information we are interested in is available through UG. Also check how CS faculty knows which courses belong to which semester.
- Add a way to get input for the entire courses catalog - An initial import.
- Add the log required by the course - A log command for each function call and for each exception.
- User Management - 1 user per faculty with the authority to schedule and edit courses by this faculty alone. These users can be logged in all at once. Plus an admin user that blocks other users, managed by Ulman, and has the authority to schedule every course. Maybe a guest or read only use (Concept may change).
- Dismiss code and features not used.
- Add ability to schedule per faculty.
- Add ability to store current schedule for each faculty (Maybe several).
- Add notes for schedules.
- Add messaging between users and notifications.

## Datebase:
- Now containing the information for the entire Technion course catalog.
- Generic in relation to semester and year - does not hold information about what time it is.
- Implemented using Microsoft Azure.
- Contains all data used by program and built in the same format.
- Optional - Real time update of database, and adding an undo option. 

## Algorithm:
- Basically the same as last semester.
- Using the entire given time period instead of just the start.
- Make sure algorithm reaches maximum spacing between exams.
- Consider different options for better efficiency.
- Add support for partial success.
- Add messages for level of success and reasons for failure.
- Schedule Fridays with 1/3 amount of tests.

## Graphical User Interface:
- Basic layout similar to last semester.
- Add login screen.
- Expand the course management section - add support for faculty view, and greater details per course.
- Add export for a single faculty.
- More precise and informative warnings and errors.
- Add user ribbon.
- Add notes and notifications.

## Tools Used:
- Azure for database.
- Possibly Azure virtual machine for windows server.
- JavaScript for GUI.
- Java for code from last semester.
- Html5 for GUI.
- Python.
# Student Academic Dashboard — Mini Project Report

**Project level:** Intermediate  
**Technologies:** HTML5, CSS3, JavaScript (ES6)  
**Project name:** StudyDesk — Student Academic Dashboard

## 1. Abstract
StudyDesk is a responsive web application that brings common academic information into one interface. It provides a student overview, attendance tracker, marks and grades, assignment manager and examination timetable. The interface is implemented using HTML, CSS and JavaScript. Browser localStorage retains user-added attendance and assignment records on the same device.

## 2. Problem statement
Students may track attendance, marks, assignments and exam dates in different places. This mini project demonstrates a simple centralized dashboard to make academic information easier to review.

## 3. Objectives
- Display academic information in one dashboard.
- Record and review subject-wise attendance.
- Display assessment marks and calculate grades.
- Add, complete and delete assignments.
- Present an examination timetable.
- Create a responsive user interface.

## 4. Software requirements
- Operating system: Windows, macOS, Linux or Android.
- Browser: current Chrome, Firefox, Edge or Safari.
- Editor: VS Code or any text editor.
- Technologies: HTML5, CSS3, JavaScript ES6.
- Storage: browser localStorage.
- No backend or database is required for this prototype.

## 5. Modules
1. **Demo login:** accepts a non-empty student name and ID; it is not production authentication.
2. **Overview:** calculates attendance percentage, average marks, pending assignments and exam count.
3. **Attendance:** adds and deletes dated subject attendance records.
4. **Marks and grades:** displays sample marks and calculates percentage and grade.
5. **Assignments:** adds tasks with due dates, toggles completion and deletes tasks.
6. **Exam timetable:** lists date, subject, time and venue.

## 6. Implementation procedure
1. Build the page structure and forms in `index.html`.
2. Create the visual layout and responsive breakpoints in `styles.css`.
3. Define sample academic data and event handlers in `app.js`.
4. Use DOM methods to update tables, summary cards and charts.
5. Use localStorage to save the attendance and assignment data.
6. Test the app in a browser at desktop and mobile widths.

## 7. Testing
| Test | Expected result |
|---|---|
| Open index.html | Login screen loads |
| Enter demo name and ID | Dashboard opens |
| Add attendance | New record appears and percentage updates |
| Delete attendance | Selected record is removed |
| View marks | Subject scores and grades appear |
| Add assignment | New assignment appears |
| Complete assignment | Task is marked complete and pending count changes |
| Delete assignment | Task is removed |
| Refresh browser | Stored attendance and assignment changes remain |
| Resize browser | Layout adapts to mobile |

## 8. Result
The Student Academic Dashboard prototype provides a single-page interface for academic overview, attendance, marks, assignments and exams. The interactive functions work in a modern browser and browser localStorage retains attendance and assignment changes on the same device.

## 9. Limitations and future scope
The login is only a demonstration and there is no server-side authentication, role management or central database. Marks and examination data are sample data defined in JavaScript. Future improvements could include a secure backend, student/teacher roles, cloud database, downloadable report cards, notifications and CSV/PDF export.

## 10. Conclusion
The project demonstrates practical use of HTML structure, CSS responsive design, JavaScript functions, DOM manipulation, event handling and browser storage. It is suitable as an intermediate-level front-end mini project and can be extended into a full academic management system.

## 11. Viva questions
1. **What is the purpose of the project?** To organize student academic information in one dashboard.
2. **What is HTML?** The markup language used to structure web content.
3. **What is CSS?** The style sheet language used to design and lay out the interface.
4. **What is JavaScript?** A programming language used to add interactive behaviour to web pages.
5. **What is DOM manipulation?** Accessing and changing page elements through JavaScript.
6. **What is localStorage?** Browser storage that saves key/value data across page reloads.
7. **What is responsive design?** Designing a page to adapt to different screen sizes.
8. **How is attendance percentage calculated?** Present records divided by total records, multiplied by 100.
9. **How is the grade calculated?** The percentage is compared against grade thresholds in the JavaScript function.
10. **Is the login secure?** No. It is a demonstration only; real authentication requires a secure backend.

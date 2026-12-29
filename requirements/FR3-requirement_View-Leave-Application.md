### FR3: View Leave Application

- **Description:** The system shall allow employees to view a list of their submitted leave applications, including leave types, application dates, and leave periods.
- **Actor:** Employee
- **Input:** Selection of `"View Leave Applications"`
- **Process/Logic:** The system retrieves the employee's submitted leave applications from database. If matching records exist, they are displayed on screen; otherwise, a no-records message is shown.
- **Output:** List of submitted leave applications or `"No leave applications found"` message.

### FR7: View Leave History

- **Description:** The system shall allow employees to view their previous leave applications and their status.
- **Actor:** Employee
- **Input:** Selection of `"View Leave History"`
- **Process/Logic:** The system retrieves the employee's past leave applications and their final statuses from the database. If history records exist, they are displayed with dates and final statuses; otherwise, an empty-history message is shown.
- **Output:** List of past leave applications with dates and final statuses, or `"No leave history available"` message.

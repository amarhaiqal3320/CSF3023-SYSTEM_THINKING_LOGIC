### FR4: Check Application Status

- **Description:** The system shall allow employees to check whether their leave applications are pending, approved, or rejected.
- **Actor:** Employee
- **Input:** Selection of a submitted leave application
- **Process/Logic:** The system retrieves the current status of the selected leave application from the database and evaluates whether it is Pending, Approved, or Rejected.
- **Output:** Current application status(`"Status: Pending"`, `"Status: Approved"`, or `"Status: Rejected"` )

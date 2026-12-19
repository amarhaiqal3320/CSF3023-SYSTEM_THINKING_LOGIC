### FR6: Manage Leave Records

- **Description:** The system shall allow administrators to view and manage employee leave records.
- **Actor:** Administrator
- **Input:** Selection of `"Manage Leave Records"`, target record, and action (`Update` or `Delete`)
- **Process/Logic:** The system retrieves and displays all employee leave records from the database. If the administrator selects `**Update**`, The system accepts the modified details and saves the changes to the database. IF the administrator selects `**Delete**`, the system removes the selected record from the database.
- **Output:** Updated employee leave records list and `"Leave record updated successfully"` confirmation message.

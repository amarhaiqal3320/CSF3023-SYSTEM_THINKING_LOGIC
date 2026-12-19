### FR5: Approve or Reject Leave

- **Description:** The system shall allow managers or administrators to approve or reject employee leave applications.
- **Actor:** Manager/Administrator
- **Input:** Selection of a `"Pending"` leave application and decision (`Approve` or `Reject`)
- **Process/Logic:** The system displays the details of the selected pending leave applications. If approved, the system updates application status to `"Approved"` and deducts the leave days from the employee's leave balance. If rejected, the system updates the status to `"Rejected"` without deducting any days.
- **Output:** Updated application status (`Approved` or `Rejected`) and notification sent to the employee.

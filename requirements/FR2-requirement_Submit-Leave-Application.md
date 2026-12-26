### FR2: Submit Leave Application

- **Description:** The system shall allow employees to submit leave applications by entering the leave type, start date, end date, and reason.
- **Actor:** Employee
- **Input:** Leave Type, Start Date, End Date, and Reason
- **Process/Logic:** The system checks whether all required field are filled and the dates are valid. If incomplete or invalid, an error message is shown and the employee is prompted again. Next, the system checks the employee's remaining leave balance. If sufficient, the application is saved with the status "Pending"; if insufficient, the submission rejected.
- **Output:** `"Application submitted successfully"` confirmation message, `"Incomplete or invalid input"` alert, or `"Insufficient leave balance"` alert.

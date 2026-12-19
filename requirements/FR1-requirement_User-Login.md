### FR1: User Login

- **Description:** The system shall allow employees and administrators to log in using their registered username and password.
- **Actor:** Employee, Administrator
- **Input:** Username and Password
- **Process/Logic:** The system verifies the entered credentials against the user database. If the credentials are valid, the system loads the corresponding User Dashboard(`Employee` or `Admin`). If invalid, access is denied and the user is prompted to re-enter their credentials.
- **Output:** User Dashboard (valid login) or `"Invalid Username or Password"` error message (invalid login)

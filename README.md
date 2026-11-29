# Employee Management System

My CIS261 (Object-Oriented Programming) course project at Strayer University. It's a Python console app for running payroll and managing HR records. It started as a small calculator and was rebuilt four times over the term, with each phase adding one new idea.

**Try it in the browser:** [cybergrind.org/projects/cis261-employee-management](https://cybergrind.org/projects/cis261-employee-management/)

## The four phases

| Phase | What changed |
|---|---|
| 1 | Functions for input, pay calculations, and display. Keeps running totals while you enter employees. |
| 2 | Stores every employee in eight parallel lists. Adds a full employee list and stats with `sum`, `len`, `max`, and `min`. |
| 3 | Swaps the parallel lists for one list of dictionaries. Saves to and loads from a pipe-delimited file, and adds search filters. |
| 4 | Rebuilds the app around an `Employee` class and an `HRUser` class. Adds a login, role-based menus, and user management. |

This repo has the final Phase 4 version.

## How it works

- **Pay rules:** hours over 40 are paid at 1.5× the hourly rate. Deductions are 25% of gross pay (15% federal, 5% state, 5% benefits).
- **Employee class:** the constructor stores the inputs and runs the three pay calculations on its own. Helper methods `worked_overtime()` and `is_high_earner()` drive the report counts, and `to_file_string()` writes the record out.
- **Login:** `authenticate_user()` checks the username and password against every saved user and returns that user object, or `None`. A failed login prints "Access denied" and exits.
- **Roles:** HR Manager gets four options (process records, view reports, manage users, exit). HR Staff gets two (view reports, exit). The main loop checks the role before it routes a menu choice, so staff can't reach the manager functions by typing a number that isn't on their menu.
- **Persistence:** employees are saved in `employee_records.txt` (9 fields, pipe-delimited) and users in `hr_users.txt` (4 fields). If the users file doesn't exist on the first run, the app creates the two default accounts.

## Running it

Needs Python 3. Nothing to install.

```bash
python3 CIS261_Employee_Management_System.py
```

Demo logins:

| Role | Username | Password |
|---|---|---|
| HR Manager | `hrmanager` | `hr2024` |
| HR Staff | `hrstaff` | `staff123` |

## Security notes

The lab asked for hardcoded default accounts and passwords stored in plain text, so `hr_users.txt` holds them as-is. That's fine for a class demo, but don't reuse it for anything real. A production version would:

- store a salted hash (bcrypt, scrypt, or Argon2) instead of the password
- read passwords with `getpass` so they don't echo to the screen
- limit failed login attempts
- never ship default credentials in source

The `.txt` data files are in `.gitignore` so test data stays out of the repo.

## Author

Jason Wacker · [cybergrind.org](https://cybergrind.org)

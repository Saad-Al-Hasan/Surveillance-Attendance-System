# Surveillance / Tracking Engine

A C-based surveillance and attendance management system designed to automate and streamline the tracking of student, faculty, and administrator entries and exits within an institution.

The system uses file-based storage for user information, attendance records, and logs, providing a lightweight solution without requiring an external database.

## Overview

The Surveillance / Tracking Engine was developed to address common problems in manual attendance systems, including errors, inefficiency, and data manipulation.

The system provides role-based access for:

- **Students** — Mark attendance using their ID.
- **Faculty** — Mark attendance and maintain entry/exit records.
- **Administrators** — Manage users and perform administrative operations.

Attendance activities are automatically recorded with date and time information.

## Key Features

- User authentication and ID validation
- ID pattern matching for different user types
- Student, faculty, and administrator role handling
- Automatic entry/exit tracking
- Time-stamped attendance logging
- Individual personal logs
- Centralized surveillance logs
- User status updates
- Admin authentication
- Add and delete user functionality
- Password input masking
- Input sanitization and validation
- File access and error checking
- File-based data persistence
- Modular multi-file architecture

## ID Validation

The system identifies users according to predefined ID formats:

| User Type | ID Format |
|---|---|
| Student | `XXXX-X-XX-XXX` |
| Faculty | `XXX@gmail.com` |
| Administrator | `adminXXX` |

## System Workflow

```text
User Enters ID
      ↓
ID Pattern Validation
      ↓
User List Verification
      ↓
Entry / Exit Determination
      ↓
Date & Time Recording
      ↓
Attendance Log Update
      ↓
Personal / Status Log Update
```

## Project Structure

The project follows a modular architecture where different responsibilities are separated into individual C source and header files.

### Core Modules

- **User Management:** `add_user.c`, `delete_user.c`
- **Attendance & Logging:** `entry_exit.c`, `log_update.c`, `personal_log.c`, `status_update.c`
- **Validation & Utilities:** `id_pattern.c`, `id_validation.c`, `trim_newline.c`, `date_recheck.c`
- **Time Management:** `get_current_time.c`
- **Security:** `encapsulation_process.c`
- **System Control:** surveillance and attendance system control modules

## Data Storage

The system stores information using text files instead of an external database.

Typical data includes:

```text
student_list.txt
teacher_list.txt
admin_list.txt

students/
teachers/
admins/
```

Individual user directories contain personal logs, while centralized log files maintain broader attendance information.

## Data Structures

The project demonstrates several C data-structure concepts, including:

- **Macros** for predefined values
- **Enumerations (`enum`)** for user-type classification
- **Bitfields** for compact date and time storage
- **Arrays** for IDs and timestamps
- **Structures (`struct`)** for compact time-related data

A `CompactDateTime` bitfield structure is used for efficient time storage.

## Main Functions

| Function | Purpose |
|---|---|
| `add_new_user()` | Adds a new user after administrator authentication |
| `date_recheck()` | Checks whether a date section exists in a file |
| `delete_user()` | Removes a user after administrator authentication |
| `encapsulation_process()` | Handles password input with masking |
| `entry_exit()` | Determines whether the next action is an entry or exit |
| `get_current_time()` | Gets and formats the current timestamp |
| `id_pattern()` | Identifies the user type from the ID format |
| `id_validation()` | Verifies whether an ID exists in the appropriate list |
| `log_update()` | Maintains centralized surveillance logs |
| `record_attendance()` | Coordinates attendance recording |
| `personal_log()` | Maintains individual user logs |
| `status_update()` | Updates user status information |
| `run_attendance_system()` | Controls the main attendance system loop |
| `trim_newline()` | Removes trailing newline characters |

## Security & Validation

The system includes:

- Administrator authentication for user-management operations
- Password input masking
- ID format validation
- Registered-user verification
- File-opening checks
- Input sanitization
- Clear error messages for invalid input or missing IDs

## Development Environment

- **Language:** C
- **Compiler:** GCC
- **Operating Systems:** Windows / Linux
- **Development Tools:** VS Code, Code::Blocks
- **Libraries:** `stdio.h`, `string.h`, `time.h`

## Installation & Compilation

Make sure GCC is installed and available in your system PATH.

Compile the project from its root directory:

```bash
gcc *.c -o attendance_system
```

### Windows

```bash
attendance_system.exe
```

### Linux

```bash
./attendance_system
```

## Application Usage

Students, faculty, and administrators enter their ID to log attendance.

Administrators can use the following commands:

```text
add
delete
hidden
```

- **`add`** — Adds a new user after administrator authentication.
- **`delete`** — Removes a registered user after administrator authentication.
- **`hidden`** — Enables password masking and time synchronization functionality.

## Design Approach

The system follows a **modular architecture**. Validation, user management, time handling, attendance tracking, and logging are separated into different components.

This design provides:

- **Simplicity** — No complex external dependencies
- **Portability** — Can run on systems with a C compiler
- **Maintainability** — Functionality is separated across modules
- **Transparency** — Logs are stored in human-readable text files

## Limitations

- File-based storage may become slower with large datasets.
- The current system does not provide real-time multi-device synchronization.
- Password files are not encrypted.
- File I/O may become a bottleneck as user logs grow.

## Future Improvements

- GUI integration using GTK or Qt
- PDF attendance report generation
- SQLite database integration
- Password file encryption
- Network and cloud support
- Improved scalability and synchronization


## Conclusion

The Surveillance / Tracking Engine demonstrates how C programming, modular design, file I/O, validation, data structures, and role-based access can be combined to create a lightweight institutional attendance and surveillance system.

The project provides a foundation for a more scalable system while demonstrating practical implementation of attendance tracking, user management, time-stamped logging, and administrative controls.

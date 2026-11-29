[README (1).md](https://github.com/user-attachments/files/35572357/README.1.md)
# Student Management System – Lab 5

A Java Swing desktop application for managing student records. The project separates the graphical interface from the record-management backend and stores student information in a text file.

## Overview

The application provides an administrator login screen and a student-management interface. Authorized users can view, search, add, update, and delete student records. Student information includes an ID, full name, age, gender, department, and GPA.

The project demonstrates object-oriented programming, interfaces, inheritance, file handling, GUI development, and separation of concerns.

## Features

- Administrator login screen.
- Credential validation using the supplied login information file.
- Student record listing.
- Add student records.
- Update existing student records.
- Delete student records.
- Search/filter student records through the GUI.
- Display student information in Swing tables.
- Validate duplicate student IDs before insertion.
- Store records in a text file.
- Use a common `Record` interface and abstract `Database` class.
- NetBeans GUI Builder forms for the application windows.

## Technology stack

- Java 21 (NetBeans project settings enable preview features).
- Java Swing.
- NetBeans GUI Builder.
- FlatLaf library (included under `lib`).
- AbsoluteLayout library (included under `lib`).
- File-based persistence using text files.
- Apache Ant build configuration.

## Project structure

```text
Lab5/
├── Admins.txt
├── Students.txt
├── build.xml
├── manifest.mf
├── lib/
│   ├── flatlaf-demo-3.6.2.jar
│   └── absolutelayout/
├── nbproject/
└── src/
    ├── BackEnd/
    │   ├── AdminOperations.java
    │   ├── Database.java
    │   ├── Record.java
    │   ├── Student.java
    │   └── StudentDatabase.java
    ├── FrontEnd/
    │   ├── MainFrame.java
    │   ├── MainFrame.form
    │   ├── StudentLogin.java
    │   └── StudentLogin.form
    └── Info/
        └── LoginInfo.java
```

## Architecture

### FrontEnd

The `FrontEnd` package contains the Swing windows:

- `StudentLogin` displays the login form and checks the submitted credentials.
- `MainFrame` provides the student-management interface, including the student tables and record operations.

The `.form` files are NetBeans GUI Builder design files. Keep them alongside their corresponding Java classes when editing the interface in NetBeans.

### BackEnd

| Class | Responsibility |
|---|---|
| `Record` | Defines the common record methods `getSearchKey()` and `lineRepresentation()`. |
| `Student` | Represents a student and implements the `Record` interface. |
| `Database` | Abstract file-backed record manager. It loads, searches, inserts, updates, deletes, and saves records. |
| `StudentDatabase` | Converts student text lines into `Student` objects. |
| `AdminOperations` | Exposes administrator operations for adding, listing, deleting, updating, and saving student records. |

### Info

`LoginInfo` loads the administrator login information and validates the submitted username and password against the stored entries.

## Data files

### `Students.txt`

Each student is stored as a comma-separated line:

```text
studentId,fullName,age,gender,department,gpa
```

Example:

```text
9001,Sara Mohamed,20,Female,Electrical Engineering,3.8
```

The repository includes sample student records. Back up the file before testing operations that modify it.

### `Admins.txt`

The login information file contains administrator username/password pairs. The supplied archive includes sample credentials in plaintext.

**Security warning:** These are demonstration credentials, not production authentication. Do not reuse them, publish real passwords, or store production credentials in a repository. Replace the sample file with a secure authentication mechanism before deployment.

## Requirements

- JDK 21.
- Apache NetBeans recommended.
- Apache Ant for command-line builds.
- Included FlatLaf and AbsoluteLayout libraries.

## Setup

1. Clone or download the repository.
2. Open the `Lab5` directory as an existing NetBeans project.
3. Select JDK 21.
4. Confirm the bundled libraries are available in the project classpath.
5. Ensure `Admins.txt` and `Students.txt` are available in the application's working directory.
6. Clean and build the project.

The supplied project enables Java preview features. If required by the selected JDK, enable preview features consistently for compilation and execution.

## Run

The configured NetBeans main class is `FrontEnd.MainFrame`. The application also includes a dedicated `FrontEnd.StudentLogin` window.

Run the login window for the intended authentication flow. If launching `MainFrame` directly, note that this may bypass the login screen depending on how the application is started.

In NetBeans:

1. Open the project.
2. Set the main class to `FrontEnd.StudentLogin` for the login-first flow.
3. Run the project.

## Typical usage

1. Launch the login screen.
2. Enter a username and password that exist in the configured login data.
3. After successful validation, open the student management interface.
4. View the current student records.
5. Add a student by entering the required fields.
6. Select a record to update or delete it.
7. Use the search field to filter or locate records.
8. Save changes through the application's logout/save operation.

## Student record fields

| Field | Description |
|---|---|
| Student ID | Unique identifier used as the record search key. |
| Full name | Student's name. |
| Age | Student's age in years. |
| Gender | Gender value selected in the form. |
| Department | Student's academic department. |
| GPA | Grade Point Average value. |

## Build

From the project root:

```bash
ant clean
ant jar
```

The NetBeans Ant build configuration defines the project output. Build output is generated in the standard `build` and `dist` directories.

## Current limitations and security considerations

- Administrator credentials are stored in plaintext in the supplied `Admins.txt`.
- The file-based storage format is simple and suitable for an academic project, but it does not provide database transactions or concurrent access management.
- CSV-style records can be affected by commas in user-entered text unless input is constrained or escaping is added.
- The project uses Java preview compiler settings; ensure the runtime JDK matches.
- The application is a local desktop program and does not provide remote multi-user access.

## Future improvements

- Replace plaintext credentials with salted password hashing.
- Add role and session management.
- Add stronger validation for IDs, age, GPA, and required fields.
- Support safe CSV escaping or migrate to JSON/SQLite.
- Add automated tests for CRUD operations and file persistence.
- Add import/export functionality.
- Add audit logging and confirmation for destructive actions.

## License

No license file is included. Add a license before redistributing the project.

## Author

Developed as a Java student-management project. Add the project contributors and profile links here.

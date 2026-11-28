# JavaFX Course Manager

A desktop JavaFX app where admins, instructors and students manage courses, enrolments, assignments and grades.

## What it does

The app opens a login window and shows one of three dashboards, depending on the account type. Data is saved to local files with Java serialization. There is no server or database.

## Features

- **Admin:** add, edit and delete users and courses, assign instructors to courses, view a text report of users, courses, enrolments and instructor assignments
- **Instructor:** see enrolled students in assigned courses, grade them (letter or 0 to 100), add, edit and delete assignments, edit course details
- **Student:** list courses, enrol in a course, view grades with a GPA, view assignments for enrolled courses
- Tab-separated text copies of the data and a log file in `logs/`

## How it works

```mermaid
flowchart TD
    M[MainApplication] --> A[CourseManagementApp<br/>JavaFX windows and dialogs]
    A --> Auth[AuthenticationManager<br/>login]
    Auth --> S[FileStorageManager]
    A --> S
    S --> F[(.ser files)]
    A --> T[(.txt copies)]
    A --> L[LoggingUtil] --> G[(logs/)]
    A --> Admin[Admin dashboard]
    A --> Instr[Instructor dashboard]
    A --> Stud[Student dashboard]
```

## Setup and run

You need JDK 21 or newer, Maven, and internet access for the first dependency download (JavaFX 21.0.1).

```bash
git clone https://github.com/ali-ezz/javafx-course-manager.git
cd javafx-course-manager
mvn clean javafx:run
```

The app creates its data files in the folder you run it from. On first run it creates three accounts.

### Demo accounts

These are for local demonstration only. The passwords are public and stored in plain text.

| Role | Email | Password |
|---|---|---|
| Admin | `admin@example.com` | `demo-admin-only` |
| Instructor | `instructor@example.com` | `demo-instructor-only` |
| Student | `student@example.com` | `demo-student-only` |

If you have a `users.ser` from an earlier version, delete it to get these accounts.

## What was checked, and what is not verified

- Checked: the Java classes that do not depend on JavaFX compile with `javac --release 21`.
- Not verified: the Maven build, the JavaFX classes and running the app. Maven and JavaFX were not available during this check, so there is no screenshot.
- There are no automated tests.

## Limitations

- Login is a plain-text password comparison. There is no hashing, account lockout or real authorisation; the account type only decides which dashboard opens.
- Do not enter real personal data or passwords. Names and emails are also written to `users.txt` and the logs.
- Java serialization is used for storage, so changing a data class can make old files unreadable.
- Several load and save errors are ignored without a message.
- Most of the UI is in one large class, `CourseManagementApp.java`.

## Project structure

```text
pom.xml
src/main/java/module-info.java
src/main/java/com/coursemanagement/   application source
docs/original-project-doc.pdf         original project document (partly out of date)
```

## Team

Team project for an Advanced Programming course:

- Ahmed Abo Baker (named in the original project document)
- Ali Alyan ([ali-ezz](https://github.com/ali-ezz))

## License

MIT. See [LICENSE](LICENSE).

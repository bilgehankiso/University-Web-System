# University Web System

## Project Overview

A PHP/MySQL coursework application that presents forms for querying university departments, instructors,
students, courses, projects, schedules, and grades.

## Features and Flow

- `index.php` links to department, instructor, student, and project menus.
- Numbered PHP pages execute individual queries and display results through HTML forms.
- `proje.sql` defines the schema; `test.sql` contains additional SQL data/statements.

## Technology Stack

- PHP with the `mysqli` extension.
- MySQL-compatible database; no Composer manifest or pinned PHP/MySQL versions are present.
- No external web API is configured.

## Repository Structure

- `index.php`: top-level navigation.
- `DepartmentView.php`, `InstructorView.php`, `StudentView.php`, and `ProjectView.php`: query menus.
- Numbered `*-Department.php`, `*-Instructor.php`, `*-Student.php`, and `*-Project.php` files: individual
  query pages.
- `proje.sql` and `test.sql`: database schema and SQL examples.
- `dbconnection.php`: database connection setup.

## Setup and Run

Install PHP with `mysqli` and a MySQL server. Create a database, import `proje.sql`, configure the local
connection in `dbconnection.php`, then serve the repository root:

```sh
php -S 127.0.0.1:8000
```

Open `http://127.0.0.1:8000/`. No automated application test suite is included; `test.sql` is SQL input, not a
test runner.

## Architecture and Integrations

Each page handles its own request/form and issues SQL through the shared connection file. A running MySQL
database is required; there is no migration framework or API layer.

## Roadmap and Known Limitations

- Connection configuration is embedded in `dbconnection.php`; move local credentials out of tracked source
  before sharing or deploying.
- No TODO/FIXME markers or automated tests were found.

## Verification Required

The supported PHP/MySQL versions and the intended contents/order of `test.sql` are not specified.

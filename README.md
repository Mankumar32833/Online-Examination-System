# Examora

**Examora** is a web-based examination and assessment portal for students and administrators. Students can find and take published exams, review scores and attempts, and download reports. Administrators can create exams and questions, manage student access, and review activity and results.

**Authorized owner:** Man Kumar Ghising

## Features

- Separate sign-in pages and dashboards for students and administrators
- Timed multiple-choice exams with automatic scoring
- Exam catalogue, attempt history, results, and leaderboard
- Administration tools for exams, questions, students, and analytics
- CSV and printable attempt reports
- Responsive interface with account profiles and feedback

## Technology

- PHP 8.0 or later
- MySQL 5.7+ or MariaDB 10.3+
- PDO MySQL, `mbstring`, and a web server such as Apache
- HTML, CSS, and JavaScript on the client side

## Setup

1. Install PHP, MySQL or MariaDB, and a web server. Enable the PHP `pdo_mysql` and `mbstring` extensions.
2. Put this project folder in the web server document root (for example, `htdocs` in XAMPP).
3. Open `config/config.php` and set `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, and `DB_PASS` for your local database. The defaults expect MySQL at `127.0.0.1:3306`, database `online_exam_system`, user `root`, and an empty password. The installer needs permission to create the database and tables.
4. Start the web server and database service.
5. Visit `http://localhost/Online-Examination-System/install.php` (adjust the folder name or host to match your setup).
6. Enter the initial administrator name, email, and password. The installer can also create an optional demo student account; uncheck that option if you do not need it.
7. Sign in at `/admin/login.php` with the administrator credentials you just entered. Use **Students > Add student** to create student accounts.
8. Remove or disable `install.php` on a deployed server after setup. Do not leave the installer publicly accessible.

The installer imports `database/schema.sql`. That file drops and recreates the application's tables, so run it only for a fresh setup or when you intentionally want to reset the application data. Back up any existing data first.

For detailed first-time and returning sign-in steps, see [LOGIN_SETUP.md](LOGIN_SETUP.md).

## Local development

You can use Apache (such as XAMPP) or PHP's built-in development server. With PHP installed, run this from the project directory:

```sh
php -S 127.0.0.1:8000
```

Then open `http://127.0.0.1:8000/install.php` and follow the installer. Make sure MySQL is running and `config/config.php` contains working database credentials.

## Project layout

```text
admin/       Administrator pages for exams, users, attempts, and analytics
assets/      Stylesheets and JavaScript
config/      Application and database configuration
database/    MySQL schema and sample content
includes/    Shared authentication, database, layout, and helper code
```

## Account roles

| Role | Account creation | Main actions |
| --- | --- | --- |
| Administrator | Created during the first installer run | Manage exams, questions, and students; review attempts and analytics |
| Student | Created by an administrator (or the optional installer demo) | Take published exams, review results and history, and manage profile details |

The application has no public student registration or password reset flow. Administrators set a student's initial password when creating the account. Signed-in students and administrators can change their own password from **Profile**. See [LOGIN_SETUP.md](LOGIN_SETUP.md) for the current credential process and its limits.

## License

See [LICENSE](LICENSE).

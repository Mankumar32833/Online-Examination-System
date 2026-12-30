# EXAMBRIDGE

EXAMBRIDGE is a PHP and MySQL web app for creating online exams, taking timed assessments, and reviewing results. It includes student accounts, an administrator workspace, quiz and question management, attempt history, analytics, feedback, and CSV or print-ready reports.

## Features

- Student sign-in, dashboard, exam catalogue, timed exam taking, results, history, and leaderboard
- Admin dashboard, quiz and question management, student account management, attempts, analytics, and feedback inbox
- Published exams are visible to students; admins can save exams as unpublished while preparing them
- Light and dark appearance, responsive layouts, CSRF protection, password hashing, and prepared database queries

## Requirements

- PHP 8.0 or newer with PDO MySQL enabled
- MySQL 5.7+ or MariaDB 10.3+
- Apache or another PHP-enabled web server (XAMPP, WAMP, or MAMP works for local development)
- A browser with JavaScript enabled

Bootstrap, Bootstrap Icons, and Chart.js are loaded from CDNs, so the browser needs access to those CDNs for the full interface and charts.

## Run locally

1. Place this project in your web server's document root. With a typical XAMPP install, that is `htdocs/exambridge`.
2. Start Apache and MySQL.
3. Open `config/config.php` and set `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, and `DB_PASS` for your MySQL server. The default database name is `online_exam_system`.
4. Visit `http://localhost/exambridge/install.php` (adjust the URL if you used a different folder).
5. Enter a name, email, and password to create the first administrator. The password must be at least 6 characters.
6. Optionally leave **create demo student** selected. The installer creates `student@exambridge.local` with password `student@123`.
7. Sign in at `/admin/login.php` as the administrator or `/login.php` as a student.
8. Remove or restrict access to `install.php` after setup, especially on a server reachable by other people.

The MySQL account used by the installer needs permission to create the configured database and tables. The installer imports `database/schema.sql`, which creates the database named in `config/config.php` and adds sample exam content.

For the full first-run walkthrough and account roles, see [LOGIN.md](LOGIN.md).

## Roles

The current app has two account roles: **admin** and **student**. A separate teacher role is not implemented. A teacher who needs to author or manage exams must use an admin account, which has access to all administration features. Avoid sharing one admin password among multiple people; use individual admin accounts only if they are provisioned directly in the database, because the admin UI currently creates and manages student accounts only.

Students use the student sign-in page and can take published exams, review their own results and history, and send feedback. Admins use the admin sign-in page and can manage exams, questions, student accounts, attempts, analytics, and feedback.

## Main routes

| Page | Route | Access |
| --- | --- | --- |
| Home | `/index.php` | Public |
| Student sign-in | `/login.php` | Student |
| Admin sign-in | `/admin/login.php` | Admin |
| Student dashboard | `/dashboard.php` | Student |
| Exam catalogue | `/exams.php` | Student |
| Admin dashboard | `/admin/dashboard.php` | Admin |
| Setup installer | `/install.php` | Initial setup only |

## Project layout

```text
admin/                 Admin pages for quizzes, questions, users, attempts, and analytics
assets/css/style.css   Application styles
assets/js/app.js       Theme, timer, navigation, and interface behaviors
config/config.php      Database and application settings
database/schema.sql    Database schema and sample content
includes/              Shared authentication, database, layout, and helper code
install.php            One-time database and first-admin setup
LOGIN.md               Setup and account-role walkthrough
```

## Configuration notes

- `APP_NAME` controls the brand shown in page titles and shared navigation.
- `APP_DEBUG` is enabled in the development config. Set it to `false` on a public deployment so PHP errors are not shown to visitors.
- `APP_TIMEZONE` controls PHP date and time formatting.
- `DB_NAME` defaults to `online_exam_system` for compatibility with the provided schema.

## Security and deployment

Use HTTPS on any public deployment, set a strong MySQL password, set `APP_DEBUG` to `false`, and remove or block `install.php` after setup. Give the web server only the permissions it needs, and back up the database before upgrades or maintenance. The app hashes passwords with PHP's password hashing functions and uses CSRF tokens on state-changing forms.

## License

See [LICENSE](LICENSE).

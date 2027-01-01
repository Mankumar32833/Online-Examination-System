# EXAMBRIDGE

<<<<<<< HEAD
A modern, secure, **PHP 8 + MySQL** online examination platform built for colleges and institutes to run timed, auto-graded exams with rich analytics.

[![PHP](https://img.shields.io/badge/PHP-8.0%2B-777BB4?logo=php&logoColor=white)](https://www.php.net/)
[![MySQL](https://img.shields.io/badge/MySQL-5.7%2B-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?logo=bootstrap&logoColor=white)](https://getbootstrap.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## Features

- Role-based authentication — separate student and admin flows, bcrypt-hashed passwords, CSRF protection, session regeneration on login.
- Timed exams — per-quiz countdown timer with auto-submit, anti-leave warning, and a question palette for jumping around.
- Instant grading & detailed breakdown — see correct/wrong/skipped answers and the actual correct option per question.
- Charts & analytics — score trends, accuracy by topic, attempts-over-time (powered by Chart.js).
- Leaderboard — global ranking by total marks earned.
- PDF / CSV export — print-ready PDF reports of any attempt + bulk CSV exports for admins.
- Full admin panel — CRUD for quizzes/questions, manage students, view all attempts, read feedback, system analytics.
- Dark / light mode with theme persistence.
- Mobile-friendly Bootstrap 5 UI.
- Secure by default — PDO prepared statements everywhere, strict SQL mode, HTML escaping, CSRF tokens on every form.

## Quick start (XAMPP / WAMP / MAMP)

This project requires no Composer, no Node, and no build step. With XAMPP running, you can be live in under two minutes.

1. Place the project folder in your web root (e.g. `C:\xampp\htdocs\exambridge`).
2. Start Apache and MySQL from the XAMPP control panel.
3. Open `http://localhost/exambridge/install.php` in your browser and complete the installer.
4. Sign in:
   - Student: `http://localhost/exambridge/login.php`
   - Admin: `http://localhost/exambridge/admin/login.php`

## Project structure

```
exambridge/
├── index.php              Landing page
├── install.php            One-time installer (delete after use)
├── login.php              Student sign-in
├── register.php           Student sign-up
├── logout.php
├── dashboard.php          Student dashboard (stats + trend chart)
├── exams.php              Browse / filter available exams
├── take-exam.php          Timed exam UI with question palette
├── submit-exam.php        Grading + persistence
├── result.php             Result page with detailed breakdown
├── history.php            All attempts + accuracy chart
├── leaderboard.php        Global top-50 ranking
├── profile.php            Edit profile + change password
├── feedback.php           Submit feedback / bug report
├── export.php             CSV + printable-PDF export
│
├── admin/                 Admin panel
│   ├── login.php
│   ├── dashboard.php      KPIs + attempts chart + recent activity
│   ├── quizzes.php        Quiz CRUD
│   ├── questions.php      Question CRUD with options
│   ├── attempts.php       View / filter / CSV-export all attempts
│   ├── users.php          Manage students (toggle, delete)
│   ├── feedback.php       Read & manage feedback
│   └── analytics.php      System-wide analytics
│
├── includes/              Shared PHP — db, auth, header, footer, helpers
├── config/                Application config
├── database/
│   └── schema.sql         Full schema + sample content
├── assets/
│   ├── css/style.css      Custom theme
│   ├── js/app.js          Timer, theme toggle, helpers
│   └── img/
└── uploads/               (reserved)
```

## Database schema
=======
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
>>>>>>> 5807cbfefb0634a6b03280e526e4769eb0aed4c7

## Security and deployment

<<<<<<< HEAD
| Table              | Purpose                                       |
| ------------------ | --------------------------------------------- |
| `users`            | Students + admins (role-based)                |
| `quizzes`          | Quiz metadata (title, duration, passing %)    |
| `questions`        | Questions belonging to a quiz                 |
| `options`          | Choices for each question (one correct)       |
| `attempts`         | One row per submitted exam attempt            |
| `attempt_answers`  | Per-question record of what the student picked|
| `feedback`         | User feedback / bug reports                   |
=======
Use HTTPS on any public deployment, set a strong MySQL password, set `APP_DEBUG` to `false`, and remove or block `install.php` after setup. Give the web server only the permissions it needs, and back up the database before upgrades or maintenance. The app hashes passwords with PHP's password hashing functions and uses CSRF tokens on state-changing forms.
>>>>>>> 5807cbfefb0634a6b03280e526e4769eb0aed4c7

## License

<<<<<<< HEAD
## Security model

- Passwords stored with `password_hash(PASSWORD_BCRYPT)` and verified with `password_verify`.
- All SQL uses PDO prepared statements — zero string interpolation into queries.
- CSRF tokens on every state-changing form (verified server-side).
- Session security: HttpOnly + SameSite=Lax cookies, regeneration on login, distinct session name.
- Output escaping via `htmlspecialchars(..., ENT_QUOTES)` using the `e()` helper.
- Strict SQL mode enabled at connection time.
- Time-taken computed server-side (session-tracked) — students cannot fake their timer client-side.

## Default credentials

After running the installer, sign in with whatever you set up. If you accepted the defaults during install:

| Role    | Email               | Password      |
| ------- | ------------------- | ------------- |
| Admin   | _whatever you chose_| _whatever you chose_|
| Student | `student@oes.local` | `student@123` |

Change these in any non-local environment.

## Tech stack

- Backend: PHP 8.0+, PDO
- Database: MySQL 5.7+ / MariaDB 10.3+
- Frontend: Bootstrap 5.3, Chart.js 4, vanilla JS
- No build tools required — Bootstrap and Chart.js are loaded from a CDN

## License

[MIT](LICENSE) — use it freely in your projects. Attribution appreciated but not required.

---

<div align="center">

**© 2026 EXAMBRIDGE · Crafted by [mankumar ghising](https://github.com/mankumarghising)** &middot; Licensed under [MIT](LICENSE)

*All rights reserved.*

</div>
=======
See [LICENSE](LICENSE).
>>>>>>> 5807cbfefb0634a6b03280e526e4769eb0aed4c7

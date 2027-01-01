# EXAMBRIDGE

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

7 normalised tables with proper foreign keys, indexes, and `utf8mb4` charset:

| Table              | Purpose                                       |
| ------------------ | --------------------------------------------- |
| `users`            | Students + admins (role-based)                |
| `quizzes`          | Quiz metadata (title, duration, passing %)    |
| `questions`        | Questions belonging to a quiz                 |
| `options`          | Choices for each question (one correct)       |
| `attempts`         | One row per submitted exam attempt            |
| `attempt_answers`  | Per-question record of what the student picked|
| `feedback`         | User feedback / bug reports                   |

Full DDL lives in [`database/schema.sql`](database/schema.sql).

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

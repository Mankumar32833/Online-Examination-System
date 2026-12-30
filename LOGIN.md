# EXAMBRIDGE setup and login guide

This guide covers the first installation, where each account signs in, and what each role can do in the current EXAMBRIDGE app.

## 1. Before installation

You need PHP 8.0+ with PDO MySQL enabled, MySQL 5.7+ or MariaDB 10.3+, and a PHP web server. XAMPP, WAMP, or MAMP can run the app locally.

1. Copy the project folder into the web server document root. For XAMPP, a typical location is `htdocs/exambridge`.
2. Start Apache and MySQL.
3. Open `config/config.php` and check the database values:

   ```php
   const DB_HOST = '127.0.0.1';
   const DB_PORT = 3306;
   const DB_NAME = 'online_exam_system';
   const DB_USER = 'root';
   const DB_PASS = '';
   ```

   Change the host, username, and password to match your MySQL installation. The installer uses this account to create the configured database and tables, so it needs the required database permissions.

## 2. Create the first administrator

1. Open `http://localhost/exambridge/install.php` in your browser. Change `exambridge` in the URL if your project folder has another name.
2. Enter the administrator's name, email address, and password. The installer requires at least 6 characters for this first password.
3. Keep **Also create a demo student** checked to create a sample student account, or uncheck it to skip the demo account.
4. Select **Run install** and wait for the setup-complete message.
5. Sign in using the admin link shown on the page.
6. Remove `install.php` or block public access to it after setup.

The installer imports `database/schema.sql`. The database name comes from `DB_NAME` in `config/config.php`; the supplied schema uses `online_exam_system` by default. The schema also inserts sample exam content.

### Optional demo student

When the installer creates the demo account, its initial credentials are:

| Field | Value |
| --- | --- |
| Student sign-in page | `http://localhost/exambridge/login.php` |
| Email | `student@exambridge.local` |
| Password | `student@123` |

This is a local demonstration account. Do not use the sample password for a real deployment. You can disable or remove the demo account from **Admin → Users**.

## 3. Where each account signs in

| Account | Sign-in page | Successful sign-in opens |
| --- | --- | --- |
| Administrator | `/admin/login.php` | Admin dashboard |
| Student | `/login.php` | Student dashboard |
| Teacher | No separate teacher login exists | Teachers who manage exams currently need an admin account |

Use the same site base address for each route. For example, if the app is at `http://localhost/exambridge`, the admin URL is `http://localhost/exambridge/admin/login.php`.

The two login forms check the account role. An admin account cannot sign in through the student form, and a student account cannot sign in through the admin form. If an account is rejected, make sure you are using the matching page and the email/password created for that account.

## 4. What each role can do

### Administrator

The administrator is created by the installer and signs in at `/admin/login.php`. Admin pages are restricted to accounts with the `admin` role.

From the admin workspace, an administrator can:

- Create, edit, publish, unpublish, and delete quizzes
- Add, edit, and remove quiz questions and answer choices
- Create student accounts and share the initial email and password with each student
- Search the student list, disable or re-enable a student, or delete a student account
- Review submitted attempts, view analytics, and read or manage student feedback
- Open a student's attempt result when reviewing records

The admin user screen currently creates student accounts only. It does not create teacher accounts or additional administrators.

### Teacher

There is **no separate teacher role, teacher dashboard, or teacher sign-in flow** in the current app. The database role field allows only `student` and `admin`.

A teacher who needs to create exams, manage questions, or review all submissions must use the admin workspace. Admin access also includes student management and other site-wide controls, so only grant that access to people who are trusted with those actions. Do not share one admin password across a teaching team. A dedicated teacher role with narrower permissions would require an application feature change.

### Student

Students sign in at `/login.php`. Student accounts are created by an administrator; the public registration page does not make an account and directs the visitor to request access from an administrator.

After signing in, a student can:

- Browse and search published exams
- Start an available exam, answer questions, and submit before or when the timer ends
- View their result, previous attempts, and leaderboard
- Update their profile and send feedback

Students cannot open admin pages, manage quizzes, or view another student's private attempt details. An administrator can disable a student account; disabled students cannot sign in through the student login page.

## 5. Adding a student account

1. Sign in through `/admin/login.php`.
2. Open **Users** in the admin navigation and choose **Add student**.
3. Enter the student's name and email, optionally enter their college, and choose an initial password of at least 8 characters.
4. Create the account and provide the student their email and initial password through a private channel.
5. The student signs in at `/login.php` and can then access their student dashboard.

The app does not currently include a password-reset email flow. If a student forgets their password, an administrator or maintainer will need to reset it through an approved account-management process.

## 6. First exam workflow

1. Sign in as an admin (or teacher using an admin account).
2. Open **Quizzes** and create a quiz with its title, duration, pass percentage, and publication setting.
3. Add questions and answer choices to the quiz. Mark the correct answer for each question.
4. Publish the quiz when it is ready. Only published quizzes appear in the student exam catalogue.
5. Give students accounts using **Users**, then provide them the sign-in URL and their credentials.
6. Students sign in, choose an exam, submit it, and view their result. Admins can review the attempts and analytics.

## 7. Sign out and session behavior

Use **Sign out** in the navigation when finished on a shared device. Sessions use an HTTP-only cookie and are configured for a four-hour lifetime. Signing in regenerates the session ID. A student whose account is disabled must contact an administrator to restore access.

## 8. Common login problems

| Problem | What to check |
| --- | --- |
| “Incorrect email or password” | Check spelling, password, and that you are on the correct student or admin sign-in page. |
| Admin credentials fail on student login | Use `/admin/login.php`; the student form accepts student-role accounts only. |
| Student credentials fail on admin login | Use `/login.php`; the admin form accepts admin-role accounts only. |
| Student account is disabled | Ask an administrator to re-enable the account in **Users**. |
| Database connection error | Check the MySQL service and the values in `config/config.php`. |
| Invalid or expired CSRF token | Reload the login page and submit again; the previous form session may have expired. |
| Login page URL is wrong | Include the project folder in the URL, such as `/exambridge/login.php`. |

## 9. Before making the app public

- Remove or block `install.php` after the first setup.
- Set `APP_DEBUG` to `false` in `config/config.php`.
- Use HTTPS and a strong database password.
- Replace demo accounts and passwords, or remove the demo student.
- Only give admin access to people who need full site administration privileges.

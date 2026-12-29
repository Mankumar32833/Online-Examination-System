# Login and credential setup

Examora uses separate student and administrator sign-in pages. Accounts use an email address and password; the role is assigned when an account is created and determines which area the account can access.

## First-time setup: administrator

1. Complete the project setup in [README.md](README.md), then open `/install.php` in your browser.
2. Enter the administrator's display name, email address, and a password of at least 6 characters.
3. Submit the installer. It creates the database tables and saves the administrator account with a password hash.
4. Open `/admin/login.php` and sign in with the same email and password.
5. Once signed in, use the administrator dashboard to create exams and student accounts. Remove `install.php` from the deployed server after installation.

The optional demo student created by the installer is `student@oes.local` with password `student@123`. This account is created only if the demo option is selected. Change or remove it before using the site with real users.

## First-time setup: student

Students cannot register themselves. An administrator must:

1. Sign in at `/admin/login.php`.
2. Open **Students**, choose **Add student**, and enter the student's name, email, optional college, and an initial password of at least 8 characters.
3. Give the student the email address and initial password through a private channel.

The student then opens `/login.php`, enters those credentials, and is taken to the student dashboard. A disabled account cannot sign in; an administrator can re-enable it from the Students page.

## Returning sign-in

- **Administrator:** go to `/admin/login.php` and enter the administrator email and password. Successful sign-in opens the admin dashboard.
- **Student:** go to `/login.php` and enter the student email and password. Successful sign-in opens the student dashboard.
- If an account is already signed in, the corresponding login page sends it to its role's dashboard.
- Use the account menu's sign-out action to end the current session. Sessions expire after four hours by default; sign in again with the same credentials afterward.

## Credential notes

- Passwords are stored as password hashes, not as readable passwords.
- There is no self-service password reset page. Signed-in students and administrators can change their password from **Profile** after entering the current password; the new password must be at least 6 characters. If a password is lost, an administrator needs to arrange a replacement through a trusted database maintenance process; do not ask users to share passwords in public or commit them to the repository.
- The admin login page accepts only accounts with the administrator role, and the student login page accepts only student accounts.
- The installer demo account uses a known sample password. Do not keep it enabled for a real deployment.

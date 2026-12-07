# Motaba'a

A management platform for Arabic tutoring centres: who came to class, what they were graded, what they owe, and what their parents need to know. Two Flutter apps and a web version on one Firebase backend, written in Arabic.

The source is private because this is a commercial product. Screenshots and a walkthrough can be shared on request.

The same screens are live on the portfolio: **https://momenelsesy.github.io/**

## What it is

- **Teacher / centre app**: the centre's daily work. Sessions, attendance, student records, fees, grades, notifications and reports.
- **Parent app**: a separate app for parents, showing each child's attendance, marks, assignments, fees and a direct chat with the teacher.
- **Web version**: the same data on a browser surface.

## What it does

- **QR and barcode attendance**: a student scans in at the door, or registers from a barcode the teacher displays on screen.
- **Fees and subscriptions**: monthly subscriptions, partial payments, notes and handouts tracking.
- **Exams and grades**: assignments, grades and recitation (homework and memorisation) uploads after each session, visible to the parent.
- **Roles**: centre owner, teacher, assistant/secretary and parent, each with its own access.
- **Parent side**: dashboard per child, notifications when a child is marked absent, graded or charged, and a direct chat with the teacher.
- **Reports**: PDF reports for attendance and financial records, ready to print.
- **Operations**: bulk student import from Excel with automatic parent account linking, and instant or group notifications.

## Screens

Fifteen screens, teacher app first and the parent app last. They are in Arabic, as the centres use them.

| | | |
| --- | --- | --- |
| <img src="screenshots/18-01-login.jpg" width="210" alt="Login"><br><sub>Login, with the 14-day free trial</sub> | <img src="screenshots/3-02-dashboard-light.jpg" width="210" alt="Dashboard"><br><sub>Dashboard: today's sessions, attendance and fees</sub> | <img src="screenshots/4-03-dashboard-dark.jpg" width="210" alt="Dashboard in dark mode"><br><sub>The same dashboard in dark mode</sub> |
| <img src="screenshots/1-04-qr-scanner.jpg" width="210" alt="QR check-in"><br><sub>QR check-in: scanning a student's code</sub> | <img src="screenshots/7-05-hall-qr-modal.jpg" width="210" alt="Classroom QR"><br><sub>The session QR shown on the classroom screen</sub> | <img src="screenshots/8-06-expenses-monthly-subscription.jpg" width="210" alt="Monthly subscriptions"><br><sub>Monthly subscriptions: paid, partly paid and late</sub> |
| <img src="screenshots/9-07-expenses-notes-handouts.jpg" width="210" alt="Notes and handouts"><br><sub>Notes and handouts: who bought and who paid</sub> | <img src="screenshots/11-09-assignments.jpg" width="210" alt="Assignments"><br><sub>Assignments and recitation for each session</sub> | <img src="screenshots/14-12-grades.jpg" width="210" alt="Grades"><br><sub>Grades: every test score and the overall average</sub> |
| <img src="screenshots/15-13-expenses-log-detail.jpg" width="210" alt="Student fees"><br><sub>One student's handouts and monthly payments</sub> | <img src="screenshots/10-08-parent-chat.jpg" width="210" alt="Parent chat"><br><sub>Direct chat with a parent, with quick replies</sub> | <img src="screenshots/16-14-notifications.jpg" width="210" alt="Notifications"><br><sub>Notifications a parent gets when a payment is recorded</sub> |
| <img src="screenshots/12-10-children-followup-light.jpg" width="210" alt="Parent dashboard"><br><sub>Parent app: each child's attendance, marks and fees</sub> | <img src="screenshots/13-11-children-followup-dark.jpg" width="210" alt="Parent dashboard in dark mode"><br><sub>The parent dashboard in dark mode</sub> | <img src="screenshots/17-15-about-app.jpg" width="210" alt="About"><br><sub>About the app and the developer</sub> |

<img src="screenshots/6-00-all-screens-grid.jpg" width="360" alt="All fifteen screens on one sheet">

## Architecture

- Two Flutter applications (teacher and parent) plus a web surface, sharing one backend and one data model.
- Firebase for the backend: Authentication, Cloud Firestore, Cloud Functions, Cloud Storage and Cloud Messaging.
- Clean Architecture with a feature-first layout, so features stay separate and the codebase stays readable as it grows.
- A multi-tenant data model that isolates each centre's data, with role-based access control for owner, teacher, assistant and parent.
- Reporting layer that generates PDF documents for attendance and financial records, and Excel-based bulk import for onboarding a centre's existing student list.

## Built with

Flutter, Dart, Firebase Authentication, Cloud Firestore, Cloud Functions, Cloud Storage, Cloud Messaging, Crashlytics

## Status

Commercial product, in use by paying tutoring centres. Source is private; a walkthrough can be shared on request.

## Contact

momenelsesyy@gmail.com | [Portfolio](https://momenelsesy.github.io/) | [LinkedIn](https://www.linkedin.com/in/momen-elsisi)

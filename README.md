# Motaba'a

A management platform for Arabic tutoring centres: who came to class, what they were graded, what they owe, and what their parents need to know. Two Flutter apps and a web version on one Firebase backend, written in Arabic.

The source is private because this is a commercial product. Screenshots, a walkthrough and a live demo can be arranged on request.

![Motaba'a: teacher-app screens above parent-app screens](screenshots/2-motabaa-poster.jpg)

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

| | |
| --- | --- |
| ![Teacher dashboard](screenshots/1-teacher-dashboard.jpg) | ![QR attendance](screenshots/3-qr-attendance.jpg) |
| Teacher dashboard | QR attendance |
| ![Student profile](screenshots/4-student-profile.jpg) | |
| Student profile with attendance, grades and payments | |

## Architecture

- Two Flutter applications (teacher and parent) plus a web surface, sharing one backend and one data model.
- Firebase for the backend: Authentication, Cloud Firestore, Cloud Functions, Cloud Storage and Cloud Messaging.
- Clean Architecture with a feature-first layout, so features stay separate and the codebase stays readable as it grows.
- A multi-tenant data model that isolates each centre's data, with role-based access control for owner, teacher, assistant and parent.
- Reporting layer that generates PDF documents for attendance and financial records, and Excel-based bulk import for onboarding a centre's existing student list.

## Built with

Flutter, Dart, Firebase Authentication, Cloud Firestore, Cloud Functions, Cloud Storage, Cloud Messaging, Crashlytics

## Status

Commercial product, in use by paying tutoring centres. Source is private; a walkthrough and a demo can be arranged on request.

## Contact

momenelsesyy@gmail.com | [Portfolio](https://momenelsesy.github.io/) | [LinkedIn](https://www.linkedin.com/in/momen-elsisi)

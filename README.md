# UniGate: University Management System

**Graduation project · Delta Technological University, Egypt · June 2026**<br>
**Grade: Excellent (94.85%)**

UniGate is a university management system built by a team as our graduation project. It brings the university's academic work into one web application with a single REST API and a relational database behind it: admission, student records, course registration, course content, assignments, exams and results, schedules, student requests, tuition payments and news.

The system serves three portals, each with its own role and permissions: the **Student** portal, the **Student Affairs** portal and the **Instructor** portal, plus an admission application flow for new applicants.

This repository is a showcase, not the source code. The original project is private because it holds real configuration and data, so this README documents the system and the backend I built for it.

---

## My contribution

I was the backend developer on the team. I built the entire backend behind the Student dashboard: the API, the services and business logic, and the SQL Server database behind it.

| Part | What I built |
| --- | --- |
| **ASP.NET Core Web API** | The controllers and endpoints the Student side runs on: profile and academic info, profile photo, courses and course content, course registration, exams, results, schedule, requests and admission status. Role-based authorization, validation and consistent HTTP responses. |
| **Services and business logic** | The service layer behind those endpoints, built on a Unit of Work, a generic repository and the Specification pattern, with DTO mapping through AutoMapper. |
| **SQL Server database** | The relational schema in Entity Framework Core 8: entities, keys, relationships and constraints in fluent configurations and migrations, plus seed data for programs, semesters, students and file resources. |
| **File storage** | Cloudinary integration for profile photos, PDF documents and assignment files, with MIME type and size validation and cleanup of the previous file on update. |

---

## What the system does

- **Student portal**: profile and academic record, course registration and course content, online exams, results, weekly schedule, student requests (transcript, enrollment certificate, grade review, deferral), admission status and news.
- **Student Affairs portal**: student records with search, filters and pagination; student requests review; course registration management; admission application review; adding students and instructors.
- **Instructor portal**: courses, lectures and materials, assignments and grading, exams and questions.
- **Admission**: an applicant submits documents and department preferences online and tracks the application status.

---

## How the system is built

The front end is an Angular application (Angular 21, PrimeNG, Tailwind CSS, TanStack Query) that talks to the API over JSON with a JWT bearer token. The back end is a .NET 8 solution split into four projects, so each layer depends only on the one below it:

```
UniGateSolution/
├── Core/
│   ├── DomainLayer/              entities, enums, repository interfaces
│   ├── ServiceAbstractionLayer/  service interfaces and IServiceManager
│   └── ServiceLayer/             business logic, specifications, mapping profiles
├── Infrastructure/
│   ├── PresentationLayer/        API controllers
│   └── PresistenceLayer/         DbContext, EF configurations, migrations, repositories, seeding
├── Shared/                       data transfer objects (DTOs)
└── UniGate/                      ASP.NET Core host: Program.cs, middleware, service registration
```

```
+---------------------------------------------------------------+
|  Angular front end  (Student, Student Affairs, Instructor)    |
+-------------------------------+-------------------------------+
                                |  HTTPS / JSON  +  JWT bearer token
+-------------------------------v-------------------------------+
|  ASP.NET Core 8 Web API                                       |
|                                                               |
|   Controllers  -->  IServiceManager  -->  Services            |
|                                                               |
|   ASP.NET Core Identity + JWT      DTOs + AutoMapper          |
+-------------------------------+-------------------------------+
                                |  Unit of Work / Repository / Specifications
+-------------------------------v-------------------------------+
|  Entity Framework Core 8  -->  SQL Server                     |
+---------------------------------------------------------------+
              |
              +-->  Cloudinary  (photos, PDFs, assignment files)
```

**Request flow**

1. A user signs in with email or national ID. ASP.NET Core Identity checks the password and the API returns a signed JWT.
2. The Angular HTTP interceptor attaches that token to every later request. The JWT bearer middleware validates it, and `[Authorize(Roles = ...)]` decides which role may reach each endpoint.
3. A controller validates the request and calls the service layer through `IServiceManager`; controllers never touch the database directly.
4. The service applies the business rules and queries through the Unit of Work, using a Specification class that states the filter and every related table to load.
5. Results are projected into DTOs and returned as JSON; business errors are thrown as `ApiException` and rendered by one exception-handling middleware as a consistent error response.

### Patterns worth mentioning

- **Specification pattern.** Every query is a specification class with its criteria and includes. Eager loading is explicit, no query logic sits inside a service, and the same specification is reused wherever that query is needed.
- **Unit of Work and generic repository.** One generic repository per entity type, created on demand by the Unit of Work, and a single `SaveChangesAsync` per request.
- **Service manager facade.** Controllers depend on `IServiceManager` only; individual services are resolved lazily behind it.
- **DTO boundary.** Requests and responses use dedicated DTOs mapped with AutoMapper; entities never leave the API.
- **Central error handling.** A custom exception middleware turns domain exceptions into the right HTTP status with one response shape.
- **Seed data on startup.** Programs, semesters, students and file resources are loaded from JSON seed files on first run.

---

## Authentication and roles

- ASP.NET Core Identity with `ApplicationUser` extending `IdentityUser`, and a separate identity DbContext.
- JWT bearer tokens carrying the user's roles; login accepts an email address or a national ID.
- Roles: **Student**, **Applicant** (first-year students not yet enrolled), **Instructor**, **Staff** (student affairs) and **Admin**. A new student's role follows the academic year.
- Endpoints are authorized by role, so the same API serves the student portal, the student affairs portal and the instructor portal without mixing their permissions.

---

## The Student side (backend)

What the Student portal calls, and what I built behind it:

- **Profile and academic info**: read and update the student's own profile, and read academic info (faculty, program, department, academic year, semester).
- **Profile photo**: upload a photo, stored on Cloudinary and resized to a square face crop; the previous photo is deleted.
- **Courses**: available courses, registered courses, course content (lectures, slides, e-books, videos), register, confirm and remove a course.
- **Exams**: available exams, start an exam, resume the current attempt, submit answers, and see results. Multiple-choice answers are graded automatically; written answers are graded by the instructor.
- **Results**: the student's results across the four academic years.
- **Schedule**: the weekly schedule for a semester and year, and a downloadable PDF of it.
- **Requests**: submit a request (transcript, enrollment certificate, grade review, deferral), list personal requests and cancel one.
- **Admission**: submit an admission application and check its status by national ID.
- **News**: read the university news feed.

---

## Database

SQL Server, modelled in Entity Framework Core 8 with fluent configurations and migrations.

- **People and identity:** `ApplicationUser`, `Student`, `Instructor`, `StaffMember`, `StudentNote`.
- **Academic structure:** `Faculty`, `Program`, `Department`, `Course`, `CourseContent`, `ScheduleSlot`, `Semester`.
- **Study:** `StudentCourse` (enrollment and final grade), `Assignment`, `AssignmentSubmission`, `Exam`, `ExamQuestion`, `ExamOption`, `ExamResult`, `StudentAnswer`, `StudentResult`.
- **Administration:** `StudentRequest`, `AdmissionApplication`, `ApplicationDepartmentChoice`, `TuitionPayment`, `News`, `FileResource`.

The `Student` entity, for example, is configured with a 20-character student number, a 14-character national ID, a 200-character full name, a single-character gender, a 15-character phone, and required links to the current program and current semester plus an optional photo file.

---

## Files and media (Cloudinary)

Uploads go to Cloudinary and are served back from its secure URLs; the API only stores the URL and the Cloudinary public ID.

- **Images**: JPEG, PNG and WebP up to 5 MB, stored at 800×800 with a face-fill crop.
- **Documents**: PDF up to 10 MB.
- **Assignment files**: PDF, DOC and DOCX up to 20 MB.

Every upload is checked for MIME type and size before it reaches Cloudinary, public IDs are derived from the student's national ID or the assignment, and updating a file deletes the previous one.

---

## Screenshots

All screenshots are from the deployed application.

### Sign in and admission

![Sign-in page](docs/screenshots/01-login.png)
*Sign-in page: students sign in with their email or national ID.*

![Admission application](docs/screenshots/02-admission-application.png)
*Admission application: an applicant uploads the required documents and orders department choices.*

### Student portal

![Student dashboard](docs/screenshots/06-student-dashboard.png)
*Student dashboard: the entry point to every student service.*

![Student profile](docs/screenshots/11-student-profile.png)
*Student profile: personal, academic and enrollment data.*

![Course registration](docs/screenshots/07-student-course-registration.png)
*Course registration: available courses with their credit hours and price, and the selected list.*

![Student courses](docs/screenshots/10-student-courses.png)
*Student courses: the courses the student is enrolled in, with access to their content.*

![Student exams](docs/screenshots/12-student-exams.png)
*Online exams: scheduled quizzes with their time window and duration.*

![Student results](docs/screenshots/08-student-results.png)
*Results: total average, overall grade and results per academic year.*

![Student requests](docs/screenshots/09-student-requests.png)
*Student requests: submit a request to student affairs and follow its status.*

### Student Affairs portal

![Student Affairs students](docs/screenshots/03-student-affairs-students.png)
*Student management: search, filters and the student list.*

![Student Affairs course registration](docs/screenshots/04-student-affairs-course-registration.png)
*Course registration management: registered students and their course counts.*

### Instructor portal

![Instructor dashboard](docs/screenshots/05-instructor-dashboard.png)
*Instructor dashboard: the instructor's courses with student, submission and exam counts.*

---

## Team

UniGate was a team graduation project at Delta Technological University. My role was the backend behind the Student dashboard: the ASP.NET Core Web API, the services and business logic, and the SQL Server database.

---

## Contact

**Alzahraa Hazem Aql**
Backend developer · ASP.NET Core & C#
zahraahazem736@gmail.com · [LinkedIn](https://www.linkedin.com/in/alzahraa-hazem-6287ba264/) · [GitHub](https://github.com/Alzahraahazem)

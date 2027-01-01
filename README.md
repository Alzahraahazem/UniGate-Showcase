# UniGate: University Management System

**Graduation project · Delta Technological University, Egypt · June 2026**<br>
**Grade: Excellent (94.85%)**

UniGate is a university management system built by a team as our graduation project. It brings the university's day-to-day academic work into one web application, backed by a single REST API and a relational database.

This repository is a showcase, not the source code. The original project is private because it holds real configuration and data, so this README documents what the system does, how it is put together, and exactly what I built.

---

## My contribution

I was the backend developer on the team and owned three parts end to end:

| Part | What I built |
| --- | --- |
| **ASP.NET Core Web API** | The REST API the application runs on: controllers, request/response models, validation, business logic and the authentication pipeline. |
| **SQL Server database** | The relational schema: entities, keys, relationships and constraints, implemented with Entity Framework Core and kept in sync with migrations. |
| **The Student side** | The complete student-facing application, end to end: the student dashboard and all of its screens and flows, with the API endpoints, business rules and database queries behind them. |

---

## How it works

```
+---------------------------------------------------------------+
|  Client  (web front end)                                      |
+-------------------------------+-------------------------------+
                                |  HTTPS / JSON  +  JWT bearer token
+-------------------------------v-------------------------------+
|  ASP.NET Core Web API                                         |
|                                                               |
|   Controllers  -->  Business logic  -->  Data access          |
|                                                               |
|   ASP.NET Core Identity + JWT      DTOs and validation        |
+-------------------------------+-------------------------------+
                                |  Entity Framework Core
+-------------------------------v-------------------------------+
|  SQL Server  (relational schema, migrations)                  |
+---------------------------------------------------------------+
```

**Request flow**

1. A user signs in. ASP.NET Core Identity verifies the credentials and the API returns a signed JWT.
2. Every later request carries that token. The JWT authentication middleware validates it and checks the user's role before the request reaches a controller.
3. The controller validates the incoming request, calls the business layer, and returns a response model, never a database entity.
4. The business layer applies the rules for the module and reads or writes through Entity Framework Core.
5. EF Core maps the result to the SQL Server schema, which is versioned by migrations.

**Layers**

- **API layer**: controllers, routing, model validation and authentication/authorisation.
- **Business layer**: the rules for each module, kept out of the controllers.
- **Data layer**: Entity Framework Core `DbContext`, entity configuration and migrations against SQL Server.
- **Database**: SQL Server, with relationships and constraints enforced in the schema itself.

---

## The Student side

UniGate serves several sides of the university. The **Student side** is the student-facing application: the student dashboard and every screen and flow in it. I built that side end to end, from the database tables through the API to the screens the student uses.

---

## Technical decisions worth mentioning

- **API-first.** The front end talks to the system only through the REST API, so the same API can serve other clients without changes.
- **Stateless authentication.** ASP.NET Core Identity handles users and password hashing; JWT makes each request self-contained, so the API does not keep session state.
- **Schema owned by code.** The database is defined in EF Core and changed through migrations, so the schema is reviewable and reproducible.
- **DTOs at the boundary.** Requests and responses use dedicated models instead of database entities, which keeps validation explicit and avoids leaking the schema.
- **Rules in one place.** Business logic lives in a service layer rather than in controllers, so the same rule is applied wherever it is called.

---

## Screenshots

> **Screenshots to be added.** This section is reserved for UI screenshots of the Student dashboard and the API documentation. Nothing is shown here yet.

---

## Team

UniGate was a team graduation project at Delta Technological University. My role was backend: the ASP.NET Core Web API, the SQL Server database, and the entire Student side of the application.

---

## Contact

**Alzahraa Hazem Aql**
Backend developer · ASP.NET Core & C#
zahraahazem736@gmail.com · [LinkedIn](https://www.linkedin.com/in/alzahraa-hazem-6287ba264/) · [GitHub](https://github.com/Alzahraahazem)

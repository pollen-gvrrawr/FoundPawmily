# FoundPawmily

A pet adoption website where visitors can browse dogs and cats up for adoption, view each pet's profile, and apply to adopt or volunteer. Staff manage pets, applications, and users from an admin dashboard with charts, activity logs, and PDF reports.

Built as a solo school project with ASP.NET MVC 5 and MySQL.

## Features

**For visitors**
- Browse adoptable dogs and cats, and open a profile for each pet (breed, age, size, location, and health status such as vaccinated, dewormed, spayed or neutered)
- Submit an adoption application or a volunteer application
- Sign up and sign in, then view and update your profile and password

**For admins and staff**
- Dashboard with summary counts and Chart.js charts for pets, adoptions, and volunteers
- Tables for pets, adoptions, volunteers, and users, with search and sorting (DataTables)
- Archive records instead of deleting them
- Change user roles
- Activity log of actions taken in the system
- Export adoption, volunteer, and pet reports as PDF (pdfmake)

**Security**
- Passwords hashed with BCrypt
- Session-based sign-in with roles; dashboard pages redirect to sign-in when there is no session

## Tech stack

| Layer | Technology |
| --- | --- |
| Back end | C#, ASP.NET MVC 5 (.NET Framework 4.8) |
| Data access | Entity Framework 6 with MySQL Connector/NET |
| Database | MySQL |
| Front end | Razor views, AngularJS, Tailwind CSS with DaisyUI, Bootstrap |
| Libraries | BCrypt.Net-Next, Chart.js, DataTables, pdfmake, Swiper |

## Project structure

```
FoundPawmily/
├── Controllers/        HomeController, MainController (pages and JSON endpoints)
├── Models/             Entity models (pets, adoptions, volunteers, users, logs)
│   ├── Context/        Entity Framework DbContext
│   └── Maps/           Table mappings
├── Views/Main/         Public pages, forms, dashboard, and admin tables
├── Scripts/Main/       AngularJS module, controller, and service
└── Content/            Stylesheets, fonts, and pet images
```

## Running locally

1. Install Visual Studio (with the ASP.NET workload), MySQL Server, and Node.js.
2. Create a MySQL database named `foundpawmily_db` with the tables used in `Models/`.
3. Update the `foundpawmily_db` connection string in `FoundPawmily/Web.config` if your MySQL user or password differs.
4. Open `FoundPawmily.sln` in Visual Studio. NuGet packages restore on build.
5. Run `npm install` in the repository root to install Tailwind CSS and DaisyUI.
6. Press F5 to run the site.

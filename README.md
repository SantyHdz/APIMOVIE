# API.J.Movies – Movies REST API

REST API for managing movies, built with ASP.NET Core as assignment 4 of a web applications and services course.

## Tech stack

- C# and ASP.NET Core Web API
- Database migrations
- Layered structure: controllers, services, repository, data access layer (DAL) and mappers

## Project structure

- `Controllers`: API endpoints
- `Services`: business logic
- `Repository` and `DAL`: data access
- `MoviesMapper`: mapping between entities and models
- `Migrations`: database schema

## Run locally

```bash
git clone https://github.com/SantyHdz/APIMOVIE.git
cd APIMOVIE/API.J.Movies
dotnet run
```

Configure the database connection string in `appsettings.json` first.

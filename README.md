# JokesWebApp

JokesWebApp is an ASP.NET Core MVC application for browsing and managing joke question-and-answer records. It uses ASP.NET Core Identity for accounts and Entity Framework Core with SQL Server for persistence.

## Features

- List and view joke records.
- Create, edit, and delete joke records.
- ASP.NET Core Identity account support.
- SQL Server persistence through Entity Framework Core migrations.

## Technology stack

- ASP.NET Core 3.1 MVC and Razor Pages
- ASP.NET Core Identity 3.1
- Entity Framework Core 3.1 with SQL Server
- C#

## Prerequisites

- .NET Core 3.1 SDK
- A SQL Server instance, including LocalDB on Windows
- EF Core command-line tools compatible with EF Core 3.1 for applying migrations

This project targets .NET Core 3.1, which is out of support. Use it as a legacy or learning project and review its runtime requirements before deployment.

## Setup

1. Clone the repository and restore its packages:

   ```bash
   git clone https://github.com/usman-idris/JokesWebApp.git
   cd JokesWebApp
   dotnet restore JokesWebApp.sln
   ```

2. Configure the `ConnectionStrings:DefaultConnection` setting for your SQL Server instance. Keep credentials out of tracked files. For local development, you can store it with User Secrets:

   ```bash
   dotnet user-secrets set "ConnectionStrings:DefaultConnection" "<your SQL Server connection string>" --project JokesWebApp/JokesWebApp.csproj
   ```

3. Apply the included database migrations:

   ```bash
   dotnet ef database update --project JokesWebApp/JokesWebApp.csproj
   ```

4. Start the application:

   ```bash
   dotnet run --project JokesWebApp/JokesWebApp.csproj
   ```

Open the local URL printed by the ASP.NET Core host.

## Account confirmation

The Identity configuration requires confirmed accounts for sign-in. Configure an account-confirmation flow suitable for your environment before relying on user registration.

## Project structure

- `JokesWebApp/Controllers/JokesController.cs`: joke record actions.
- `JokesWebApp/Models/Joke.cs`: joke record model.
- `JokesWebApp/Data/ApplicationDbContext.cs`: Identity and joke database context.
- `JokesWebApp/Data/Migrations/`: Entity Framework Core migrations.
- `JokesWebApp/Views/`: MVC and Identity views.


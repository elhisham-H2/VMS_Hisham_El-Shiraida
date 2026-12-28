# Vehicle Management System

A web app for keeping track of vehicles: add, view, edit & delete them, filter by type & search by price.

Built with ASP.NET Core MVC (.NET 8) & Entity Framework Core as a Sheridan College course project.

## Features

- Full list of vehicles with details, edit & delete pages
- Filter by type: truck, sedan, van, SUV or coupe
- Price search that shows everything above an amount, highest first
- Checks on every form, such as a year from 1990 to 2027 & a price from $1 to $500,000

## Run it

You need the [.NET 8 SDK](https://dotnet.microsoft.com/download) or newer.

```bash
dotnet run
```

Then open http://localhost:5194.

On macOS & Linux it uses the SQLite file in this repo, which has sample vehicles. On Windows it uses SQL Server LocalDB, so create the database first:

```bash
dotnet tool install --global dotnet-ef
dotnet ef database update
```

## Where things are

| Folder | What it holds |
| :--- | :--- |
| `Controllers/` | Pages & actions |
| `Models/` | The vehicle, its types & its rules |
| `Data/` | Database setup |
| `Migrations/` | Database changes |
| `Views/` | Page layouts |

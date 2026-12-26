# Farm API

![.NET 8](https://img.shields.io/badge/.NET%208-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![Entity Framework Core](https://img.shields.io/badge/EF%20Core-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white) ![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=flat-square&logo=swagger&logoColor=white)

A C# Web API for managing the operational data of a farm, built with ASP.NET Core and Entity Framework Core.

## Features

- Animal management
- Crop management
- Employee management
- Equipment management

## Getting started

Install the .NET 8 SDK and SQL Server.

```bash
git clone https://github.com/VladiHack/FarmAPI.git
cd FarmAPI/Farm/FarmAPI
dotnet restore
```

Configure `ConnectionStrings:DefaultConnection` for your own local SQL Server instance. Keep passwords outside the repository. Review the database migrations before applying them to a development database.

```bash
dotnet run
```

In Development mode, open `/swagger/index.html` on the local server to browse and try the API endpoints.

## Project structure

| Directory | Purpose |
| --- | --- |
| `Controllers/` | HTTP endpoints |
| `Services/` | Domain services |
| `DTO/` | Data transfer objects |
| `Models/` | Entity classes and database context |
| `AutoMapper/` | Mapping profiles |
| `Migrations/` | Database migrations |


---

[More projects by Vladimir Boychev](https://github.com/VladiHack)

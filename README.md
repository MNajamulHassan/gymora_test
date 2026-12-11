# 🏋️ Gymora: multi-tenant gym management (ASP.NET Core MVC)

**One app, many gyms.** Gymora lets each gym run its members, membership plans and trainers in its own tenant, with role-based portals for owners, front desk, trainers and members.

<p align="center">
  <img alt=".NET 10" src="https://img.shields.io/badge/.NET-10-512BD4?style=for-the-badge&logo=dotnet&logoColor=white&labelColor=1B1530">
  &nbsp;
  <img alt="ASP.NET Core MVC" src="https://img.shields.io/badge/ASP.NET%20Core-MVC-512BD4?style=for-the-badge&labelColor=1B1530">
  &nbsp;
  <img alt="EF Core" src="https://img.shields.io/badge/EF%20Core-SQL%20Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white&labelColor=1B1530">
  &nbsp;
  <img alt="Identity" src="https://img.shields.io/badge/auth-ASP.NET%20Identity-512BD4?style=for-the-badge&labelColor=1B1530">
</p>

## Features

| | |
|---|---|
| 🏢 **Multi-tenant** | Every gym is a `Tenant` (name, subdomain, status, grace period), and users belong to one tenant |
| 👥 **Five roles** | SuperAdmin, GymOwner, Receptionist, Trainer and Member, through ASP.NET Identity |
| 🧾 **Members** | Create, edit, view and list members, with their plans |
| 💳 **Membership plans** | Define and manage plans per gym |
| 🧑‍🏫 **Trainers** | Manage the trainer roster |
| 📊 **Dashboards** | An admin dashboard, plus a separate **Member portal** area with a profile editor |
| 🧱 **Clean layering** | Controllers → services (`IMemberService`, `IPlanService`) → EF Core `ApplicationDbContext` |

## Architecture

```mermaid
flowchart LR
  B[Browser] --> C[MVC controllers<br/>Auth · Dashboard · Member · Plan · Trainer]
  B --> A[Member area<br/>Portal]
  C --> S[Services<br/>MemberService · PlanService]
  A --> S
  S --> D[(EF Core<br/>SQL Server)]
  C --> I[ASP.NET Identity<br/>roles per tenant]
  I --> D
```

## Run it

Requires the **.NET 10 SDK** and **SQL Server LocalDB** (installed with Visual Studio), or change `ConnectionStrings:DefaultConnection` in `appsettings.json`.

```bash
cd Gymora
dotnet tool install --global dotnet-ef   # once
dotnet ef database update
dotnet run
```

Roles and sample data are seeded on first run (`Data/SeedData.cs`).

## Project layout

```
Gymora/
├── Controllers/        # Auth, Dashboard, Member, Plan, Trainer, Error
├── Areas/Member/       # member self-service portal
├── Services/           # business logic behind interfaces
├── Data/               # DbContext, entities, seed data
├── Models/ViewModels/  # form and list models per feature
├── Views/              # Razor views
└── Migrations/         # EF Core migrations
```

## Team

[Muhammad Najam-ul-Hassan](https://github.com/MNajamulHassan) · [Alrayyan Umar](https://github.com/Alrayyanumar56) · [Shaheer Muzaffar](https://github.com/shaheermuzaffar56)

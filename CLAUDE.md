# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**StudioCG** is an ASP.NET Core MVC application (.NET 9.0) for Italian accounting professionals (commercialisti). It manages clients, billing mandates, periodic activities, budget tracking, document generation, and dynamic user-configurable data pages. The UI and domain language are in **Italian**.

## Common Commands

```bash
# Build & run
dotnet build
dotnet run
dotnet publish -c Release -o publish

# Entity Framework migrations
dotnet ef migrations add <MigrationName>
dotnet ef database update
dotnet ef database drop
```

No unit test project exists in this repository.

**Helper scripts in the root:**
- `commit.bat` — git add + commit + push
- `deploy-full.ps1` — full deploy with DB restore to production
- `deploy-update.ps1` — update existing deployment
- `t.bat` — terminate the running application process

## Architecture

Standard **ASP.NET Core MVC** pattern:

- `Controllers/` — 14 controllers handling HTTP requests; `AmministrazioneController` (189KB) is the largest, covering the entire billing subsystem
- `Models/` — Domain entities grouped by feature area (`Fatturazione/`, `Entita/`, `BudgetStudio/`, `Documenti/`, `AttivitaPeriodiche/`) plus `ViewModels/`
- `Views/` — Razor views per controller folder; shared layout in `Views/Shared/`
- `Services/` — Business logic layer (see below)
- `Data/ApplicationDbContext.cs` — 30+ DbSets; single EF Core context for the whole app
- `Migrations/` — EF Core migration history

### Services

| Service | Responsibility |
|---|---|
| `AuthService` | Validate credentials, track last login |
| `PasswordService` | SHA-256 password hashing |
| `PermissionService` | Per-user, per-page permission checks; builds dynamic menus |
| `MenuService` | Constructs hierarchical menu from DB based on user permissions |
| `DocumentoGeneratorService` | PDF generation via QuestPDF from templates/clauses |
| `FormulaCalculatorService` | Evaluates formula expressions referencing dynamic field values |

### Key Subsystems

**Billing (Fatturazione)** — The most complex subsystem. Mandates (`MandatoCliente`) drive billing cycles (monthly/bimonthly/quarterly/semestral/annual). Deadlines (`ScadenzaFatturazione`) follow a state machine: `Aperta → Proforma → Fatturata`. Collections (`IncassoFattura`) can be partial and split among professionals (`IncassoProfessionista`). See `FATTURAZIONE_LOGICA.md` for the full specification.

**Dynamic Pages** — Admins can create arbitrary data-collection pages via `DynamicPage` / `DynamicField` entities. The system auto-generates CRUD UIs and enforces per-user permissions without any code changes.

**Permissions & Menu** — Everything behind login is gated by `PermissionService`. Menu items are DB-driven and filtered per user. The `[AdminOnly]` filter attribute restricts admin-only actions.

**Activities** — Annual activities (`AttivitaAnnuale`) and periodic activities (`AttivitaPeriodiche`) are assigned to clients; each activity type (`AttivitaTipo`) can have custom dynamic fields.

**Document Generation** — `DocumentoGeneratorService` assembles templates and clauses into PDFs (QuestPDF). Excel export uses EPPlus / ClosedXML.

## Configuration

**Connection string** (local dev, `appsettings.json`):
```
Server=.\SQLEXPRESS;Database=StudioCG;Trusted_Connection=True;MultipleActiveResultSets=true;TrustServerCertificate=True
```

**Authentication:** Cookie-based, 30-minute idle timeout, 8-hour sliding expiration. Default admin credentials (local dev only): `admin` / `123456`.

**Culture:** `it-IT` throughout — decimal separator is a comma, dates are `dd/MM/yyyy`. All user-visible text is in Italian.

**Dev ports:** HTTP `5252`, HTTPS `7057` (IIS Express via `launchSettings.json`).

## Conventions

- All entity and view names are in Italian (e.g. `Fatturazione`, `Clienti`, `Attivita`).
- ViewModels live in `Models/ViewModels/` and are passed to views; domain entities are not used directly in complex views.
- Feature documentation lives in the root `.md` files — read `FATTURAZIONE_LOGICA.md` before touching billing, and `DOCUMENTAZIONE.md` for the permissions/menu/dynamic-pages system.
- `ApplicationDbContext` is the single source of truth for the schema; always add new entities there and create a migration.
- EPPlus license is set to `NonCommercialPersonal` in `Program.cs`; do not change this.

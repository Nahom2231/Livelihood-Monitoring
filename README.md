# 📊 Livelihood Monitoring System — Enterprise Beneficiary & Economic Case Management

[![.NET](https://img.shields.io/badge/.NET-Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![ASP.NET Core Web API](https://img.shields.io/badge/ASP.NET%20Core-Web%20API-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://learn.microsoft.com/aspnet/core)
[![Angular](https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white)](https://angular.dev/)
[![CQRS & Clean Architecture](https://img.shields.io/badge/Architecture-CQRS%20%2F%20Clean-blue?style=for-the-badge)](https://learn.microsoft.com/azure/architecture/patterns/cqrs)
[![CI](https://github.com/Nahom2231/Livelihood-Monitoring/actions/workflows/ci.yml/badge.svg)](https://github.com/Nahom2231/Livelihood-Monitoring/actions)
[![Entity Framework Core](https://img.shields.io/badge/EF%20Core-Database-316192?style=for-the-badge&logo=postgresql&logoColor=white)](https://learn.microsoft.com/ef/core/)

**Livelihood Monitoring System** is an enterprise-grade full-stack platform built to monitor, evaluate, and accelerate socioeconomic empowerment initiatives. Designed using **ASP.NET Core Clean Architecture with CQRS** and a modern **Angular client**, the system manages beneficiary profiles, tracks micro-enterprise financial transactions, sets business goals, and delivers analytical reporting for NGO field officers and program supervisors.

---

## 🌟 Key Capabilities

### 1. 👥 Beneficiary Profiling & Tracking
- Comprehensive lifecycle tracking from initial enrollment to economic self-reliance.
- Demographics, skills assessment, vulnerability indices, and household data.

### 2. 📈 Micro-Enterprise Business Planning & Goals
- SMART goal setting for micro-businesses (e.g., target revenue, inventory scaling, asset acquisition).
- Milestone checkpoints, goal status auditing, and progress tracking.

### 3. 💳 Business Financial Transactions
- Real-time ledger recording income, operating expenses, and net profit.
- Automated financial health summaries and trend calculations over customizable periods.

### 4. 🗂️ Case Management & Field Notes
- Granular field officer case notes with audit timestamps and follow-up flags.
- Action items and case escalation workflows.

### 5. 📚 Capacity Building & Learning Resources
- Repository of instructional guides, vocational training curricula, and modules.
- Beneficiary attendance and training certification logging.

### 6. 📊 Real-Time Analytics & Reporting
- Executive dashboard visualizing financial trends, beneficiary milestones, and program KPIs.
- Exportable reporting engine for donor compliance and program audits.

---

## 🏛️ System Architecture

```mermaid
graph TD
    Client["Angular Frontend Client<br/>(Standalone Components, Reactive Forms, Guards)"]
    API["ASP.NET Core Web API<br/>(Controllers, Middleware & Swagger)"]
    MediatR["Application Layer (MediatR / CQRS)<br/>Commands, Queries & Handlers"]
    Domain["Domain Layer<br/>Beneficiaries, Goals, Transactions, CaseNotes"]
    Infra["Infrastructure Layer<br/>(EF Core, JWT, PasswordHasher, Migrations)"]
    DB[("PostgreSQL / SQL Server Database")]

    Client -->|HTTPS / REST / JWT| API
    API -->|Dispatches Requests| MediatR
    MediatR -->|Enforces Business Rules| Domain
    MediatR -->|Queries & Persists via DbContext| Infra
    Infra -->|Data Operations| DB
```

The project strictly adheres to **Clean Architecture** combined with **CQRS (Command Query Responsibility Segregation)**:

```
LivelihoodMonitoring/
├── src/
│   ├── LivelihoodMonitoring.Domain/          # Core Domain: Entities, Enums, BaseAuditableEntity
│   │   ├── Entities/                        # BeneficiaryProfile, BusinessGoal, BusinessTransaction, CaseNote, User
│   │   └── Enums/                           # Domain status enums
│   │
│   ├── LivelihoodMonitoring.Application/     # CQRS Orchestration: Commands, Queries, Handlers, Interfaces
│   │   ├── Authentication/                  # Login commands & token generation
│   │   ├── Beneficiaries/                   # Profile commands, queries & financial summaries
│   │   ├── BusinessPlanning/                # Milestone creation & goal queries
│   │   ├── CaseManagement/                  # Field note commands & case queries
│   │   ├── Dashboard/                       # Financial trends & monitoring metrics
│   │   ├── LearningResources/               # Training resource management
│   │   ├── Reporting/                       # Data export queries
│   │   └── Transactions/                    # Income/expense syncing commands
│   │
│   ├── LivelihoodMonitoring.Infrastructure/  # Data Persistence & Services
│   │   ├── Persistence/                     # ApplicationDbContext, Model configurations, Data seeders
│   │   ├── Migrations/                      # Entity Framework Core migrations
│   │   └── Services/                        # JWT generator, Password hasher, CurrentUserService
│   │
│   └── LivelihoodMonitoring.WebApi/          # Presentation Layer: Controllers & API Endpoints
│       ├── Controller/                      # Auth, Beneficiaries, Dashboard, Reports, Transactions, etc.
│       └── Program.cs                       # DI registration, Middleware pipeline & Swagger
│
└── livelihood-client/                        # Frontend: Angular SPA with Standalone Components & TailwindCSS
```

---

## 🛠️ Tech Stack

- **Backend:** C#, .NET, ASP.NET Core Web API, Entity Framework Core, MediatR / CQRS pattern, JWT Bearer Authentication.
- **Frontend:** Angular, TypeScript, TailwindCSS, PostCSS, Reactive Forms, Component-driven UI.
- **Database:** PostgreSQL / SQL Server with automated EF Core migrations and initial seeding.
- **Security:** Argon2 / PBKDF2 Password Hashing, Role-Based Access Control (RBAC), Auditable Entities (`CreatedAt`, `LastModifiedBy`).

---

## 🚀 Getting Started

### Backend Setup

1. **Navigate to the repository root:**
   ```bash
   git clone https://github.com/Nahom2231/Livelihood-Monitoring.git
   cd Livelihood-Monitoring
   ```

2. **Restore dependencies & build:**
   ```bash
   dotnet restore
   dotnet build
   ```

3. **Configure Database Connection:**
   In `src/LivelihoodMonitoring.WebApi/appsettings.json`, update the database connection string:
   ```json
   "ConnectionStrings": {
     "DefaultConnection": "Server=localhost;Database=LivelihoodDb;Trusted_Connection=True;TrustServerCertificate=True;"
   }
   ```

4. **Apply Migrations and Seed Data:**
   ```bash
   dotnet ef database update --project src/LivelihoodMonitoring.Infrastructure --startup-project src/LivelihoodMonitoring.WebApi
   ```

5. **Run the API:**
   ```bash
   dotnet run --project src/LivelihoodMonitoring.WebApi
   ```
   Open Swagger UI at: `https://localhost:port/swagger`

---

### Frontend Client Setup

1. **Navigate to the client directory:**
   ```bash
   cd livelihood-client
   ```

2. **Install npm dependencies:**
   ```bash
   npm install
   ```

3. **Start the development server:**
   ```bash
   npm start
   ```
   Access the web application at `http://localhost:4200`.

---

## 👨‍💻 Author

**Nahom** — Full-Stack Software Developer  
- GitHub: [@Nahom2231](https://github.com/Nahom2231)  
- Email: [nahom0462@gmail.com](mailto:nahom0462@gmail.com)

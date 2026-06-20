<div align="center">

# Cliently

**CRM SaaS with built-in loyalty campaigns — multi-company platform built with Clean Architecture, .NET, and PostgreSQL.**

[![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?style=flat-square&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?style=flat-square&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Next.js](https://img.shields.io/badge/Next.js-15-000000?style=flat-square&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![Docker](https://img.shields.io/badge/Docker-ready-2496ED?style=flat-square&logo=docker&logoColor=white)](https://www.docker.com/)
[![CI/CD](https://img.shields.io/badge/CI%2FCD-GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)](https://github.com/features/actions)

</div>

---

## About

Cliently is a production-grade SaaS CRM that helps companies manage their customer base, track sales, and run loyalty campaigns — all from a single platform.

The system supports multiple companies with full data isolation. Each company goes through a guided onboarding flow and gets immediate access to clients, products, sales, automations, and loyalty management.

> This repository is a public showcase. The source code is proprietary and kept in a private repository.

---

## Key Features

- **Client management** — full customer lifecycle with history and profile
- **Sales tracking** — register sales by product, type, and customer with dashboard KPIs
- **Loyalty campaigns** — configurable rules engine: earn points on purchases, track balances, redeem rewards, and rank top customers
- **Automation workflows** — create and manage business automations triggered by sales events
- **Dashboard** — real-time summary of recent sales, top clients, and revenue metrics
- **Guided onboarding** — first-register flow to set up company and admin user in one step
- **Password security** — Argon2 hashing with custom salt

---

## Architecture
Cliently
├── Cliently.WebApi # REST API — controllers, DI, filters, auth attributes
├── Cliently.Application # Business logic — handlers, queries, repositories, domain
├── Cliently.Common # Cross-cutting — JWT, encryption, DB connection, validators
└── Cliently.Infrastructure # Infrastructure layer

Clean Architecture with a custom Handler pattern:
Request → Controller → IHandler → Handler → IRepository → PostgreSQL
↘ IQuery (read side)

Each domain module is fully self-contained:
LoyaltyCampaigns/
├── Domain/ LoyaltyCampaign.cs LoyaltyRules.cs ClientLoyaltyBalance.cs
├── Dtos/ LoyaltyCampaignDto.cs LoyaltyDashboardDto.cs LoyaltyRankingItemDto.cs
├── Handlers/ CreateCampaign/ FinishCampaign/ ProcessLoyalty/ RedeemReward/
├── Queries/ ILoyaltyQueries.cs LoyaltyQueries.cs
├── Repositories/ ILoyaltyRepository.cs LoyaltyRepository.cs
└── Services/ ILoyaltyService.cs LoyaltyService.cs

---
## Tech Stack
| Layer | Technology |
|---|---|
| API | ASP.NET Core 8, C# |
| ORM / Query | Dapper (raw SQL, no EF Core) |
| Database | PostgreSQL 16 |
| Frontend | Next.js 15, TypeScript |
| Auth | JWT + Argon2 password hashing |
| Containerization | Docker, Docker Compose |
| CI/CD | GitHub Actions → Docker Hub |
| Migrations | Versioned SQL scripts (v1.sql, v2.sql, ...) |
---
## Domain Modules
| Module | Responsibilities |
|---|---|
| `Companies` | Company registration and profile management |
| `Users` | User lifecycle — create, activate, deactivate |
| `Clients` | Customer management with full profile and history |
| `Products` | Product catalog management |
| `Sales` | Sale registration, by client, product, and type |
| `Automations` | Configurable workflow automations triggered by sales |
| `LoyaltyCampaigns` | Points rules, balance tracking, reward redemption, ranking |
| `Dashboard` | KPIs — recent sales, top clients, revenue summary |
| `FirstRegisters` | Guided company + admin onboarding in a single flow |
---
## Loyalty System
The loyalty engine is the platform's standout feature:
1. **Campaign creation** — define point rules (e.g. 1 point per $10 spent)
2. **Automatic processing** — points are calculated and credited on each sale
3. **Balance tracking** — per-client balance with full transaction history
4. **Reward redemption** — customers redeem points for configured rewards
5. **Ranking** — leaderboard of top customers by points balance
6. **Campaign closure** — finalize campaigns and snapshot results
---
## API Overview
POST /auth/login
POST /first-register

GET /clients
POST /clients
GET /clients/{id}

GET /products
POST /products

POST /sales
GET /sales

GET /automations
POST /automations
PUT /automations/{id}

POST /loyalty-campaigns
POST /loyalty-campaigns/{id}/process
POST /loyalty-campaigns/{id}/redeem
PUT /loyalty-campaigns/{id}/finish

GET /dashboard

---
## Contact
**Anderson Luiz de Almeida** — Backend Developer | .NET · Clean Architecture · Docker

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/anderson-luiz-almeida)
[![GitHub](https://img.shields.io/badge/GitHub-Profile-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/AndersonLuizdeAlmeid)

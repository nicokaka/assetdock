<a name="en"></a>
<div align="right">
  <strong>🇺🇸 English</strong> · <a href="#pt-br">🇧🇷 Português</a>
</div>

<div align="center">

# AssetDock

**Security-First, Multi-Tenant IT Asset Management (ITAM) Platform**

`Java 21` · `Spring Boot 3.5` · `React 19` · `TypeScript 5.9` · `PostgreSQL 17` · `Playwright`

[Backend Repository (`assetdock-api`)](https://github.com/nicokaka/assetdock-api) · [Frontend Repository (`assetdock-web`)](https://github.com/nicokaka/assetdock-web) · [Live Application](https://assetdock-web.vercel.app)

</div>

---

> **Portfolio Hub Repository:** This repository serves as the unified architectural overview connecting the open-source backend ([`assetdock-api`](https://github.com/nicokaka/assetdock-api)) and frontend ([`assetdock-web`](https://github.com/nicokaka/assetdock-web)) repositories.

---

## Why AssetDock Exists

IT asset management tools generally fall into two extremes: bloated legacy enterprise suites or fragile spreadsheets with no access control or auditability. Neither provides a fast, verifiable answer to the operational questions that matter during daily IT support and security audits: **who currently holds which hardware, when custody changed, and who authorized the transition.**

AssetDock bridges IT operations and Application Security — built from day one around strict tenant isolation, least-privilege RBAC, CSRF-protected browser sessions, and immutable audit logging.

---

## Architecture

```mermaid
flowchart LR
    subgraph Client ["AssetDock Web (React 19 + TypeScript + Vite 8)"]
        UI["Feature Modules\nAssets, Users, Assignments, Imports, Audit"]
        QC["TanStack Query Cache"]
        HTTP["HTTP Interceptor\nCookie Session + X-CSRF-Token"]
        UI --> QC --> HTTP
    end

    subgraph API ["AssetDock API (Java 21 + Spring Boot 3.5)"]
        SEC["Spring Security FilterChain\nSession/CSRF + M2M JWT + Rate Limiter"]
        DOM["8 Bounded Contexts\nAuth, Org, User, Catalog, Asset, Assignment, Importer, Audit"]
        SEC --> DOM
    end

    subgraph Data ["Persistence & Assurance"]
        DB[("PostgreSQL 17\nFlyway Migrations + Audit Logs")]
        TC["JUnit 5 + Testcontainers\n& Playwright E2E"]
    end

    HTTP -->|"HTTPS"| SEC
    DOM -->|"Tenant-Scoped Queries"| DB
    TC -.->|"Verifies"| API
    TC -.->|"Verifies"| Client
```

---

## Security & Multi-Tenancy Model

### Authentication Flows

| Client Type | Mechanism | Security Properties |
| :--- | :--- | :--- |
| **Web Workspace (Default)** | Server-side session cookie + CSRF token | `HttpOnly` session cookie (`assetdock_session`) paired with `X-CSRF-Token` header validation on state-changing requests. Zero tokens in `localStorage`. |
| **Machine-to-Machine (API)** | Signed JWT (`HMAC / HS256`) | `Authorization: Bearer <token>` scoped strictly to the caller's `organization_id`. |

### Five-Tier RBAC Matrix

| Role | Scope | Permissions |
| :--- | :--- | :--- |
| `SUPER_ADMIN` | Global | System-wide oversight and cross-tenant administration |
| `ORG_ADMIN` | Tenant | Manage users, roles, assets, and catalogs within the organization |
| `ASSET_MANAGER` | Tenant | Full asset lifecycle CRUD, check-in/check-out assignments, bulk CSV imports |
| `AUDITOR` | Tenant | Read-only access to immutable `audit_logs` and compliance history |
| `VIEWER` | Tenant | Read-only access to assets and reference catalogs |

### Implemented Hardening Controls

- **Shared-Schema Tenant Isolation:** Every business query and mutation is scoped by `organization_id` at the service layer; cross-tenant reads and writes are rejected regardless of client payload.
- **Abuse & Brute-Force Mitigation:** Failed-login tracking with account lockout, endpoint throttling, bounded queries, and strict CSV import validation (size, line count, and per-row error reporting).
- **Immutable Audit Trail:** Auth events, role changes, asset lifecycle transitions (`IN_STOCK`, `RETIRED`, `LOST`), assignments, and bulk imports are recorded with `organizationId`, `actorId`, `eventType`, and `timestamp`.
- **Sanitized Error Contract:** Standardized API errors follow **RFC 9457 (Problem Details)** without exposing stack traces or internal schema details.
- **Security Assurance Docs:** Threat model, trust boundaries, abuse cases, and ADRs maintained directly inside [`assetdock-api/docs/security/`](https://github.com/nicokaka/assetdock-api/tree/main/docs).

---

## Repositories & Stack

| Component | Repository | Key Stack |
| :--- | :--- | :--- |
| **Backend API** | [`nicokaka/assetdock-api`](https://github.com/nicokaka/assetdock-api) | Java 21, Spring Boot 3.5, Spring Security, PostgreSQL 17, Flyway, OpenAPI, JUnit 5 + Testcontainers |
| **Web Frontend** | [`nicokaka/assetdock-web`](https://github.com/nicokaka/assetdock-web) | React 19, TypeScript 5.9, Vite 8, Tailwind CSS 4, TanStack Query, Playwright E2E, EN/PT-BR i18n |
| **Live Demo** | [`assetdock-web.vercel.app`](https://assetdock-web.vercel.app) | Production deployment on Vercel |

---

<a name="pt-br"></a>
<div align="right">
  <a href="#en">🇺🇸 English</a> · <strong>🇧🇷 Português</strong>
</div>

## 🇧🇷 Português (PT-BR)

### Visão Geral

O **AssetDock** é uma plataforma multi-tenant de **Gestão de Ativos de TI (ITAM)** desenhada com foco em **AppSec desde a arquitetura**. Em vez de planilhas frágeis ou sistemas inchados, entrega controle completo de ciclo de vida de equipamentos, custódia (check-in/check-out), importação em lote via CSV e trilha de auditoria imutável.

### Principais Pilares Técnicos

- **Isolamento Multi-Tenant:** todas as consultas e mutações filtram por `organization_id` na camada de serviço, impedindo acesso entre organizações.
- **Autenticação Dupla:** sessões via cookies `HttpOnly` com proteção anti-CSRF (`X-CSRF-Token`) para a SPA web e JWT (`HS256`) para integrações máquina-a-máquina.
- **RBAC em 5 Papéis:** `SUPER_ADMIN`, `ORG_ADMIN`, `ASSET_MANAGER`, `AUDITOR` e `VIEWER`, validados no servidor.
- **Auditoria & Resiliência:** bloqueio por falhas de login, rate limiting por endpoint, tratamento padronizado via **RFC 9457** e migrações **Flyway** em **PostgreSQL 17**.
- **Qualidade & Testes:** suíte de integração com **Testcontainers** (PostgreSQL real) no backend e testes E2E com **Playwright** no frontend.

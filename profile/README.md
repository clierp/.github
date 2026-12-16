<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/clierp/.github/main/profile/assets/logo-horizontal-inverse.svg">
  <img alt="clierp" src="https://raw.githubusercontent.com/clierp/.github/main/profile/assets/logo-horizontal.svg">
</picture>

# `clierp` — CLI-First & Agent-First ERP Software Factory

Fábrica de software modular y *single-tenant* diseñada para desplegar micro-aplicaciones empresariales composables con contratos ejecutables en runtime, transacciones ACID y autorización **RBAC + ABAC** unificada para humanos, CLI y agentes IA.

## Arquitectura Base
- **Topología:** Monolito modular *single-tenant* con aislamiento estricto por *schema* PostgreSQL y consistencia transaccional (`TxContext` + `Inbox/Outbox`).
- **Contratos como SSOT:** Esquemas Zod v3.24+ con derivación automática hacia OpenAPI 3.1, SDKs tipados y esquemas estructurados para IA.
- **Despliegue Comercial:** Comercializado bajo la marca **[clapps.ai](https://clapps.ai)** (Cuenca, Ecuador).

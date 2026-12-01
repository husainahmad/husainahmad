# Ahmad Husain

**Senior Software Engineer | Engineering Manager | AI & Automation Engineer**

Software engineer and architect building enterprise applications, backend
systems, and software platforms. My core expertise is **Java, Golang, Spring Boot, microservices,
and system integration** — from mobile apps and enterprise platforms to restaurant ordering and
payment systems. I have led engineering teams and owned architecture across product, backend, and
DevOps. More recently I have been building **AI-based applications** with LLMs, Spring AI, MCP,
RAG, and AI agents.

Based in Indonesia.

**Currently:** building MCP-backed AI assistance and retention analytics for a multi-service POS
platform, connecting LLMs to real product, order and customer data through backend tools.

---

## Architecture at a Glance

POS Harmoni is a multi-service platform with clear runtime boundaries. Native clients and the
Vaadin dashboard talk only to the API gateway; the gateway routes to bounded contexts that own
their data. AI capabilities sit beside the core platform: the AI service calls MCP tools, and MCP
tools call the same REST services under the caller's identity and scope — with no direct database
access.

```mermaid
flowchart LR
  subgraph Clients
    Dashboard[Vaadin Dashboard]
    IPad[iPad Client]
    Android[Android Client]
    Desktop[Desktop Client]
  end

  Gateway[API Gateway<br/>routing · CORS · identity propagation]

  subgraph Core[Core services]
    Auth[Authentication<br/>users · roles · permissions]
    Menu[Menu<br/>catalogue · pricing · promotions]
    Order[Order<br/>orders · payments · reports]
    Customer[Customer<br/>identity · loyalty · retention]
  end

  subgraph AI[AI and assistants]
    AIService[AI Service<br/>stateless page assistant]
    MCP[MCP POS Server<br/>tool adapter · no datasource]
  end

  Dashboard --> Gateway
  IPad --> Gateway
  Android --> Gateway
  Desktop --> Gateway

  Gateway --> Auth
  Gateway --> Menu
  Gateway --> Order
  Gateway --> Customer
  Gateway --> AIService
  Gateway --> MCP

  AIService --> MCP
  MCP --> Menu
  MCP --> Order
  MCP --> Customer
```

### Bounded contexts and data ownership

| Component | Owns | Responsibility | Integrates with |
| --- | --- | --- | --- |
| [`gateway`](https://github.com/husainahmad/gateway) | No business data | Single entry point, routing, CORS and caller identity/scope propagation | All backend services |
| [`authentication`](https://github.com/husainahmad/authentication) | `db-harmoni-auth` | Login, JWT issuance/refresh, users, roles, permissions and scoped assignments | Gateway and downstream services |
| [`menu`](https://github.com/husainahmad/menu) | `db-harmoni-master` | Brand/chain/store hierarchy, catalogue, price tiers, promotions, tables and kitchen routing | Order service (validation/pricing), gateway |
| [`order`](https://github.com/husainahmad/order) | `db-harmoni-pos-transaction` | Order lifecycle, payments, settlement and sales reports, catalogue snapshots, idempotency | Menu, Customer (outbox), gateway |
| [`customer`](https://github.com/husainahmad/customer) | `db-harmoni-customer` | Customer identity, sessions/messages, loyalty, campaigns and retention analytics | Order (transaction events), WhatsApp adapter, gateway |
| [`mcp-pos-server`](https://github.com/husainahmad/mcp-pos-server) | No database | MCP tool adapter for catalogue, order, promotion, customer and report operations | Menu, order, customer, AI service |
| [`ai-service`](https://github.com/husainahmad/ai-service) | No database | Stateless page assistant; answers from supplied page context and MCP tool results | MCP POS server |
| [`dashboard`](https://github.com/husainahmad/dashboard) | No database | Server-side Vaadin operator UI for catalogue, organisation, promotions, customers, reports and RBAC | Gateway |
| [`ipad-order`](https://github.com/husainahmad/ipad-order) / [`android-order`](https://github.com/husainahmad/android-order) / [`desktop-order`](https://github.com/husainahmad/desktop-order) | No shared backend data | Native POS clients for ordering, payment and printing | Gateway |
| [`ai-order`](https://github.com/husainahmad/ai-order) | No shared backend data | Legacy AI chat ordering client; the backend chat path is retired | Customer service |

### Architecture principles

- **Bounded contexts own their data.** Each service has its own schema; there are no shared
  database tables across catalogue, orders, customers and access control.
- **Checkout is synchronous; customer growth is event-driven.** Order confirmation calls the menu
  service for basket validation and promotion pricing. After persistence, an outbox relay sends
  transaction events to the customer service for loyalty, retention and analytics.
- **Orders are idempotent and catalogue-priced.** Order creation is guarded by an idempotency key
  and a unique database constraint. Product names, SKU prices and promotion results are snapshotted
  at sale time.
- **Identity and scope follow the request.** The gateway propagates caller identity, roles,
  permissions and scopes; downstream services apply RBAC and data-scope rules.
- **AI is a consumer, not a source of truth.** The AI and MCP services own no data and never bypass
  the domain services. MCP tools reuse the same REST APIs and permission model.
- **Adapters where complexity warrants.** Authentication, customer, MCP and AI services use
  ports-and-adapters; menu and order keep layered boundaries with transport isolated from domain
  logic.

### Key request flows

```text
POS sale
Client -> Gateway -> Order
Order -> Menu: validate basket and calculate promotion price
Order -> order database: persist order, lines, snapshots and outbox
Order --outbox relay--> Customer: transaction event for loyalty and retention
```

```text
AI page assistant
Dashboard -> AI Service: question + current page context
AI Service -> MCP POS Server: tool call
MCP POS Server -> Menu / Order / Customer: existing REST APIs with caller identity and scope
AI Service -> Dashboard: grounded, stateless answer
```

### AI and MCP boundary

- The MCP server has **no datasource**; it adapts existing business services for LLM tool calls.
- MCP forwards `X-Username`, `X-Roles`, `X-Permissions` and `X-Scopes`, so existing RBAC and scope
  rules still apply.
- Read tools cap broad result sets; write tools require explicit confirmation before calling a
  downstream service.
- The page assistant is **stateless**: it receives page context with every request and keeps no
  conversation memory.
- Prices, orders and customer records remain authoritative in the domain services — never in the
  LLM or the assistant.

---

## Tech Stack

![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?logo=springboot&logoColor=white)
![Spring AI](https://img.shields.io/badge/Spring_AI-6DB33F?logo=spring&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white)
![Vaadin](https://img.shields.io/badge/Vaadin-00B4F0?logo=vaadin&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonaws&logoColor=white)
![GCP](https://img.shields.io/badge/GCP-4285F4?logo=googlecloud&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?logo=rabbitmq&logoColor=white)

- **Languages:** Java (EE/SE), Golang, Kotlin, PHP, JavaScript, C#
- **Frameworks:** Spring Boot, Spring MVC, Spring Security, Spring AI, Hibernate, MyBatis, JPA, Laravel
- **AI:** LLM integration, MCP, RAG, AI agents, tool calling, Ollama
- **Cloud & Infra:** AWS, GCP, Docker, Kubernetes, Jenkins, CI/CD
- **Databases:** PostgreSQL, MySQL, Oracle, SQL Server, MongoDB
- **Messaging & Caching:** RabbitMQ, Redis
- **Testing & Monitoring:** Mockito, JMeter, SonarQube, Datadog, TDD

---

## Featured Projects

### [POS Harmoni](https://github.com/husainahmad/dashboard) — POS Platform with MCP & Retention Analytics
An independent POS platform for restaurant operations: order management, menu management,
payments, promotions, customer retention, and reporting — with a stateless page assistant
powered by Spring AI and MCP tools.

- Built an **MCP tool service** that exposes catalog, order, promotion, customer and report
  operations to LLMs with gateway identity headers and scope forwarding.
- Added a **stateless page assistant** that answers using supplied page context and MCP results,
  without conversation memory or invented business data.
- Implemented **retention-first customer analytics**: segmentation, cohorts, campaign audiences,
  vouchers, WhatsApp opt-in and soft-deleted customer segments.
- Connected ordering, menu, promotion, customer and report services through REST APIs, with a
  transactional outbox for customer growth events.
- Kept explicit bounded contexts: ports-and-adapters in authentication, customer, MCP and AI
  services, and layered transport/domain boundaries in menu and order.
- Delivered through a Vaadin operator dashboard and native iPad, Android and desktop clients
  behind the gateway; the earlier AI chat ordering client remains as a separate legacy project.

**Technology:** Java, Spring Boot, Spring AI, MCP, LLMs, Vaadin, MyBatis, MySQL, REST APIs, Microservices, Transactional Outbox.

### [AI Medical Chatbot](https://github.com/husainahmad/ai-bot-medical) — Closed-Domain Assistant
A grounded medical-information chatbot built with **Vaadin, Spring Boot, and Spring AI**.

- Closed-domain grounding on a fixed set of approved pages — refuses to invent prices, clinics,
  doctors, or medical facts.
- Streaming replies with `@Push`, per-session conversation memory, and Markdown rendering.
- Replies in the user's language, including honest "I don't know" fallbacks.

---

## What I Care About

- **Practical architecture** — systems that fit how the business actually operates.
- **Clear boundaries** — domain code that knows nothing about frameworks or transport.
- **Reliability at scale** — observability, automation, and predictable deployments.
- **Honest systems** — services that fail loudly and document their limitations.

---

## GitHub Stats

![Ahmad's GitHub stats](https://github-readme-stats.vercel.app/api?username=husainahmad&show_icons=true&hide_title=true&count_private=true)
![Top languages](https://github-readme-stats.vercel.app/api/top-langs/?username=husainahmad&layout=compact&hide_title=true)

---

## Contact

Open to senior engineering, architecture, and consulting opportunities.

- Email: [husainahmad@gmail.com](mailto:husainahmad@gmail.com)
- LinkedIn: [ahmad-husain-5251248](https://www.linkedin.com/in/ahmad-husain-5251248)
- GitHub: [@husainahmad](https://github.com/husainahmad)

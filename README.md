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

- Built an **MCP tool gateway** that exposes catalog, order, promotion, customer and report
  operations to LLMs with gateway identity headers and scope forwarding.
- Added a **stateless page assistant** that answers using supplied page context and MCP results,
  without conversation memory or invented business data.
- Implemented **retention-first customer analytics**: segmentation, cohorts, campaign audiences,
  vouchers, WhatsApp opt-in and soft-deleted customer segments.
- Connected ordering, menu, promotion, customer and report services through REST APIs and MCP.
- Kept a clear hexagonal boundary: domain logic independent of frameworks, transport and AI providers.

The platform is split into independent Spring Boot services behind a single API gateway, with a
Vaadin operator dashboard and native iPad, Android, and desktop clients. The earlier AI chat
ordering client remains as a separate legacy project.

| Service | Responsibility |
| --- | --- |
| [`gateway`](https://github.com/husainahmad/gateway) | Single entry point, routing, CORS, JWT resource server |
| [`authentication`](https://github.com/husainahmad/authentication) | Users, roles, JWT issuance |
| [`order`](https://github.com/husainahmad/order) | Orders, payments, configuration, reporting |
| [`menu`](https://github.com/husainahmad/menu) | Menu, categories, products, SKUs, pricing tiers, promotions |
| [`customer`](https://github.com/husainahmad/customer) | Customers, sessions, loyalty, campaigns, retention analytics — Hexagonal Architecture |
| [`mcp-pos-server`](https://github.com/husainahmad/mcp-pos-server) | MCP tools for catalog, order, promotion, customer and report operations |
| [`ai-service`](https://github.com/husainahmad/ai-service) | Stateless dashboard page assistant over MCP |
| [`dashboard`](https://github.com/husainahmad/dashboard) | Operator UI (Vaadin) |
| [`ai-order`](https://github.com/husainahmad/ai-order) | Legacy AI chat ordering client (chat backend retired) |
| [`ipad-order`](https://github.com/husainahmad/ipad-order) / [`android-order`](https://github.com/husainahmad/android-order) / [`desktop-order`](https://github.com/husainahmad/desktop-order) | Native clients (Swift, Kotlin, C++/Qt) |

**Technology:** Java, Spring Boot, Spring AI, MCP, LLMs, Vaadin, MyBatis, MySQL, REST APIs, Microservices.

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

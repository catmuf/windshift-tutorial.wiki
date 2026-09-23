# Welcome to the Windshift Mastery Wiki 🚀

Welcome to the definitive, production-grade documentation wiki for **Windshift**—the modern, self-hosted work management platform engineered for engineering teams, product managers, quality engineers, and DevOps professionals.

Windshift combines the planning speed of backlogs and Kanban boards, the rigor of end-to-end test management, client-facing service portals, time tracking, an embedded wiki knowledge base, and autonomous AI coding agents—all hosted on your own infrastructure with total data sovereignty.

---

## 🏛️ Platform Architecture Overview

```mermaid
flowchart TB
    subgraph ClientLayer["Client & Access Layer"]
        Browser["Desktop Web UI\n(Svelte + Responsive SPA)"]
        Mobile["Mobile Web / PWA\n(/m touch-first + Push)"]
        CLI["ws CLI Tool\n(Developer Terminal Automation)"]
        ExtClient["Customer Portal Hub\n(External Stakeholders)"]
    end

    subgraph ServerLayer["Windshift Core Server (Go Binary / Container)"]
        HTTP["HTTP & Reverse Proxy Handler\n(Port 8080 / Context Path)"]
        AuthMiddleware["Security & Auth Engine\n(SSO, WebAuthn, Sessions, IP Binding)"]
        WorkEngine["Work Management Engine\n(Items, Fractional Indexing, Hierarchies)"]
        WorkflowEngine["Visual Workflow State Machine\n(Statuses, Category Mapping, Guards)"]
        CQLEngine["CQL Query Engine\n(Reactive Collections & Dynamic Views)"]
        TimeEngine["Time Tracking Engine\n(Timers, Projects, Invoicing Worklogs)"]
        TestEngine["Test Management Engine\n(Suites, Sets, Runs, Defect Links)"]
        PagesEngine["Knowledge Wiki Engine\n(Hierarchical Trees, Diagrams, Assets)"]
        AIService["AI Orchestration Hub\n(Plan, Decompose, Summarize, Chat)"]
        AgentDispatcher["Agent Studio Dispatcher\n(Task Assignment, Event Mentions)"]
        ExtismHost["Extism WASM Plugin Host\n(Sandboxed Custom Extensions)"]
    end

    subgraph StorageLayer["Data & Persistence Layer"]
        DB[("Database\nPostgreSQL (Production)\nor SQLite (Local/Edge)")]
        FileStore[("Attachment Store\n(/data/attachments)")]
    end

    subgraph ExternalServices["External Ecosystem & Agents"]
        LLM["LLM Providers\n(OpenAI, Anthropic, Gemini, Local Ollama)"]
        SCM["Git Repositories\n(GitHub, GitLab, Gitea, Bitbucket)"]
        Runners["windshift-runner Daemon\n(Isolated Docker Worker Hosts)"]
    end

    Browser --> HTTP
    Mobile --> HTTP
    CLI --> HTTP
    ExtClient --> HTTP

    HTTP --> AuthMiddleware
    AuthMiddleware --> WorkEngine
    AuthMiddleware --> WorkflowEngine
    AuthMiddleware --> CQLEngine
    AuthMiddleware --> TimeEngine
    AuthMiddleware --> TestEngine
    AuthMiddleware --> PagesEngine
    AuthMiddleware --> AIService
    AuthMiddleware --> AgentDispatcher
    AuthMiddleware --> ExtismHost

    WorkEngine --> DB
    WorkflowEngine --> DB
    CQLEngine --> DB
    TimeEngine --> DB
    TestEngine --> DB
    PagesEngine --> DB
    PagesEngine --> FileStore
    WorkEngine --> FileStore

    AIService --> LLM
    AgentDispatcher --> SCM
    AgentDispatcher --> Runners
    Runners --> SCM
```

---

## 📚 Complete Wiki Table of Contents

Browse the chapters below or use the sidebar on the right to navigate:

| Section | Topic | Core Takeaways |
| :--- | :--- | :--- |
| **01** | [**Getting Started**](01.-Getting-Started) | One-line installer, workspace setup, backlog grooming habits, PWA mobile app, push notifications, and live timers. |
| **02** | [**Work Management**](02.-Work-Management) | Work item types, 50+ custom field types (boolean checkbox semantics), hierarchies, 8 specialized views, cross-workspace item migration, and Wiki Pages. |
| **03** | [**Collections & CQL**](03.-Collections-and-CQL) | Collection Query Language (CQL), global reactive queries vs. Jira filters, syntax operators, date math, multi-workspace aggregation, and driving dynamic views. |
| **04** | [**Workflows & Templates**](04.-Visual-Workflows-and-Templates) | Visual Workflow Designer, status categories, state transitions, transition guards, custom work item templates, Configuration Sets, and AI prompt overrides. |
| **05** | [**Time & Test Management**](05.-Time-Tracking-and-Test-Management) | Multi-tier effort tracking (Customer → Project → Worklog), stopwatch vs. manual duration strings, test cases, reusable test sets, test runs, and 2-way defect traceability. |
| **06** | [**Customer Portals**](06.-Customer-Portals-and-Service-Desk) | Public & restricted portal hubs, customer-centric request forms, customer organizations & contacts, dual-stream comments (Public vs. Internal notes). |
| **07** | [**AI & Agent Studio**](07.-AI-Features-and-Agent-Studio) | Built-in AI productivity tools (Plan My Day, Decompose, Release Notes), connecting LLMs (Cloud & Local Ollama), Agent Studio (Standard & Coding Agents), runner pools, and container isolation. |
| **08** | [**CLI & Automation**](08.-CLI-and-Automation-Guide) | Comprehensive `ws` CLI manual: Authentication, task CRUD, status moves, polymorphic entity links, diagrams as code, and CI/CD automation recipes. |
| **09** | [**Self-Hosting & Plugins**](09.-Self-Hosting-and-Plugins) | Production Docker Compose, PostgreSQL 16 tuning, Nginx reverse proxy SSL configuration, security controls (`SSO_SECRET`, `ALLOW_LOCAL_CONNECTIONS`), and Extism WebAssembly plugins. |
| **10** | [**FAQ & Troubleshooting**](10.-FAQ-and-Troubleshooting) | Common operational questions, CORS/WebAuthn gotchas, cache memory tuning, runner connectivity, and database migration. |
| **11** | [**Reverse Proxy & HTTPS**](11.-Reverse-Proxy-Setup-Guide) | Complete reverse proxy configurations: Caddy auto-TLS, Nginx with SSE & WebSockets, Traefik, Apache HTTPD, Mobile PWA asset routing, and private backend port isolation. |

---

## ⚡ Quick Start in 60 Seconds

Evaluate Windshift locally with a single terminal command:

```bash
curl -fsSL https://windshift.sh/install.sh | sh
```

The script automatically detects Docker or Podman, generates an `SSO_SECRET`, persists your SQLite database, and launches the web interface at `http://localhost:8080`.

Jump directly to [**01. Getting Started**](01.-Getting-Started) to configure your first workspace.

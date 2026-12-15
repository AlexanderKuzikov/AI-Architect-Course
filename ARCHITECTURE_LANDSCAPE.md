# Architecture Landscape — карта курса

> Как модули связаны между собой, какие production-системы из них собираются,
> и где в курсе лежит какая компетенция.

---

## Треки курса

```
╔═══════════════════════════════════════════════════════════════════╗
║                    AI Architect Course                           ║
╠═══════════════════════════════════════════════════════════════════╣
║                                                                   ║
║  Languages ──► AI Foundation ──► AI Systems ──► Agent Systems    ║
║       │               │                │              │          ║
║       ▼               ▼                ▼              ▼          ║
║  Documents ◄─────── Infra/DevOps ◄── Web Perf     Security      ║
║       │                                                        ║
║       ▼                                                        ║
║  Desktop/Data ──► SQL/Схемы ──► Cost Engineering              ║
║       │                                                        ║
║       ▼                                                        ║
║  API Design ──► Resilience ──► Code Organization ──► Handoff   ║
║                              │                                ║
║                              └──► Accounting ──► Compliance   ║
║                                        │                     ║
║                                        ▼                     ║
║                                  Local-first / Offline (59)  ║
╚═══════════════════════════════════════════════════════════════════╝
```

```
01-05  Languages         │  JS/TS, PHP, Python, Go — механика, не синтаксис
06-10  AI Foundation     │  Prompt, JSON Schema, Local Inference, VLM, Eval
11-13  AI Systems        │  Multi-model, RAG, Fine-tuning
14-17  Documents         │  DOCX, PDF, PDFium WASM, XLSX internals
18-26  Infra / DevOps    │  Queues, HTTP, Caching, Testing, Workers, Rate Limiting,
                         │  Docker, CI/CD, Logging
27-40  Web Performance   │  SSG, Core Web Vitals, Critical CSS, Schema.org,
                         │  A11y, Lazy Loading, Image Opt, CRP, JS Perf,
                         │  HTTP Caching, Diagnostics, Perf Budget
41-47  Agent Systems     │  MCP, A2A, Agent Memory, Browser Use, Agentic RAG,
                         │  AgentOps, AI Security
48     Desktop           │  Go + WebView, desktop-приложения, поставка клиенту
49     Data              │  SQL, проектирование схем, индексы, миграции
50     Cost              │  Cost engineering, каскады, бюджеты, fallback
51     API Design        │  Контракты, версии, пагинация, ошибки, идемпотентность
52     Resilience        │  Retry storm, Bulkhead, Saga, CB, Fallback
53     Code Organization │  Связность, срезы вместо слоёв, границы модулей, ACL
54     Zero-Downtime     │  Expand-contract, флаги, откат, миграции без блокировок
55     State Transfer    │  Handoff, штаб-сессии, файловый источник истины
56-58  Accounting / Compliance │  Граф документов, сверка без доступа к 1С,
                          │  pre-flight под требования ФНС
59     Local-first / Offline │  Файловый контракт, File System Access,
                          │  состояние без DOM, артефакты и границы
```

---

## Карта production-систем

Каждая production-система собирается из нескольких модулей.
Ниже — типовые сборки и их покрытие курсом.

### Система 1: Document Processing Pipeline

```
Входящий документ → extraction → LLM → validation → output
```

| Слой | Модули |
|------|--------|
| Document parsing | 14 (DOCX), 15 (PDF internals), 16 (PDFium WASM), 17 (XLSX) |
| Text extraction / OCR | 15 §2 (classify), 10 (VLM), 05 (Go) |
| LLM inference | 08 (Local Inference), 06 (Prompt Engineering), 07 (JSON Schema) |
| Structured output | 07 (Structured Output), 04 §6 (Pydantic) |
| Orchestration | 18 (Task Queues), 11 (Multi-model) |
| Quality control | 09 (Evaluator), 12 (RAG) |
| Infrastructure | 24 (Docker), 25 (CI/CD), 26 (Logging) |

**Архитектурные решения:**
- Модуль 14 vs 15: `docx npm` vs raw XML vs PizZip (14 §7)
- Модуль 15 vs 16: PDF.js vs PDFium WASM (16 §1)
- Модуль 10 vs 04: VLM vs pytesseract + text LLM (10 §7, Real case)
- Модуль 18: BullMQ vs pg-boss (18 §1)

### Система 2: AI Agent / Assistant

```
User → orchestrator agent → tools + memory → LLM → response
```

| Слой | Модули |
|------|--------|
| Agent protocol | 41 (MCP), 42 (A2A) |
| Memory & Knowledge | 43 (Agent Memory), 12 (RAG) |
| Tool execution | 41 (MCP tools), 44 (Browser Use) |
| LLM / Multi-model | 11 (Multi-model), 08 (Local Inference) |
| Observability | 46 (AgentOps), 26 (Logging) |
| Security | 47 (AI Security), 06 §7 (Prompt Injection) |
| Infrastructure | 18 (Queues), 24 (Docker), 25 (CI/CD) |

**Архитектурные решения:**
- MCP vs direct tool calls (41 §1)
- Local vs cloud LLM for agents (08)
- Agentic RAG vs standard RAG (12 §8, 45)

### Система 3: Static Site / Web Performance

```
Content → SSG build → optimized HTML → CDN → user
```

| Слой | Модули |
|------|--------|
| SSG framework | 27 (Static Site), 03 (PHP WebForge) |
| Performance optimization | 28–40 (Web Performance блок) |
| Structured data | 30 (Schema.org) |
| Accessibility | 32 (Accessibility/WCAG) |
| Build pipeline | 25 (CI/CD), 24 (Docker) |
| Image pipeline | 35 (Image optimization), 16 (PDFium render) |

### Система 4: Data Extraction Pipeline (batch)

```
N источников → queue → LLM batch → validation → storage
```

| Слой | Модули |
|------|--------|
| Rate limiting | 23 (Rate Limiting), 11 §2 (Key Rotation) |
| Queuing | 18 (Task Queues), 22 (Worker Threads) |
| Batch inference | 08 (Local Inference), 10 (VLM), 07 (JSON Schema) |
| Retry / Resilience | 19 (HTTP clients), 18 §4 (DLQ) |
| Caching | 20 (Backend Caching), 12 §3 (Embedding cache) |
| Quality gates | 09 (Evaluator), 21 (Testing) |
| Cost control | 11 §4 (Cascade Filter), 20 §7 (LLM cache), 50 (Cost Engineering) |

### Система 5: Desktop-приложение (локальный AI-инструмент)

```
Локальные файлы → Go-логика → VLM → результат рядом с файлом
```

| Слой | Модули |
|------|--------|
| UI-оболочка | 48 (Go+WebView, мост Go↔JS) |
| Локальная обработка | 05 (Go), 15 (PDF), 16 (PDFium WASM), 10 (VLM) |
| VLM-клиент | 19 (HTTP clients), 08 (Local Inference) |
| Поставка | 48 §4 (сборка, code signing, антивирус) |
| Хранение | 49 (SQLite/JSONL выбор) |

### Система 6: Local-first инструмент

```
Файл проекта → локальное приложение в браузере → артефакты → проверка
```

| Слой | Модули |
|------|--------|
| Приложение и файловый контракт | 59 (офлайн-приложение, ZIP-контейнер, File System Access, состояние без DOM) |
| Альтернативная оболочка | 48 (Go + WebView, когда нужен доступ к ОС) |
| Хранение | 49 (SQLite/JSONL), 59 §2–3 (файл и IndexedDB) |
| Проверка в браузере | 44 §2.8 (CDP smoke), 21 (тестовая стратегия) |
| Сборка и артефакты | 59 §5, 02 (типы), 25 (CI) |
| Границы модулей | 53 (срезы и порты), 02 (типы как граница) |

**Архитектурные решения:**
- Браузер без сервера или desktop-оболочка: 59 §1 vs 48
- Zero-dep ES-модули или локальная Vite-оболочка: 59 §1
- Формат файла: ZIP-контейнер с manifest и версией схемы vs plain JSON: 59 §2

---

## Cross-cutting concerns

Какая тема в каком модуле раскрыта.

| Concern | Основные модули | Дополнительно |
|---------|----------------|---------------|
| **Security** | 47 (AI Security), 06 §7 (Prompt Injection) | 24 §4 (Docker hardening), 19 §10 (Supply chain), 01 §5 (Permission Model), 59 §6 (CSV injection, loopback, недоверенный файл) |
| **Cost** | 11 §4 (Cascade economics), 08 §1 (VRAM budget), 09 §6 (CI cost) | 20 (Caching), 19 §7 (Connection pooling) |
| **Observability** | 26 (Logging), 09 (Evaluator) | 18 §9 (Queue metrics), 19 §9 (HTTP metrics), 20 §9 (Cache metrics) |
| **Resilience** | 52 (Retry storm, Bulkhead, Saga), 19 §6 (Circuit breaker), 19 §5 (Retry) | 23 (Rate Limiting), 18 §4 (DLQ), 18 §8 (Graceful shutdown) |
| **Границы модулей** | 53 (связность, срезы, порты, ACL), 02 (типы как граница) | 49 (владение схемой), 51 (контрактные границы), 21 (тест на контракт) |
| **Эволюция** | 54 (expand-contract, флаги, откат), 49 §2.4 (миграции) | 25 (CI/CD), 52 (откат в связке resilience) |
| **Передача состояния** | 55 (handoff, штаб, приёмка) | 43 (память агента), 46 (AgentOps), 09 (эталон как источник истины) |
| **Testing** | 21 (Testing) | 09 (Eval dataset), 19 §2 (undici MockAgent), 05 §6 (Go table tests), 44 §2.8 (CDP smoke), 59 §5 (снимки и artifact-check) |
| **Performance** | 36 (Critical Rendering Path), 37 (JS Perf), 08 §7 (TTF/TPS) | 04 §2 (GIL), 22 (Worker Threads), 20 (Caching) |
| **Local-first / Offline** | 59 (файловый контракт, File System Access, IndexedDB, артефакты, границы) | 48 (desktop), 49 (SQLite/JSONL), 44 §2.8 (CDP smoke), 21 (тесты), 25 (CI) |

---

## Архитектурные пустоты

Темы, которые не покрыты ни одним модулем (potential future modules):

| Пробел | Почему важен | Когда добавить |
|--------|-------------|----------------|
| **Frontend architecture** | AI-продукт = не только API | Частично закрыто в 2026-09: токены как контракт и выбор витрины зафиксированы в модулях 31 и 48 как дополнения; отдельный модуль — при появлении второй витрины |
| **Организация кода** | Закрыто в 2026-10 модулями 53–55: связность и границы, эволюция без простоя, передача состояния между сессиями | Закрыто |
| **Бухгалтерия и налоговый контроль** | Закрыто в 2026-10 модулями 56–58: граф первички, контрольные соотношения, сверка по внешним источникам, pre-flight под требования ФНС | Закрыто; отраслевые вертикали (маркировка, ЭДО для сельхоза, ЕГАИС) — при появлении второго клиента |
| **Local-first / офлайн-приложения** | Закрыто в 2026-12 модулем 59: файловый контракт, File System Access, состояние без DOM, артефакты и границы | Закрыто |
| **Domain-Driven Design** | Event storming, bounded context для AI pipeline | Открыт; материала из BPMN-потока пока мало для модуля |
| **RBAC / API keys management** | OAuth 2.1/PKCE раскрыт в 41, но RBAC и управление ключами — нет | Частично закрыто в 2026-09: контраст локалки без auth и витрины с ролями зафиксирован в модуле 51; отдельный раздел — при появлении второго тенанта |

> Закрыто в 2026-08: SQL/схемы (49), Cost engineering (50), Desktop (48), API design (51), Resilience patterns (52).
> Закрыто в 2026-10: организация кода (53), эволюция без простоя (54), передача состояния (55); правки в 02 (типы как граница), 09 (критерий от заказчика, доменный датасет), 19 (таймаут как часть определения вызова), 21 (тест на контракт), 49 (миграции и блокировки), 50 (cost per correct).
> Закрыто в 2026-12: локальные офлайн-приложения и файловые протоколы (59), прицельные подразделы в 21, 44, 49, 56, 57.
> Дополнено в 2026-09: слепые гейты и связки моделей (09, 11, 46), авария импорта (49), RBAC-контраст и SaaS-генератор (51, 14), голая VPS и деплой архивом (24, 25), fallback и PDF файлом (08, 10, 19), операторский контур (06, 27, 35), мост через профиль и shared-хостинг (44, 30), токены и штаб (31, 42), голосовой loopback (48).

---

## Граф зависимостей модулей

```mermaid
graph TD
    subgraph "Languages"
        A1[01 JS/Node.js] --> A2[02 TypeScript]
        A3[03 PHP] --> A2
        A4[04 Python]
        A5[05 Go]
    end

    subgraph "AI Foundation"
        B1[06 Prompt Engineering] --> B2[07 JSON Schema]
        B1 --> B3[08 Local Inference]
        B1 --> B4[09 Evaluator]
        B2 --> B4
        B5[10 Prompt Engineering VLM] --> B4
    end

    subgraph "AI Systems"
        C1[11 Multi-model Orchestration] --> C3
        C2[12 RAG] --> C3[13 Fine-tuning]
        B2 --> C1
        B3 --> C1
        B3 --> C2
        B5 --> C1
    end

    subgraph "Documents"
        D1[14 OOXML/DOCX]
        D2[15 PDF Internals] --> D3[16 PDFium WASM]
        D4[17 XLSX Internals]
    end

    subgraph "Infra & DevOps"
        E1[18 Task Queues] --> E7
        E2[19 HTTP Clients] --> E1
        E3[20 Backend Caching] --> E1
        E4[21 Testing]
        E5[22 Worker Threads]
        E6[23 Rate Limiting] --> E1
        E7[24 Docker]
        E8[25 CI/CD] --> E7
        E9[26 Logging]
    end

    subgraph "Web Performance"
        F1[27 Static Site Gen]
        F2[28 Core Web Vitals Intro]
        F3[29 Critical CSS]
        F4[30 Schema.org]
        F5[31 Mobile-first CSS]
        F6[32 Accessibility]
        F7[33 Web Perf API]
        F8[34 Lazy Loading]
        F9[35 Image Optimization]
        F10[36 Critical Rendering Path]
        F11[37 JS Performance]
        F12[38 HTTP Caching]
        F13[39 CWV Diagnostics]
        F14[40 Performance Budget]
        F1 --> F2
        F2 --> F3
        F2 --> F10
        F10 --> F11
        F11 --> F13
        F13 --> F14
    end

    subgraph "Agent Systems"
        G1[41 MCP Tool Server]
        G2[42 A2A Protocol]
        G3[43 Agent Memory]
        G4[44 Browser Use]
        G5[45 Agentic RAG]
        G6[46 AgentOps]
        G7[47 AI Security]
        G1 --> G2
        G1 --> G3
        G1 --> G7
        G2 --> G6
        G3 --> G5
        G4 --> G7
    end

    subgraph "Desktop / Data / Cost"
        H1[48 Go+WebView Desktop]
        H2[49 SQL & Schema]
        H3[50 Cost Engineering]
        A5[05 Go] --> H1
        E2[19 HTTP Clients] --> H1
        G6[46 AgentOps] --> H3
        H2 --> H3
        H2 -.-> G5
    end

    subgraph "API / Resilience"
        I1[51 API Design]
        I2[52 Resilience Patterns]
        H2 --> I1
        I1 --> I2
        E2 --> I2
        E1[18 Task Queues] --> I2
    end

    subgraph "Code Organization"
        J1[53 Modular Architecture]
        J2[54 Zero-Downtime Evolution]
        J3[55 State Transfer]
        A2[02 TypeScript] --> J1
        H2 --> J1
        I1 --> J1
        J1 --> J2
        H2 --> J2
        E8[25 CI/CD] --> J2
        J2 --> J3
        G3[43 Agent Memory] -.-> J3
    end

    subgraph "Accounting / Compliance"
        K1[56 Accounting Document Graph]
        K2[57 Reconciliation without ERP]
        K3[58 FNS Compliance Preflight]
        J3 --> K1
        K1 --> K2
        K2 --> K3
        D1[14 OOXML] -.-> K2
        D4 -.-> K2
        E2 -.-> K2
        B5 -.-> K3
        B4 -.-> K3
    end

    subgraph "Local-first / Offline"
        L1[59 Local-first Offline Apps]
    end

    A1 -.-> L1
    H2 -.-> L1
    J1 -.-> L1
    E4 -.-> L1
    L1 -.-> E4

    C1 -.-> E1
    C2 -.-> E3
    D2 -.-> E5
    D1 -.-> E7
    D4 -.-> E7
    E1 -.-> E8
    E6 -.-> C1
    E4[21 Testing] -.-> J1
    J1 -.-> E4
```

> **Легенда:** `A --> B` = A необходим для понимания B. `A -.-> B` = практическая связь при построении production-системы.

---

## Как читать курс под задачу

### «Нужно спроектировать extraction pipeline»

1. Start: 06 (Prompt Engineering) + 07 (JSON Schema)
2. Expand: 08 (Local Inference) — hardware constraints
3. Scale: 11 (Multi-model) — rate limits, fallbacks
4. Document parsing: 14 (DOCX), 15 (PDF), 17 (XLSX) — по типу входа
5. Validate: 09 (Evaluator) — quality gates
6. Deploy: 18 (Queues) + 24 (Docker) + 25 (CI/CD)

### «Нужно добавить AI-агента в существующую систему»

1. Start: 06 (Prompt) + 07 (JSON Schema) + 41 (MCP)
2. Expand: 42 (A2A) — multi-agent
3. Productionize: 43 (Memory) + 46 (AgentOps)
4. Secure: 47 (AI Security) — threat model, injection
5. Infra: 18 (Queues) + 19 (HTTP) + 26 (Logging)

### «Нужно оптимизировать веб-производительность»

1. Measure: 28 (Core Web Vitals intro) + 39 (Diagnostics)
2. Fix CRP: 36 (Critical Rendering Path) + 29 (Critical CSS)
3. Fix images: 35 (Image Optimization)
4. Fix JS: 37 (JavaScript Performance) + 38 (HTTP Caching)
5. Budget: 40 (Performance Budget)

### «Код стал неуправляемым»

1. Границы: 53 — вид связности, который рвётся; проверка `madge --circular` до всего остального
2. Структура: 53 — срезы вместо слоёв, корень без рефлексии, порт от потребителя
3. Граница в типах: 02 — домен вместо `*Row`, branded на внешних ID
4. Тесты: 21 — контракт модуля вместо моков соседей
5. Эволюция: 54 — expand-contract, флаги с датой удаления, откат как критерий
6. Данные: 49 §2.4 — `lock_timeout`, `CONCURRENTLY`, `NOT VALID`

### «Работаю в нескольких сессиях»

1. State: 55 §1–2 — контекстное окно как ресурс, git как источник истины
2. Handoff: 55 §3–5 — анатомия файла, деградация, один активный
3. Штаб: 55 §6–8 — постановка задания файлом, приёмка по diff'у
4. Контекст проекта: `AGENTS.md` + `docs/CONTEXT.md` + ADR (шаблон в корне)

### «Строю контроль для бухгалтерии»

1. Предмет: 56 §1–2 — граф первички, автоматизируется переход, не документ
2. Проверки: 56 §5–7 — контрольное соотношение как конфиг, отбор по цене пропуска
3. Доступ: 57 §1–2 — пять входов, цена каждого, чтение без встраивания
4. Форматы: 57 §3–7 — адаптеры, идемпотентность, копейки, строковые ИНН
5. Деньги и риск: 58 §3–5 — pre-flight, сценарии декларации, цена сигнала
6. Граница: 58 §6–7 — контроль не учёт, регуляторный контур как данные
7. Разбор документа: 14 (DOCX), 15 (PDF), 17 (XLSX), 10 (VLM) — IDP на входе

### «Нужно сделать локальный офлайн-инструмент»

1. Режим поставки: 59 §1 — ES-модули, standalone HTML, Vite-оболочка или desktop (48)
2. Файл проекта: 59 §2 — ZIP-контейнер, manifest, миграция схемы, потоковая распаковка
3. Сохранение и состояние: 59 §3–4 — File System Access + fallback, IndexedDB, job/generation, store без DOM
4. Артефакты: 59 §5 — Node type stripping, headless PDF/PNG, профили шрифта, artifact-check, снимки
5. Границы: 59 §6 — CSV injection, loopback-сервер, что локальное приложение не защищает
6. Проверка: 44 §2.8 — CDP smoke, 21 — стратегия тестов, 25 — CI

---

*Этот файл — living document. Обновляй при добавлении или изменении модулей.*

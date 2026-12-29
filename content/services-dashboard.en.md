---
title: "Flow Co., Ltd. Services Dashboard | EFLOW · SPM GIS status"
description: "Operating status dashboard for Flow Co., Ltd. — official website, key client links, EFLOW system, mobile apps, Cloudflare Workers·D1 and API services."
keywords: ["Flow Co., Ltd. services", "EFLOW", "SPM GIS", "SLU", "district heating leak monitoring", "Cloudflare Workers", "D1", "flow-brand"]
date: 2026-12-24
lastmod: 2026-12-24
layout: "services-dashboard"
type: "page"
---

# Flow Co., Ltd. services

Flow operates multiple services. This page shows the hierarchy and current status of all services at a glance.

## Service hierarchy

```
Flow Co., Ltd.

├── Web services
│   └── Official website (Hugo) - https://e-flow.co.kr
│
├── Mobile services
│   ├── Android app (Gradle) - in development
│   ├── iOS app (Swift) - in development
│   └── Flow Android app (Gradle) - in development
│
└── Backend / API
    ├── Java API (Spring Boot) - under evaluation
    ├── D1 DB (`eflow-admin-test-db-new`) - running on Cloudflare
    └── Frontend (Cloudflare Worker) - in operation
```

## Current service status

### Web services

| Service | URL | Status | Type | Description |
|--------|-----|------|------|------|
| Official website | <a href="https://e-flow.co.kr" target="_blank" rel="noopener noreferrer">e-flow.co.kr</a> | ✅ Live | Hugo | Official Flow Co., Ltd. site |

### Mobile services

| Service | URL | Status | Type | Description |
|--------|-----|------|------|------|
| Android app | - | 📋 In development | Gradle | Android app service |
| iOS app | - | 📋 In development | Swift | iOS app service |
| Flow Android app | - | 📋 In development | Gradle | Flow Android app |

### Backend / API

| Service | URL | Status | Type | Description |
|--------|-----|------|------|------|
| Java API | - | 🔍 Under evaluation | Spring Boot | REST API server |
| D1 DB (`eflow-admin-test-db-new`) | <a href="https://dash.cloudflare.com/cedaf3a433ede6c25afb1bfad0943a4f/workers/d1/databases/8ed8bf5c-3ef7-4134-911d-d1c459ec8450/metrics" target="_blank" rel="noopener noreferrer">Cloudflare D1 Metrics</a> | ✅ Running on Cloudflare | Cloudflare D1 | eflow admin database |
| Frontend | - | ✅ In operation | Cloudflare Worker | Frontend service |

## Service statistics

| Category | Live | In development | Evaluation | Total |
|------|---------|---------|---------|------|
| Web services | 1 | 0 | 0 | 1 |
| Mobile services | 0 | 3 | 0 | 3 |
| Backend / API | 2 | 0 | 1 | 3 |
| **Total** | **3** | **3** | **1** | **7** |

## Tech stack distribution

| Technology | Services | Share |
|------|----------|------|
| Hugo | 1 | 14% |
| Cloudflare Workers | 2 | 29% |
| Gradle | 2 | 29% |
| Swift | 1 | 14% |
| Spring Boot | 1 | 14% |

## System composition

```
eflow-front  → Cloudflare Worker
eflow-Admin  → separate admin UI → Java 8 / Tomcat → separate DB
eflow-admin-cloudflare-api → Admin API deployed separately on Cloudflare
Android      → Java API (Retrofit)
D1 DB        → data store operated separately from eflow admin UI
```

## Key people & client links

| Name | Role | Email | Status |
|------|------|--------|------|
| Kyungsoo Han | CEO, Flow Co., Ltd. | flow001@e-flow.co.kr | CEO |

- [Key clients and official website links](/en/clients/) — Korea District Heating Corporation, Incheon Airport Energy, Cheongna Energy, GS Power, HUCES, and others

## References

- [AGENTS.md](../AGENTS.md): project guidelines
- [work-log.md](../work-log.md): work log

---

*Last updated: 2026-12-24*

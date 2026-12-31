---
title: "District Heating Leak Monitoring System (EFLOW · SPM GIS · SLU) Architecture"
description: "Architecture of Flow Co., Ltd.'s EFLOW · SPM GIS · SLU · FBL BLE district heating leak monitoring system — wireless district heating leak detection devices (WLU-compatible), field measurement apps (flow-android · flow-ios), and Cloudflare Workers · D1 · Spring Boot integration."
keywords: ["EFLOW", "district heating leak detection device", "district heating leak monitoring system", "heat pipe leak detection device", "wireless district heating leak detection device", "WLU", "Wireless Leak Detection Unit", "SPM GIS", "Smart Pipeline Monitoring GIS", "SLU", "Smart Leakdetect Unit", "District Heating", "FBL", "BLE", "Bluetooth Low Energy", "LTE", "KCMVP", "SmartTP", "flow-android", "flow-ios", "Cloudflare Workers", "D1"]
date: 2026-10-13
lastmod: 2026-12-24
layout: "page"
type: "page"
---

# District Heating Leak Monitoring System (EFLOW) — System Architecture Document

> **Created**: 2026-10-13 · **Updated**: 2026-12-24
> **Source**: flow-tcg/flow-context `system-structure-1.1.9.md` · [About Flow & Product Lineup](/en/about/) · [Key Clients](/en/clients/)
> **Target system**: Flow Co., Ltd. EFLOW — BLE-based TP (Temperature/Pressure) measurement district heating leak monitoring system

---

## 1. System Overview

EFLOW is a **BLE-based IoT system that monitors and measures leaks in hot water pipes in real time**. FBL units (TP measurement devices) installed in the field measure the temperature, pressure, insulation status and leak position of the hot water pipe, and the mobile app (Android/iOS) collects the data over BLE and sends it to the server for monitoring on the administrator screen.

### 1.1 Core Measurement Items

| Code | Item | Description |
|------|------|-------------|
| **TE** | Temperature | Hot water pipe temperature reading |
| **LO** | Length of Observation | Length of the monitored section |
| **LE** | Insulation | Condition of the pipe insulation layer |
| **PO** | Position of Leak | Location of the suspected leak section |
| **BA** | Battery | FBL device battery level |
| **DA** | Date | Data acquisition timestamp |
| **SC** | Status Code | Device operating status |
| **RC** | Result Code | Measurement result judgment |
| **PC** | Packet Code | Communication packet status |
| **ER** | Error Code | Device / communication errors |

### 1.2 System Objectives

1. Early detection of **suspected leak points** per hot water pipe section
2. **Centralized server management** of field measurement data
3. **Trend analysis** based on measurement history to support maintenance decisions
4. **Efficient mobile-based field inspection** work

---

## 2. Overall System Architecture

```text
┌─────────────────────────────────────────────────────────────────┐
│                        Field                                     │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐          │
│  │ FBL TP #1   │    │ FBL TP #2   │    │ FBL TP #N   │  ← BLE   │
│  │ (hot water   │    │ (hot water   │    │ (hot water   │    dev │
│  │  pipe sensor)│    │  pipe sensor)│    │  pipe sensor)│         │
│  └──────┬──────┘    └──────┬──────┘    └──────┬──────┘          │
└─────────┼──────────────────┼──────────────────┼────────────────┘
          │ BLE (GATT)       │                  │
          │ FFF1/FFF2/FFE1   │                  │
          ▼                  ▼                  ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Mobile App                                    │
│  ┌──────────────────────┐      ┌──────────────────────┐         │
│  │   flow-android       │      │     flow-ios         │         │
│  │  SmartTP BLE app     │      │  SwiftUI BLE app     │         │
│  │  - device search/conn│      │  - device search/conn│         │
│  │  - receive TP measure│      │  - receive TP measure│         │
│  │  - QR scan register  │      │  - QR scan (planned) │         │
│  │  - Room local DB     │      │  - UserDefaults      │         │
│  │  - MAC-address based │      │  - UUID based        │         │
│  └──────────┬───────────┘      └──────────┬───────────┘         │
└─────────────┼──────────────────────────────┼────────────────────┘
              │ HTTPS /api/...               │
              │ POST /app/api/unit/...       │
              ▼                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Server                                      │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                  flow-admin-front                         │   │
│  │              Vue 2 + Vuetify admin SPA                    │   │
│  │              (Highcharts charts · dashboards)             │   │
│  └──────────────────────┬───────────────────────────────────┘   │
│                         │ /api/...                               │
│                         ▼                                        │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                  flow-admin                                │   │
│  │         Spring Boot admin server + Cloudflare Worker      │   │
│  │         (cloudflare-api: TypeScript + D1)                 │   │
│  └──────────────────────┬───────────────────────────────────┘   │
│                         │ partial API migration                  │
│                         ▼                                        │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                  flow-api / SmartTpAdmin                   │   │
│  │              Legacy Spring Boot 2.0.3 + MySQL             │   │
│  │              (Java 8 + Maven)                             │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                  flow-brand                                │   │
│  │              Hugo static site (Cloudflare Pages)          │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. Subsystem Details

### 3.1 FBL TP Measurement Device (Hardware)

| Item | Details |
|------|---------|
| **Role** | Measures temperature, pressure, insulation and leak status per hot water pipe section |
| **Communication** | BLE (Bluetooth Low Energy) GATT |
| **Identification** | Device name `FBL` + Bluetooth MAC address (Android) / peripheral UUID (iOS) |
| **Installation** | Installed per monitored hot water pipe section |

#### BLE Communication Protocol

| Characteristic | Purpose | Direction |
|----------------|---------|-----------|
| `FFE1` | LED standby / wake (`0xFF` / `0xFB`) | App → Device |
| `FFF1` | TP measurement command transmission | App → Device |
| `FFF2` | TP measurement result reception (Notification) | Device → App |

#### Measurement Commands

| Command | Meaning | Description |
|---------|---------|-------------|
| `OM` | Overall Measurement | Request measurement of all channels |
| `NM` | Named Measurement | Request measurement of a specified channel |
| `AK` | Acknowledge | Response confirming data reception |
| `TP` | Measurement result data | Contains per-channel measurement values |

#### Measurement Flow

```text
1. App scans for FBL devices over BLE (for 10 seconds)
2. Establish GATT connection
3. Send 0xFF to FFE1 → LED standby mode
4. Send 0xFB to FFE1 → wake device
5. Send OM or NM to FFF1 → request measurement
6. Receive TP result via FFF2 Notification
7. Send AK → acknowledge reception
8. Store measurement values locally, then send to server
```

### 3.2 flow-android (Android App)

| Item | Details |
|------|---------|
| **Tech stack** | Java, AndroidX, Retrofit, OkHttp, Gson, Room, Gradle |
| **UI** | Android View + Data Binding, Activity + ViewModel |
| **BLE** | Android `BluetoothLeService`, uses MAC address |
| **Local DB** | Room (TP status, devices, loop mapping, display rules, transmission history) |
| **Build** | JDK 8 required, Android SDK API 28 |
| **Package** | `app/build/outputs/apk/debug/app-debug.apk` |

#### Main Screens

| Screen | Role |
|--------|------|
| `LoginActivity` | Login and auto-login |
| `SearchActivity` | BLE device search and list |
| `SearchDetailViewModel` | Measurement detail display (LO, LE, PO, BA, TE, etc.) |
| `CommunicationActivity` | BLE communication and real-time measurement |
| `UnitListViewModel` | Registered device list / unregistered TP lookup |
| `BleRegistActity` | TP registration (BLE matching) |
| `UnitRegistActivity` | Device registration |
| `UnitEqpmRegistActivity` | Device QR registration |
| `SettingViewModel` | App settings (server address, site code, communication interval) |

#### TP Registration Filter Logic

The unregistered-TP filter is handled on the **client**, not the server:
- Only units with `bleSchGb = "false"` and an empty `bleAddress` are shown as unregistered
- Filtering is done in `UnitListViewModel`

#### QR Code Scanning (2 types)

| Type | Format | Handling |
|------|--------|----------|
| **TP QR** | 9 fields separated by `/` | Parse and register TP |
| **Device QR** | JSON `EqpmVO` | Assign loop channels 1..n sequentially; on failure show "Not a valid QR code." + vibration |

### 3.3 flow-ios (iOS App)

| Item | Details |
|------|---------|
| **Tech stack** | Swift, SwiftUI, CoreBluetooth, URLSession |
| **UI** | SwiftUI state-based screens |
| **BLE** | CoreBluetooth, uses peripheral UUID (scoped to that iPhone) |
| **Local storage** | UserDefaults (server address, site code, settings, BLE mapping) |
| **Minimum OS** | iOS 16 or later |
| **Build** | Xcode, `DEVELOPER_DIR` must be specified |

#### Key Differences from Android

| Aspect | flow-android | flow-ios |
|--------|--------------|----------|
| Device identification | Bluetooth MAC address | CoreBluetooth peripheral UUID |
| Local DB | Room (5 tables) | UserDefaults (limited) |
| QR scan | TP QR + device QR | Not implemented |
| Offline resend | Room-based history storage | Not implemented |
| Measurement detail screen | Separate Activity | SwiftUI dashboard |

#### Incompatible Areas

- **MAC ↔ UUID conversion impossible**: iOS peripheral UUIDs are local values per iPhone, so they cannot be automatically matched to Android MAC addresses
- **Common device ID required**: solvable via a firmware common ID or server-side mapping

### 3.4 flow-admin-front (Admin SPA)

| Item | Details |
|------|---------|
| **Tech stack** | Vue 2, Vuetify, Vuex, Axios, Highcharts |
| **Role** | Admin dashboard, measurement data visualization, device and user management |
| **API** | Calls flow-admin via `/api/...` paths |
| **Deployment** | Cloudflare Pages |
| **Local run** | `npm run serve` (localhost:8080, `/api` proxied to localhost:8180) |

### 3.5 flow-admin (Admin Server)

| Item | Details |
|------|---------|
| **Tech stack** | Spring Boot (Java 8, Maven) + Cloudflare Worker (TypeScript, D1) |
| **Role** | Admin API, authentication, data management |
| **Worker** | `cloudflare-api/` — partial API migration to Cloudflare Workers |
| **D1** | Cloudflare D1 database |

### 3.6 flow-api (Legacy API)

| Item | Details |
|------|---------|
| **Tech stack** | Java 8, Spring Boot 2.0.3, Maven, MySQL |
| **Package** | `SmartTpAdmin` |
| **DB** | MySQL (`movedb`) |
| **Server** | Ubuntu 16.04 + Tomcat 8.5.54 (Naver Cloud) |
| **Role** | Store/query TP measurement data, device management, member management |

### 3.7 flow-brand (Official Website)

| Item | Details |
|------|---------|
| **Tech stack** | Hugo (static site) |
| **Deployment** | Cloudflare Pages |
| **Role** | Flow Co., Ltd. official website |

---

## 4. API Contract

### 4.1 Common Response Format

```json
{
  "resultCode": "FLOW-00000",
  "resultMessage": "Success",
  "responseDate": "2026-01-01T00:00:00",
  "dataList": [],
  "totalCount": 0
}
```

- Success code: `FLOW-00000`
- Not-yet-migrated features: `409` + `"Endpoint migration is pending."`

### 4.2 Main Endpoints

| Feature | HTTP path | Caller | Notes |
|---------|-----------|--------|-------|
| Login | `POST /api/member/login` | Android, iOS, admin | |
| Device list lookup | `POST /app/api/unit/getUnitList` | Android, iOS | |
| Save measurement history | `POST /app/api/unit/history/save` | Android, iOS | |
| Save device | `POST /app/api/unit/save` | Android, iOS | |
| Delete device | `POST /app/api/unit/delete` | Android, iOS | |
| Display rule lookup | `POST /app/api/display/getRuleList` | Android, iOS | |
| Admin features | `/api/...` | Admin frontend | |

### 4.3 API Addresses

| Project | Address | Notes |
|---------|---------|-------|
| `flow-api`, `flow-ios` | `https://eflow.tcgc.uk/` | Primary production |
| `flow-android` | `https://eflow-front.flow-425.workers.dev/` | Workers proxy |
| Admin frontend | `API_ORIGIN` in `wrangler.jsonc` | Deployment environment |

### 4.4 Server Response Models (`FlowService` / `TpChannalInfo`)

The 6 endpoints defined in flow-api's `FlowService` and the `TpChannalInfo` field names are shared as-is between Android and iOS.

---

## 5. Data Flow

### 5.1 Measurement Data Collection Flow

```text
1. Field technician opens the mobile app
2. Scan and connect to FBL devices over BLE
3. Send OM/NM measurement request
4. Receive TP result via FFF2
5. Send AK to acknowledge reception
6. Store measurement values in the local DB (Android: Room)
7. Send to server over HTTPS (POST /app/api/unit/history/save)
8. Server stores into MySQL/D1
9. Query and analyze on the admin screen
```

### 5.2 Device Registration Flow

```text
1. Open the TP registration screen in the app
2. Look up unregistered TP list (client filter: blank bleAddress)
3. Scan TP QR or enter manually
4. Scan device QR (parse JSON EqpmVO)
5. Save to server via POST /app/api/unit/save
6. Server updates device information
```

### 5.3 Data Model (Core)

| Table | Storage | Contents |
|-------|---------|----------|
| TP status | Android Room / server | Measurement values, status, errors |
| Device info | Android Room / server | Device ID, MAC/UUID, location |
| Loop mapping | Android Room | Channel-device mapping |
| Display rules | Android Room / server | Measurement display rules |
| Transmission history | Android Room | Server transmission log |

---

## 6. Infrastructure and Deployment

### 6.1 Server Infrastructure

| Component | Specification |
|-----------|---------------|
| **OS** | Ubuntu 16.04.1 LTS (Naver Cloud) |
| **Java** | OpenJDK 1.8.0_292 |
| **WAS** | Apache Tomcat 8.5.54 (port 8080) |
| **DB** | MySQL (movedb) |
| **Access** | SSL VPN |

### 6.2 Cloudflare Configuration

| Service | Purpose |
|---------|---------|
| **Workers** | `flow-admin` cloudflare-api, `flow-admin-front` API proxy |
| **D1** | Cloudflare database (migration in progress) |
| **Pages** | Static deployment for `flow-brand`, `flow-admin-front` |
| **Access** | `flow-office.tcgc.uk` authentication (operations admin) |

### 6.3 Build Environments

| Project | Required environment |
|---------|----------------------|
| flow-android | JDK 8, Android SDK API 28, physical BLE device |
| flow-ios | Xcode, iOS 16+, physical BLE device |
| flow-admin-front | Node.js, npm |
| flow-admin (cloudflare-api) | Node.js, pnpm |
| flow-api | Java 8, Maven |
| flow-brand | Hugo |

---

## 7. Security and Operations

### 7.1 Authentication

- Mobile apps: session authentication based on `POST /api/member/login`
- Admin: Cloudflare Access (flow-office.tcgc.uk)
- API keys / passwords: injected via `.env` or a secret store; never committed to Git

### 7.2 Cautions

1. **When changing API response models**, watch for Android crashes caused by the `resultList` ↔ `dataList` difference
2. **DB migration and deployment** change remote state → back up and verify targets before executing
3. **Physical BLE devices are required** (simulators do not work)
4. **iOS UUID ↔ Android MAC conversion is impossible** → a common device ID is required
5. **Cloudflare API migration is in progress** — it does not replace all legacy features

---

## 8. Current Development Status and Roadmap

### 8.1 Implemented

| Item | Status |
|------|--------|
| Android BLE measurement · registration · QR | ✅ Done |
| iOS BLE measurement · registration | ✅ Done (QR not implemented) |
| Server API (6 endpoints) | ✅ Done |
| Admin SPA | ✅ Done |
| Partial Cloudflare Workers migration | 🔄 In progress |
| Brand website | ✅ Done |

### 8.2 Not Implemented / Needs Work

| Item | Target | Notes |
|------|--------|-------|
| iOS QR scan | flow-ios | TP QR + device QR |
| iOS Room DB | flow-ios | Offline measurement history · resend |
| iOS iPad UI | flow-ios | Issue #3 |
| Common device ID | Overall | iOS↔Android mapping |
| Full Cloudflare API migration | flow-admin | Legacy replacement |
| TestFlight | flow-ios | Issue #2 |

---

## 9. Related Documents

| Document | Location |
|----------|----------|
| Project README | `tcg-seoul/projects/flow/README.md` |
| Work log | `tcg-seoul/projects/flow/work-log.md` |
| Android README | `flow-android/README.md` |
| iOS README | `flow-ios/README.md` |
| Server operations record | `docs/eflow-2023.md` |
| Android test scenario | `flow-android/test-scenario.md` |
| admin-front README | `flow-admin-front/README.md` |
| API README | `flow-api/README.md` |

---

*This document was written per flow-tcg/flow issue #1.*


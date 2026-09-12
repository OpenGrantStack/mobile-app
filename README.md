# OpenGrantStack Mobile App

**Mobile companion for grant teams — notifications, workflows, document review, and contributor insights on the go.**

[![License](https://img.shields.io/badge/License-Apache_2.0-blue?style=for-the-badge)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-iOS%20%7C%20Android-000000?style=for-the-badge&logo=apple&logoColor=white)](#)
[![Status](https://img.shields.io/badge/Status-Prototype-orange?style=for-the-badge)](#)
[![Org](https://img.shields.io/badge/OpenGrantStack-Modular-purple?style=for-the-badge)](https://github.com/OpenGrantStack)
[![Completion](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/OpenGrantStack/.github/main/status/mobile-app.json)](https://github.com/OpenGrantStack/mobile-app)

<a href="https://liberapay.com/GitDigital_liberapay/donate"><img alt="Donate using Liberapay" src="https://liberapay.com/assets/widgets/donate.svg"></a>
<a href="https://ko-fi.com/gitdigital"><img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Buy Me a Coffee at ko-fi.com"></a>

---

## 🏷️ Badge Wall

### 🚀 Milestones
[![Architecture](https://img.shields.io/badge/🧱_Architecture-Defined-success?style=flat-square)](#)
[![Mobile Spec](https://img.shields.io/badge/📱_Mobile_Spec-Draft-yellow?style=flat-square)](#)
[![Offline Support](https://img.shields.io/badge/📴_Offline-Planned-lightgrey?style=flat-square)](#)
[![Push Notifications](https://img.shields.io/badge/🔔_Push-Planned-lightgrey?style=flat-square)](#)
[![RBAC](https://img.shields.io/badge/🔐_RBAC-Aligned-blue?style=flat-square)](#)

### 🌀 Status
[![Concept](https://img.shields.io/badge/🌱_Concept-Passed-success?style=flat-square)](#)
[![Prototype](https://img.shields.io/badge/🔧_Prototype-Current-orange?style=flat-square)](#)
[![Active](https://img.shields.io/badge/🟦_Active-Next-blue?style=flat-square)](#)
[![Production-Ready](https://img.shields.io/badge/🟩_Production--Ready-Target-brightgreen?style=flat-square)](#)

### 🛡️ Platform Signals
[![Transparency](https://img.shields.io/badge/🔍_Transparency-By_Default-success?style=flat-square)](#)
[![Audit-Ready](https://img.shields.io/badge/📋_Audit--Ready-Yes-green?style=flat-square)](#)
[![Governance](https://img.shields.io/badge/🏛️_Governance-Aligned-purple?style=flat-square)](#)
[![Apache 2.0](https://img.shields.io/badge/📄_License-Apache_2.0-blue?style=flat-square)](LICENSE)
[![Open Source](https://img.shields.io/badge/🟦_Open_Source-Yes-informational?style=flat-square)](#)

### 📱 Tags
`mobile` · `ios` · `android` · `flutter` · `react-native` · `pwa` · `grants` · `notifications` · `workflows` · `offline-first` · `rbac` · `opengrantstack`

---

## 📊 Progress

| Area | Progress | Status |
|------|----------|--------|
| **Overall** | `██████░░░░░░░░░░░░░░` **30%** | 🟠 Prototype |
| Product Spec | `████████████░░░░░░░░` 60% | Draft complete |
| Architecture | `██████████░░░░░░░░░░` 50% | Defined |
| UI / Screens | `████░░░░░░░░░░░░░░░░` 20% | Early |
| Auth + RBAC | `██████░░░░░░░░░░░░░░` 30% | Aligned with Hub |
| Offline Support | `██░░░░░░░░░░░░░░░░░░` 10% | Planned |
| Push Notifications | `██░░░░░░░░░░░░░░░░░░` 10% | Planned |
| Tests + CI | `░░░░░░░░░░░░░░░░░░░░` 0% | Not started |

> Progress updates automatically once the org scanner (`scripts/scan-org.sh`) is run.

---

## 🧭 What this app does

The OpenGrantStack Mobile App is the **on-the-go companion** for grant officers, reviewers, and contributors.

| Capability | Description |
|------------|-------------|
| **Notifications** | Real-time alerts for new applications, review deadlines, approval requests, and ledger events |
| **Workflow Access** | View and act on multi-stage approval workflows from mobile |
| **Document Review** | Lightweight review of applications and supporting documents |
| **Contributor Insights** | Quick view of contribution activity and impact metrics |
| **Offline Mode** | Queue actions and sync when connectivity returns (planned) |
| **Secure Auth** | Role-based access aligned with GrantReady Hub RBAC |

---

## 🏗️ Architecture (high level)

```text
┌─────────────────────────────────────────────┐
│           Mobile Clients                    │
│     (iOS · Android · PWA)                   │
└─────────────────┬───────────────────────────┘
                  │ HTTPS / WebSocket
┌─────────────────▼───────────────────────────┐
│              API Gateway                    │
│     (Rate limiting · Auth · Routing)        │
└───────┬─────────────────────┬───────────────┘
        │                     │
┌───────▼────────┐   ┌────────▼──────────────┐
│ GrantReady Hub │   │ Contribution Ledger   │
│ (Workflows)    │   │ (Immutable events)    │
└────────────────┘   └───────────────────────┘
```

This repository focuses on the **client layer**. Backend services live in the sibling OpenGrantStack repositories.

---

## 🛠️ Tech direction (proposed)

| Layer | Preference | Notes |
|-------|------------|-------|
| Framework | Flutter **or** React Native | Final choice TBD after spike |
| State | Riverpod / Redux Toolkit | Depending on framework |
| Auth | OIDC + short-lived tokens | Aligned with Hub |
| Offline | Local queue + background sync | Critical for field use |
| Push | FCM + APNs | Via Integrations Service |
| Design | OpenGrantStack Design System | Shared components |

---

## 🚀 Quick start (once scaffolding lands)

```bash
# Clone
git clone https://github.com/OpenGrantStack/mobile-app.git
cd mobile-app

# Install (Flutter example)
flutter pub get

# Run
flutter run
```

> Exact commands will be finalized when the chosen framework and project structure are committed.

---

## 📁 Planned repository structure

```text
mobile-app/
├── src/                    # Application source
├── tests/                  # Unit + widget + integration tests
├── docs/                   # Architecture, screens, offline strategy
├── .github/
│   └── workflows/          # CI (lint, test, build)
├── scripts/                # Build & release helpers
├── configs/                # Environment & feature flags
├── examples/               # Sample flows
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── SECURITY.md
├── LICENSE                 # Apache 2.0
└── README.md               # ← this file
```

---

## 🔗 Related OpenGrantStack repositories

| Repo | Role |
|------|------|
| [`GrantReady-hub-SaaS`](https://github.com/OpenGrantStack/GrantReady-hub-SaaS) | Core collaboration & workflow engine |
| [`GrantReady-Ledger`](https://github.com/OpenGrantStack/GrantReady-Ledger) | Immutable contribution & event ledger |
| [`webhook-receiver`](https://github.com/OpenGrantStack/webhook-receiver) | GitHub event ingestion |
| [`GrantReady-Analytics`](https://github.com/OpenGrantStack/GrantReady-Analytics) | Dashboards & insights |
| [`design-system`](https://github.com/OpenGrantStack/design-system) | Shared UI components |
| [Org README](https://github.com/OpenGrantStack) | Full ecosystem overview |

---

## 🛡️ Security & compliance

- Role-based access control aligned with GrantReady Hub
- No long-lived secrets on device
- Audit-ready action logging (via Ledger)
- Follows OpenGrantStack SECURITY.md and responsible disclosure policy

See [SECURITY.md](SECURITY.md) (to be added).

---

## 🤝 Contributing

We welcome contributions of all kinds.

1. Read [CONTRIBUTING.md](CONTRIBUTING.md) (coming soon)
2. Follow the [Code of Conduct](CODE_OF_CONDUCT.md)
3. Open an issue or draft PR against the current milestone

---

## 📄 License

Licensed under the **Apache License 2.0**.  
See [LICENSE](LICENSE) for the full text.

---

**Part of the [OpenGrantStack](https://github.com/OpenGrantStack) ecosystem** — making grantmaking fair, efficient, and radically transparent.


# mobile-app
A mobile companion app for grant teams, providing notifications, workflow access, document review, and contributor insights on the go.

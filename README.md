# 📬 CTS - Correspondence Tracking System

An open-source, modern **Enterprise Correspondence Tracking System (CTS)** built with **ASP.NET Core (.NET 8)** and **Angular**, following **Clean Architecture** principles. 

Designed to help government entities, enterprises, and developers manage official incoming/outgoing correspondence, organizational hierarchies, multi-level approvals, and document archiving with native **Arabic (RTL)** and **English (LTR)** support.

---

## ✨ Key Features

- **Incoming & Outgoing Correspondence:** Create, route, track, and archive official letters and memos.
- **Organizational Hierarchy:** Manage departments, divisions, and employee reporting lines.
- **Workflow & Approvals:** Multi-level routing, digital endorsements, and action history tracking.
- **System Lookups:** Configurable importance levels, confidentiality levels, document types, and official seals.
- **Bilingual Support:** Full Arabic (RTL) and English (LTR) localization.
- **Security & Auth:** JWT Authentication with Role-Based Access Control (RBAC).

---

## 🏗️ Architecture & Tech Stack

### Backend
- **Framework:** ASP.NET Core Web API (.NET 8)
- **Architecture:** 4-Layer Clean Architecture (`API`, `Application`, `Domain`, `Infrastructure`)
- **Database:** SQL Server & Entity Framework Core
- **Patterns:** Repository, Unit of Work, Standardized `ApiResponse<T>`

### Frontend
- **Framework:** Angular (Standalone Components & Signals)
- **Styling:** Tailwind CSS & Angular Material
- **Localization:** `@ngx-translate/core` (RTL/LTR)

---

## 📂 Project Structure

```text
cts-correspondence-tracking-system/
├── src/
│   ├── Backend/
│   │   ├── CTS.API/
│   │   ├── CTS.Application/
│   │   ├── CTS.Domain/
│   │   └── CTS.Infrastructure/
│   └── Frontend/
│       └── cts-web/
├── docs/
│   └── architecture.md
└── README.md

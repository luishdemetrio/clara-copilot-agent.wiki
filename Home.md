# 👧 CLARA — Copilot License Assignment & Report Agent

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Platform](https://img.shields.io/badge/Platform-Microsoft%20Copilot%20Studio-blue)](https://copilotstudio.microsoft.com/)
[![Microsoft Graph](https://img.shields.io/badge/Microsoft%20Graph-v1.0%20%7C%20beta-purple)](https://learn.microsoft.com/graph/)
[![Dataverse](https://img.shields.io/badge/Data-Dataverse%20%7C%20SharePoint-green)](https://learn.microsoft.com/power-apps/maker/data-platform/)

**CLARA** is an AI agent built on Microsoft Copilot Studio that turns M365 Copilot license management from a spreadsheet exercise into a conversation. It monitors usage, surfaces idle licenses, manages a waitlist, reassigns seats with human approval, and keeps users informed — so every purchased seat is actually producing value.

| [Documentation](https://github.com/luishdemetrio/clara-copilot-agent) |  [1. Import CLARA to Copilot Studio](https://github.com/luishdemetrio/clara-copilot-agent/wiki/2.-Importing-CLARA-Agent-into-Copilot-Studio) | [2. Azure App Registration](https://github.com/luishdemetrio/clara-copilot-agent/wiki/3.-Azure-Application-Registration-guide) | [3. Configure Clara Custom Connector](https://github.com/luishdemetrio/clara-copilot-agent/wiki/4.-Clara-Custom-Connector) | [4. Configure Clara on Copilot Studio](https://github.com/luishdemetrio/clara-copilot-agent/wiki/5.-Configure-Clara-Copilot-Studio) |[5. Optional  Resources](https://github.com/luishdemetrio/clara-copilot-agent/wiki/1.-Create-the-Required-SharePoint-Lists) |
|---|---|---|---|---|---|

![](images/Clara.png)

---

## 🎯 Overview

Managing M365 Copilot licenses across a large organization is a recurring, manual, low-visibility task: who has a seat, who stopped using it, who is waiting, and who should get it next. CLARA answers those questions in natural language and executes the change with an approval step in between.

| Problem | What CLARA does |
|---|---|
| No visibility into who actually uses Copilot | Pulls the M365 Copilot usage report and ranks users by last activity per app |
| Idle seats sitting on inactive users | Flags them against a configurable inactivity threshold |
| Requests tracked in email and spreadsheets | Centralizes them in a SharePoint waitlist (or ServiceNow) |
| Reassignment is manual and error-prone | Reassigns individually or in bulk, always behind a confirmation |
| New users don't know where to start | Sends a welcome message with onboarding guidance |

![](images/clara_overview.png)

---

## ✨ Key Features

### 🔍 Usage Analytics & Reporting
- Copilot usage across Teams, Outlook, Word, Excel, PowerPoint, and Copilot Chat
- Identification of inactive and low-usage license holders
- Configurable inactivity thresholds and reporting periods (D7 / D30 / D90 / D180)
- Tenant-wide license overview: purchased, assigned, and available seats
- Breakdowns by Entra attributes (department, office location, manager)

### 📋 Waitlist Management
- SharePoint List (or ServiceNow) as the system of record
- Priority-based assignment by request date
- Automated status updates and requester notifications
- Full audit trail of who requested, who approved, and when

### 🔄 License Optimization
- **Individual reassignment** — move a seat between two named users
- **Bulk operations** — release idle seats and distribute them down the waitlist
- **New assignments** — assign to a new user directly or via group membership
- **Safety controls** — CLARA always summarizes the intended change and requires explicit confirmation before writing

### 📧 Automated Communications
- Nudges to low-usage license holders before a seat is reclaimed
- Welcome messages with usage guidance for new recipients
- Waitlist status updates
- Delivered via Power Automate (Outlook and Teams connectors)

### 🧭 Governance & Audit
- Every license change is traceable: requester, approver, timestamp, before/after state
- Telemetry and adoption history retained in Dataverse
- Least-privilege permission model (see [Permissions](#-permissions))

---

## 📦 Prerequisites

| Requirement | Notes |
|---|---|
| Microsoft 365 E3/E5 with Copilot | Base tenant licensing |
| **≥ 50 assigned Copilot licenses** | Required for usage telemetry to be returned — reports are suppressed below this threshold. See [Connect to the Microsoft Copilot Dashboard](https://learn.microsoft.com/viva/insights/org-team-insights/copilot-dashboard) |
| Microsoft Copilot Studio | Environment with a Dataverse database |
| Azure subscription | For the Entra app registration backing the custom connector |
| Power Platform environment | Premium connectors (custom connector + Dataverse) |
| Global Admin or User Admin | To grant admin consent for Graph permissions |

> ⚠️ **Reporting display names:** if *"Display concealed user, group, and site names"* is enabled in the M365 admin center, Graph usage reports return anonymized identifiers and CLARA cannot map usage to users. Disable it or accept anonymized reporting.

---

## 🏗 Architecture

```mermaid
graph TB
    A[CLARA Agent<br/>Copilot Studio] --> B[Custom Connector<br/>Microsoft Graph]
    A --> C[SharePoint Lists]
    A --> M[Dataverse Tables]
    A --> D[Power Automate]

    B --> E[Copilot Usage Reports]
    B --> K[subscribedSkus / licenseDetails]
    B --> N[Group membership<br/>group-based licensing]

    C --> F[Waitlist Management]
    M --> I[Clara Copilot Telemetry<br/>user profile + activity history]
    M --> P[Copilot Adoption Summary<br/>aggregated adoption]

    E --> H[Usage Analytics]
    K --> H
    N --> O[License Assignment]
    F --> O
    D --> G[Email Notifications]
    D --> L[Teams Notifications]
    G --> J[Automated Communications]
    L --> J
```

### Components

1. **CLARA Agent (Copilot Studio)**
   - Natural-language interface for IT administrators
   - Topics and instructions with mandatory confirmation before any write
   - Orchestrates the connector, Dataverse, SharePoint, and flows

2. **Custom Connector (Microsoft Graph)**
   - Application-permission calls to Graph for reporting, license, and group operations
   - Backed by an Entra app registration with client credentials

3. **SharePoint Integration**
   - Waitlist storage, request tracking, status updates, audit trail

4. **Dataverse Tables**
   - **Clara Copilot Telemetry** — the single store for Copilot-licensed users: Entra profile attributes plus per-user activity history, retained beyond the Graph report window. *(Replaces the former "CLARA User Profile" table, which has been consolidated into this one.)*
   - **Copilot Adoption Summary** — aggregated adoption trends over time

5. **Power Automate**
   - Email and Teams notifications, scheduled sync jobs, workflow triggers

---

## 🔌 Connector Operations

### Reporting & user lookup
| # | Operation | Graph call |
|---|---|---|
| 1 | Copilot usage detail | `GET /beta/reports/getMicrosoft365CopilotUsageUserDetail(period='D30')` |
| 2 | User Entra profile | `GET /v1.0/users/{email}` |
| 3 | Get user by email | `GET /v1.0/users/{email}` |
| 4 | Search users by name | `GET /v1.0/users` |
| 5 | License overview (purchased / assigned / available) | `GET /v1.0/subscribedSkus` |
| 6 | Profile of all Copilot-licensed users | `GET /beta/users` |

### License & group management
| # | Operation | Graph call |
|---|---|---|
| 7 | Add user to group | `POST /v1.0/groups/{groupId}/members/$ref` |
| 8 | Remove user from group | `DELETE /v1.0/groups/{groupId}/members/{userId}/$ref` |
| 9 | Check membership | `GET /v1.0/groups/{groupId}/members/{userId}` (200 / 404) |
| 10 | Licensed members of a group (syncs *Clara Copilot Telemetry*) | `GET /beta/groups/{groupId}/members` |
| 11 | Check a user's licenses | `GET /v1.0/users/{userId}/licenseDetails` |
| 12 | Assign / remove a license directly | `POST /v1.0/users/{userId}/assignLicense` |

> 🔒 **Group-based licensing:** operations 7–10 require a **static security group** assigned the Copilot SKU. Dynamic membership groups are **not supported** — membership is computed by Entra and cannot be changed via the API.

---

## 🔑 Permissions

Granted as **application permissions** on the app registration, with admin consent:

| Permission | Used for |
|---|---|
| `Reports.Read.All` | Copilot usage reports |
| `User.Read.All` | User profiles and Entra attributes |
| `Organization.Read.All` | `subscribedSkus` — tenant license inventory |
| `User.ReadWrite.All` | Direct license assignment / removal |
| `GroupMember.ReadWrite.All` | Group-based license assignment |
| `LicenseAssignment.Read.All` | Reading license assignments on users and groups
 |

Plus, in Power Platform: SharePoint site access for the waitlist, Dataverse table privileges for the CLARA tables, and a shared connection for the custom connector.

---

## 💡 Usage Examples

```text
🔍 Monitor usage
"Show me all users who haven't used Copilot in the last 30 days"
"How many Copilot licenses do we have available?"
"Break down Copilot licenses by office location"

🔄 Reassign
"Reassign the license from john.doe@company.com to jane.smith@company.com"

📋 Waitlist
"Assign a Copilot license to the next person on the waitlist"
"Who is on the waitlist?"

📊 Bulk
"Reassign unused licenses to waitlist users"

📧 Communicate
"Send a reminder to everyone who hasn't used Copilot in 60 days"
```

---

## 🚀 Deployment

Follow the numbered guides in the table at the top of this page, in order. The [deploy/README.md](https://github.com/luishdemetrio/clara-copilot-agent/blob/main/deploy/README.md) in the repo always carries the latest packaged solution.

**Optional integrations**
- **ServiceNow** — use ServiceNow as the request system of record instead of the SharePoint waitlist
- **Teams** — publish CLARA as a Teams app for the IT admin group
- **Multi-tenant** — the custom connector supports multi-tenant app registration for partner/MSP scenarios

> 🔁 **Upgrading from an earlier release:** the `CLARA User Profile` table has been retired and its data consolidated into `Clara Copilot Telemetry`. After importing the current solution, verify the sync flow points at the telemetry table before removing the legacy table from your environment.

---

## ⚠️ Limitations & Known Constraints

- Usage telemetry requires **≥ 50 assigned Copilot licenses**; below that, Graph returns no report data
- Graph usage reports lag activity by up to **48 hours** — the `Clara Copilot Telemetry` table preserves longer history
- Dynamic Entra groups cannot be used for group-based assignment
- `beta` Graph endpoints are used for usage reporting and group member expansion, and are subject to change
- Concealed-names policy anonymizes report identifiers (see Prerequisites)

---


## 🤝 Contributing

Contributions welcome — see the [Contributing Guidelines](CONTRIBUTING.md) for code standards, the pull request process, issue reporting, and feature requests.

## 📄 License

MIT — see [LICENSE](https://opensource.org/license/MIT).

## 🙋‍♀️ Support

- **Issues**: [GitHub Issues](https://github.com/luishdemetrio/clara-copilot-agent/issues)
- **Discussions**: [GitHub Discussions](https://github.com/luishdemetrio/clara-copilot-agent/discussions)
- **Documentation**: [Wiki](https://github.com/luishdemetrio/clara-copilot-agent/wiki)

## 🌟 Acknowledgments

- The Microsoft Copilot Studio team for the platform
- Microsoft Graph for comprehensive M365 integration
- The enterprise IT community for the feedback and real-world requirements that shaped CLARA

---

**⭐ If CLARA helps optimize your M365 Copilot license management, please star the repository!**

Made with ❤️ for enterprise IT teams worldwide.

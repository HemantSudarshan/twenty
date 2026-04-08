# Architecture Design: AI RAG Lead Generation Platform

This document outlines the architecture of the Twenty project and details how its enterprise-grade foundation can be customized to build your AI-based Lead Generation and Management Platform.

## Platform Flow Diagram

```mermaid
graph TD
    %% Main System Definition
    subgraph MainSystem [MAIN CENTRAL SYSTEM / ADMIN PLATFORM]
        direction TB
        subgraph TechStack [Tech Stack]
            direction LR
            NestJS[NestJS Backend]
            GraphQL[GraphQL / REST]
            Postgres[(PostgreSQL)]
            Redis[(Redis / BullMQ)]
            React[React / Vite / Jotai]
            Nx[Nx Monorepo]
        end
        subgraph Components [Core Components]
            direction LR
            API[API Layer / Webhooks]
            RBAC[Role-Based Access Control]
            DataModel[Dynamic Data Model / Custom Objects]
            Workflows[Workflows & Automation Engine]
        end
        TechStack --> Components
    end

    %% Entities
    subgraph AzureRAG [ENTITY 1: Azure Audio/Text RAG Layer]
        direction TB
        AzureTech[Tech: Azure Cognitive Services, OpenAI, Functions]
        AzureObj[Objects: Audio RAG, Text RAG, Call Logs, Raw Leads]
    end

    subgraph Handoff [ENTITY 2: Handoff Interface]
        direction TB
        HandoffTech[Tech: WebSockets, GraphQL Subscriptions, React Widgets]
        HandoffObj[Objects: HandoffRequest, Chat Session, Notifications]
    end

    subgraph AgentDashboard [ENTITY 3: Personalized Agent Dashboard]
        direction TB
        DashTech[Tech: React, Twenty Views, Role-level Row Security]
        DashObj[Objects: Assigned Leads, Custom Views, Insurance Policies]
    end

    %% Flow/Connections
    AzureRAG -- "1. Captures Lead Data / Call Logs (REST/GraphQL POST)" --> API
    AzureRAG -- "2. Emergency Handoff Trigger (Webhook)" --> API

    API -- "3. Publishes Real-time Event via Redis" --> Handoff
    Handoff -- "4. Connects human agent to Lead (Chat/Call)" --> AgentDashboard

    Components -- "5. Admins configure Workflows & Assignment" --> DataModel
    DataModel -- "6. Serves strictly filtered data based on State/Insurance Type" --> AgentDashboard

    %% Styling
    classDef main fill:#1e3a8a,stroke:#3b82f6,stroke-width:2px,color:#fff;
    classDef edge fill:#065f46,stroke:#10b981,stroke-width:2px,color:#fff;
    classDef bridge fill:#7c2d12,stroke:#f97316,stroke-width:2px,color:#fff;
    classDef user fill:#4c1d95,stroke:#8b5cf6,stroke-width:2px,color:#fff;

    class MainSystem main;
    class AzureRAG edge;
    class Handoff bridge;
    class AgentDashboard user;
```

## 1. The Foundation: Twenty Architecture Overview

Twenty is a modern, open-source CRM built with scaling, robustness, and customizability in mind. It uses a scalable monorepo structure managed by Nx.

### Core Stack
*   **Backend:** Node.js with **NestJS**. Provides a robust, heavily modular enterprise-grade architecture.
*   **API Layer:** **GraphQL** (with Apollo) and REST endpoints for highly efficient data querying and integration.
*   **Database:** **PostgreSQL** for relational data storage, allowing dynamic schema management (Custom Objects and Fields).
*   **Caching & Queues:** **Redis** and **BullMQ** for background jobs (e.g., handling heavy AI webhooks, sending notifications, processing lead assignments).
*   **Frontend:** **React** structured with Vite, using **Jotai** for state management and Linaria for styling.
*   **Structure:** **Nx Monorepo**, dividing the app into distinct packages (`twenty-front`, `twenty-server`, `twenty-ui`, etc.) to keep code modular and maintainable.

### Why this fits your use case
Twenty natively supports dynamic entity creation (Custom Objects), granular Role-Based Access Control (RBAC), and customizable views (Tables, Kanbans, Dashboards). This acts as the perfect "low-code/no-code" backend capability you require for future customers.

---

## 2. Platform Architecture Mapping

Your platform consists of four main entities. Here is how they map onto the Twenty architecture.

### Entity 1: Azure Audio & Text RAG (The Edge/AI Layer)
*   **Location:** Hosted securely in Azure.
*   **Function:** Handles inbound/outbound calls and text interactions, collects lead data.
*   **Integration:** Acts as a client to your Twenty backend. When a lead is captured or a call ends, this Azure entity sends structured JSON payloads via REST/GraphQL API to your backend, creating a new `Lead` record or updating an existing one.

### Entity 2: The Handoff Interface (The Bridge Layer)
*   **Function:** Smooth transition from AI agent to human agent.
*   **Architecture Approach:** Build this directly inside the Twenty ecosystem using **WebSockets / GraphQL Subscriptions**.
*   **How it works:**
    *   When the lead selects "connect me to an agent", the Azure RAG fires an emergency API call to Twenty.
    *   Twenty receives this and publishes a real-time event via Redis/GraphQL Subscriptions.
    *   The assigned agent's frontend (React) receives the event instantly, popping up a live chat interface or call module.
    *   For calling, Twilio or Azure Communication Services can be integrated into a new frontend package (e.g., `packages/twenty-communications`).

### Entity 3: Main Agent System (Central Admin Platform)
*   **Function:** Master dashboard for the admin to view all leads and route them.
*   **Architecture Approach:** This is Twenty's core CRM engine.
*   **How it works:**
    *   Admins log into the main Twenty interface.
    *   You define Custom Objects for `Lead`, `Insurance Policy`, and `Agent Profile`.
    *   Using Twenty's native filtering and workflows, admins can view incoming AI leads. Currently, assignment is manual (changing the "Assigned To" field). In the future, you can implement an AI routing engine using BullMQ to process leads and assign them automatically based on custom fields like "Insurance Type" or "State".

### Entity 4: Personalized Agent Dashboard
*   **Function:** Specific views for human agents based on their allowed categories (State, Insurance Type).
*   **Architecture Approach:** Utilize Twenty's granular Workspace and View systems combined with Role-Based Access Control (RBAC).
*   **How it works:**
    *   Agents log into the same React frontend but have a restricted Role.
    *   The backend enforces Row-Level Security / API filtering so an agent only sees `Lead` records where `Lead.assignedAgentId == CurrentUser.id` OR `Lead.insuranceType IN CurrentUser.allowedTypes`.
    *   The frontend displays a personalized Kanban or Table view for their specific workflow.

---

## 3. Required Modules and Code Structure

To build your platform using this codebase as inspiration/foundation, you will need to implement or utilize the following structural modules:

### A. API Integration Module (`packages/twenty-server/src/modules/webhooks-or-api`)
*   **Controller (`rag-integration.controller.ts`):** Exposes endpoints like `POST /api/leads/ai-capture` for Azure to securely send data.
*   **Service (`rag-integration.service.ts`):** Validates the incoming payload, sanitizes it, and maps it to the internal `Lead` database structure.
*   **Queue (`ai-processing.processor.ts`):** Uses BullMQ to asynchronously process large call transcripts without blocking the API response to Azure.

### B. Real-Time Handoff Module (`packages/twenty-server/src/modules/realtime`)
*   **Gateway/Resolver:** A NestJS WebSocket Gateway or GraphQL Subscription resolver.
*   **Channels:** Channels for `agent-{id}-alerts` to push immediate notifications when a user requests a human handoff.

### C. Data Modeling (Database / ORM Layer)
*   You will leverage the metadata schema engine to define entities. Instead of hardcoding, use the CRM's dynamic capabilities to define:
    *   `Lead` (Fields: Name, Phone, State, Insurance Category, Transcript, AI Summary).
    *   `HandoffRequest` (Fields: Lead ID, Requested At, Status, Channel [Call/Chat]).

### D. Frontend Handoff / Communications Widget (`packages/twenty-front/src/modules/communications`)
*   A custom React module (e.g., a floating UI widget) using `@floating-ui/react` and `framer-motion` (already in `package.json`).
*   It subscribes to the GraphQL real-time alerts. When an alert arrives, it displays a toast notification: "Lead John Doe requires immediate human chat handoff!"

### E. RBAC and Filtering Module (`packages/twenty-server/src/modules/auth` & `workspace`)
*   Extend the current authentication to support strict domain-level filtering.
*   Logic required: When fetching leads, inject a dynamic WHERE clause based on `user.insuranceSpecialties` and `user.statesAllowed`.

## 4. Path Forward for Low-Code/No-Code Customization

By adopting this metadata-driven architecture:
1.  **Do not hardcode business logic for future clients.** Instead of hardcoding "Health Insurance", use the system's dynamic Custom Fields.
2.  **Webhooks & Workflows:** The system already supports generic Webhooks. When a new customer buys your platform, they can visually configure webhooks to send data to their own external systems, completely low-code.
3.  **UI Views:** The React frontend (using Jotai for view state) allows users to create saved "Views" (e.g., "Texas Auto Insurance Leads"). This enables customers to personalize their backend without touching the React code.

This architecture is robust, highly decoupled, and perfectly suited to scale from your current manual-assignment MVP to a fully automated, AI-driven enterprise platform.
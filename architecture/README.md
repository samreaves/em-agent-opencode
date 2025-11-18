# Architecture Documentation

This directory contains the architectural blueprints and decision records for the Engineering Manager Agent application.

## Diagrams

*   **[System Context](./system_diagram.mermaid):** Illustrates the high-level interaction between the Angular frontend, FastAPI backend, and data infrastructure.
*   **[Agent Workflow](./agent_flow.mermaid):** details the internal logic loop of the LangGraph agent.

## Architecture Decision Records (ADR)

### 1. Frontend Framework: Angular 19
*   **Decision:** Use Angular 19 (latest) with Tailwind CSS.
*   **Context:** The user's business environment primarily utilizes Angular. Aligning with this expertise reduces context switching and enables easier maintenance by the existing team.
*   **Benefit:** Robust signal-based reactivity for real-time chat, strict typing, and a structured component architecture suitable for enterprise-grade applications.

### 2. Database: PostgreSQL with pgvector
*   **Decision:** Use a single PostgreSQL instance for both relational data and vector embeddings.
*   **Context:** The application requires standard relational data (Reminders, Tasks) and semantic search capabilities (Notes).
*   **Alternatives Considered:** SQLite + ChromaDB (simpler local setup), Pinecone (managed service).
*   **Reasoning:** PostgreSQL allows for ACID compliance on critical data while `pgvector` provides high-performance vector search within the same query interface. This simplifies the stack (one database to manage/backup) and allows for seamless joining of relational and vector data. It is also easily containerized for local development.

### 3. Observability: Self-Hosted Langfuse
*   **Decision:** Deploy Langfuse via Docker alongside the application.
*   **Context:** LLM applications require deep visibility into agent reasoning, token usage, and latency.
*   **Reasoning:** Keeping observability decoupled from the main user interface prevents bloat. Self-hosting ensures data privacy and allows the developer to inspect traces without relying on an external SaaS during development.

### 4. Agent Framework: LangChain + LangGraph
*   **Decision:** Use LangGraph for state management.
*   **Context:** The agent needs to maintain state (chat history), handle cycles (retry logic), and make multi-step decisions (search -> analyze -> answer).
*   **Reasoning:** LangGraph provides a directed cyclic graph (DCG) architecture that is superior to linear chains for building "agentic" behaviors that require loops and persistence.

### 5. Notifications: WebSocket + APScheduler
*   **Decision:** Use Python's `APScheduler` for background checks and WebSockets for delivery.
*   **Context:** The agent must proactively reach out to the user when a reminder is due.
*   **Reasoning:** Polling via HTTP from the client is inefficient. A server-side scheduler ensures reliability even if the browser tab is closed (persisting until the next connection). WebSockets provide the "real-time" alert experience required for a modern chat app.

### 6. Database Migrations: Alembic
*   **Decision:** Use Alembic for schema management.
*   **Context:** The data model is expected to evolve (e.g., adding `DirectReports` or `Projects` tables).
*   **Reasoning:** Alembic provides a robust, version-controlled history of schema changes, allowing for safe upgrades and downgrades without manual SQL wrangling.

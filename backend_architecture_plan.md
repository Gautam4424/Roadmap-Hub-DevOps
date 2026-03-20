# RoadmapHub Full System Architecture

This document blueprints the entire end-to-end architecture, encompassing the Client layer, Edge network, FastAPI Microservices, Data layers, and Observability infrastructure.

## Architecture Visualization

```mermaid
flowchart TD
    classDef client fill:#3b82f6,stroke:#2563eb,stroke-width:2px,color:#fff
    classDef edge fill:#f59e0b,stroke:#d97706,stroke-width:2px,color:#fff
    classDef service fill:#10b981,stroke:#059669,stroke-width:2px,color:#fff
    classDef data fill:#6366f1,stroke:#4f46e5,stroke-width:2px,color:#fff
    classDef infra fill:#64748b,stroke:#475569,stroke-width:2px,color:#fff

    subgraph ClientLayer ["Client Layer"]
        React["React App (Vite/TS/Tailwind)"]:::client
        Mobile["Mobile Browser"]:::client
    end

    subgraph EdgeLayer ["Edge / CDN / Hosting"]
        CF["Cloudflare CDN\n(DDoS, WAF, DNS)"]:::edge
        Vercel["React Static Hosting\n(Vercel/Netlify)"]:::client
    end

    subgraph GatewayLayer ["API Gateway"]
        Nginx["Nginx Reverse Proxy\n(SSL, Rate Limit 10r/s, CORS, Gzip)"]:::edge
    end

    subgraph ServiceLayer ["Services (FastAPI / Docker)"]
        Auth["Auth Service\n(/auth/*)"]:::service
        Roadmap["Roadmap Service\n(/roadmaps/*)"]:::service
        Progress["Progress Service\n(/progress/*)"]:::service
        Admin["Admin Service\n(/admin/*)"]:::service
    end

    subgraph DataLayer ["Data Layer"]
        PG[("PostgreSQL 16\n(Primary DB)")]:::data
        Redis[("Redis 7\n(Cache & Sessions, LRU)")]:::data
        S3[("S3 Object Store\n(Static Assets, Backups)")]:::data
    end

    subgraph InfraObs ["Observability & Infrastructure"]
        Docker["Docker Compose / K8s (HPA, Rolling Deploy)"]:::infra
        CI["GitHub Actions (CI/CD) + Alembic"]:::infra
        Mon["Sentry + Prometheus + Grafana Loki + Betterstack"]:::infra
    end

    %% Routing Flow
    ClientLayer --> CF
    CF --> Vercel
    CF --> Nginx
    Nginx --> Auth
    Nginx --> Roadmap
    Nginx --> Progress
    Nginx --> Admin

    %% Data Flow
    Auth --> PG
    Auth --> Redis
    Roadmap --> PG
    Roadmap --> Redis
    Progress --> PG
    Admin --> PG
    Admin --> S3
```

---

## Detailed Components Map

### 1. Client Layer
*   **React App**: Vite · TypeScript · Tailwind CSS.
*   **Compatibility**: Shared build for both Desktop and Mobile browsers.

### 2. Edge / CDN
*   **Cloudflare CDN**: Handles DDoS protection, Web Application Firewall (WAF), caching, and DNS mapping.
*   **Hosting Context**: React static hosting distributed globally primarily via Vercel or Netlify.

### 3. API Gateway
*   **Nginx Reverse Proxy**:
    *   SSL termination.
    *   Strict rate limiting (`10 requests / sec`).
    *   CORS configuration and standard security headers.
    *   Gzip compression for payload optimization.

### 4. Services Layer (Python / FastAPI)
*   **Auth Service**: `POST /auth/register`, `POST /auth/login`, `POST /auth/refresh`, `POST /auth/logout`
*   **Roadmap Service**: `GET /roadmaps`, `GET /roadmaps/{slug}`, `GET /categories`. Cached in Redis for 5 minutes.
*   **Progress Service**: `GET /progress/{id}`, `POST /progress/toggle`, `DELETE /progress/{id}`. Operates on an UPSERT pattern.
*   **Admin Service**: `POST /admin/roadmaps`, `POST /admin/nodes`, `POST /admin/resources`, `PATCH /admin/publish`.

### 5. Data Layer
*   **Primary Database (PostgreSQL 16)**:
    *   `users`, `user_sessions`
    *   `categories`, `roadmaps`, `roadmap_nodes` (tree structure)
    *   `resources`
    *   `user_progress`
*   **Cache & Sessions (Redis 7)**:
    *   `roadmap:{slug}` TTL 5m
    *   `roadmaps:list` TTL 5m
    *   `ratelimit:{ip}` TTL 60s
    *   Refresh token lookup mechanisms.
    *   LRU (Least Recently Used) eviction policy.
*   **File Storage (S3 / Object Store)**:
    *   Daily DB backups (30-day retention).
    *   Roadmap icons, images, and user avatars.
    *   Exported PDF files.

### 6. Infrastructure & Observability
*   **Infrastructure Management**:
    *   **Docker Compose**: Single-command startup for local development.
    *   **Kubernetes**: Production deployment utilizing HPA (Horizontal Pod Autoscaling) and rolling deployment strategies.
    *   **GitHub Actions**: Continuous Integration (CI) and Automation (CD).
    *   **Alembic**: Database migrations and versioning operations.
*   **Monitoring & Telemetry**:
    *   **Sentry**: For error tracking, distributed traces, and release monitoring.
    *   **Prometheus**: For harvesting metrics via `/metrics` endpoint scrapers.
    *   **Grafana + Loki**: Customizable dashboards and rich log querying capabilities.
    *   **Betterstack**: Heartbeat & Uptime monitoring via `/healthz` pings.

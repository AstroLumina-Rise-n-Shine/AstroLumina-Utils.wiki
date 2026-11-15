# Technology Stack — AstroLumina

A complete inventory of technologies, tools, and services used across the AstroLumina project, organised by category.

---

## 🤖 AI & Productivity

AI-assisted development tools and productivity extensions.

| Tool | Role | Details |
|------|------|---------|
| [OpenCode](https://opencode.ai/) | AI Coding Harness | Primary AI agent interface (Agnes). Drives workflow, skills, sub-agents, and tool orchestration. |
| [Oh-My-Opencode-Slim](https://github.com/alvinunreal/oh-my-opencode-slim) | OpenCode Plugin | Workflow orchestration extension — skills, commands, and agent management. |
| [Free LLM API](https://github.com/OuterSpacee/free-ai-apis) | AI Model Aggregator | Exposes AI models (including Agnes by Sapiens AI) via an OpenAI-compatible API. |
| [Composio](https://composio.dev/) | MCP Aggregator | Aggregates multiple MCP servers into one, enabling external tool access from OpenCode. |

---

## ☁️ Infrastructure & Cloud

Hosting, storage, networking, and CI/CD platforms.

| Tool | Role | Details |
|------|------|---------|
| [Floci](https://floci.io/) | Local AWS Emulator | Local AWS alternative for labs and learning — S3, DynamoDB, IAM, EC2, Lambda, and more. |
| [Cloudflare Pages](https://pages.cloudflare.com/) | Frontend Hosting | Production hosting for the React/Vite SPA. Global CDN, automatic CI from git. |
| [Render](https://render.com/) | API Hosting | Hosts Node.js micro-APIs (AstrologyAPI, BookingAPI, PaymentAPI). Automatic builds from git. |
| [Cloudflare R2](https://developers.cloudflare.com/r2/) | Object Storage | S3-compatible bucket for PDFs, images, and static assets. Zero egress fees. |
| [Supabase](https://supabase.com/) | PostgreSQL Database | Alternative to D2 for structured data with built-in auth. Used in select contexts. |
| [Cloudflare D1](https://developers.cloudflare.com/d1/) | SQLite Edge Database | D1 backs `event_attendees` (events) — a serverless SQLite database via Cloudflare. |
| [Tailscale](https://tailscale.com/) | Peer-to-Peer VPN | Secure private networking between machines without public exposure. |
| [Tailscale MagicDNS](https://tailscale.com/kb/1081/magicdns) | Internal Mesh DNS | Automatic hostname resolution across the Tailscale network (`*.ts.net`). |
| [Doppler](https://doppler.com/) | Secret Manager / Vault | Centralised management of environment variables and secrets across all environments (dev / staging / prod). |
| [GitHub Actions](https://github.com/features/actions) | CI/CD Pipeline | Automations for linting, testing, security scans, Docker image builds, and deployments. |
| [GitHub Packages](https://github.com/features/packages) | Artifact & Image Registry | Private Docker image and npm package registry (`ghcr.io`). |
| [GitHub CodeQL](https://codeql.github.com/) | Static Security Analysis | SAST integration in GitHub — detects vulnerabilities in source code. |
| [Semgrep](https://semgrep.dev/) | Static Code Scanner | Custom rules for project-specific catch-points (not just security). |
| [Trivy](https://github.com/aquasecurity/trivy) | Container & Config Scanner | Vulnerability scanning for Docker images and Kubernetes / Helm configurations. |
| [Gitleaks](https://github.com/gitleaks/gitleaks) | Secret Leak Scanner | Detects accidentally committed API keys, tokens, and other secrets in source code. |

---

## 💳 External Services & Integrations

Third-party services integrated into the application for specific functionality.

| Service | Role | Details |
|---------|------|---------|
| [Stripe](https://stripe.com/) | Payment Processor | Originally integrated; gradually migrated to Revolut Pay for direct payments. |
| [Revolut Pay](https://revolut.com/business/features/revolut-pay) | Payment Processor | Primary payment provider. Merchant API + Embedded Checkout (Revolut JS SDK). |
| [Clerk](https://clerk.com/) | Authentification & User Management | Clerk provides full-stack authentication and user management with products such as Organizations, Billing, and more. |
| [Botpress](https://botpress.com/) | Chatbot AI | Chatbot AI embedded in the Frontend (bottom right) for visitor assistance, integrated via Webchat SDK. |
| [Resend](https://resend.com/) | Email Delivery | Transactional emails for booking confirmations and digital product delivery. |
| [Cal.com](https://cal.com/) | Booking System | Syncs available time slots for consultations (consumed by BookingAPI). |
| [Sentry](https://sentry.io/) | Sole Observability Platform — Errors, Tracing, Replay & Profiling | The only observability/telemetry service in the stack (PostHog removed; no analytics SDKs shipped). **Error tracking:** unhandled exceptions and React error-boundary crashes on the frontend, plus runtime/server errors in AstrologyAPI, BookingAPI and PaymentAPI. **Performance tracing:** distributed traces for API requests (100% sampling on critical endpoints) and frontend navigation/load transactions (10% in production, 100% in development). **Session Replay:** frontend-only replay with text/media unmasked and inputs masked, sampled at ~5% of sessions and 100% of sessions that hit an error, to stay inside the free tier. **Profiling:** continuous JS profiling on all four services (`profilesSampleRate`), linked to traces. **Release tracking:** every deployment creates a Sentry release, injects `sourceMappingURL` into the build and uploads source maps from CI/CD, so stack traces point at TypeScript sources and releases link back to Git commits. **User context:** automatic `id` / `email` tagging from the authenticated user. **Alerting:** error-rate and performance alerts routed to the team. Organised as four projects: `astrolumina-frontend`, `astrolumina-astrology-api`, `astrolumina-booking-api`, `astrolumina-payments-api`. |
| [RapidAPI — Astrologer](https://rapidapi.com/) | Astrology API | Third-party astrology computation service accessed via RapidAPI (consumed by AstrologyAPI). |

---

## 🖥️ Virtualisation & Servers

Physical / virtual infrastructure powering the Kubernetes cluster.

| Tool | Role | Details |
|------|------|---------|
| [KVM / libvirt](https://www.linux-kvm.org/) | Linux Hypervisor | Virtual machines on dedicated servers (control-plane + workers). |
| [Hyper-V](https://learn.microsoft.com/en-us/virtualization/hyper-v-on-windows/) | Windows Hypervisor | Alternative on Windows hosts for labs and local development. |
| [RKE2](https://rke2.io/) | Kubernetes Distribution | Certified K8s distribution optimised for edge and self-hosted environments. |

---

## 🛠️ Infrastructure as Code & Configuration

Tooling for defining and managing infrastructure declaratively.

| Tool | Role | Details |
|------|------|---------|
| [Ansible](https://docs.ansible.com/) | Server Configuration | Playbooks for RKE2 node setup — prerequisites, server and agent roles. |
| [Terraform](https://www.terraform.io/) | Infrastructure as Code | Reusable modules for KVM VMs and AWS resources (Floci labs). |
| [Helm](https://helm.sh/) | Kubernetes Templating | `astrolumina` chart with per-environment values (dev / staging / production). |
| [ArgoCD](https://argoproj.github.io/cd/) | GitOps CD for K8s | Automatic synchronisation of Kubernetes state from Git. |
| [Traefik](https://traefik.io/) | Ingress Controller | HTTP/HTTPS routing, middleware, auto-TLS, and dashboard. Used in both K8s and Docker Compose. |

---

## 🐳 Containerisation & Orchestration

Tooling for building and running containers.

| Tool | Role | Details |
|------|------|---------|
| [Docker](https://www.docker.com/) | Containerisation | Image builds, Compose files, local development. |
| [Podman](https://podman.io/) | Daemonless Containers | Docker-compatible alternative (rootless, CLI-compatible). |
| [Kubernetes](https://kubernetes.io/) | Container Orchestration | RKE2 cluster with blue-green deployments, HPA, and NetworkPolicies. |
| [Prometheus](https://prometheus.io/) | Metrics & Alerting | Metric scraping from all services (Node Exporter, cAdvisor, custom exporters). |
| [Grafana](https://grafana.com/) | Metrics Dashboards | Visual dashboards across all environments (Uptime, Error Rate, RPS). |

---

## 🧱 Application Stack

Technologies used in each application across the AstroLumina stack.

| Layer | Tech | Details |
|-------|------|---------|
| **Frontend** | [React](https://react.dev/) + [TypeScript](https://www.typescriptlang.org/) | SPA with React Router, strict TypeScript typing. |
| **Build** | [Vite](https://vitejs.dev/) | Fast bundler with HMR and optimised production builds. |
| **Styling** | [Tailwind CSS](https://tailwindcss.com/) | Utility-first CSS with a dark cosmic theme. |
| **Backend (all APIs)** | [Node.js](https://nodejs.org/) + [Express](https://expressjs.com/) | REST HTTP servers in TypeScript with Zod validation. |
| **Database clients** | [Cloudflare D1](https://developers.cloudflare.com/d1/) + [R2 SDK](https://developers.cloudflare.com/r2/) | Direct interaction with D1 (SQLite) and R2 (S3-compatible) from Node. |
| **Monitoring** | [Sentry](https://sentry.io/) + [Prometheus](https://prometheus.io/) | Error tracking + custom per-service metrics. |
| **Payments** | [Revolut Checkout SDK](https://developer.revolut.com/docs/sdks/merchant-web-sdk/payment-methods/embedded-checkout) | Embedded checkout supporting card, Google Pay, Apple Pay, and Revolut Pay. |
| **Email** | [Resend](https://resend.com/) | Transactional email API for booking confirmations and product delivery. |

---

## 📊 Simplified Architecture Diagram

```mermaid
flowchart TD
    CF["Cloudflare Pages\nFrontend — React / Vite / Tailwind\nSPA · Revolut Checkout · Sentry"]
    TF["Traefik Ingress\nK8s / Docker Compose"]

    subgraph K8S["RKE2 Kubernetes Cluster"]
        CP["Control Plane"]
        W1["Worker 01\nblue"]
        W2["Worker 02\ngreen"]
        ARGO["ArgoCD · Helm"]
        MON["Prometheus · Grafana"]
    end

    AA["AstrologyAPI\nNode/Express · RapidAPI · Sentry"]
    BA["BookingAPI\nNode/Express · Cal.com · Resend"]
    PA["PaymentAPI\nNode/Express · Revolut API · Sentry"]

    R2["Cloudflare R2\nPDFs · Images"]
    D1["Cloudflare D1\nevent_attendees"]
    DP["Doppler\nSecrets"]

    CF -->|HTTPS| TF
    TF --> AA
    TF --> BA
    TF --> PA
    AA --> K8S
    BA --> K8S
    PA --> K8S
    K8S --> R2
    K8S --> D1
    K8S --> DP
```

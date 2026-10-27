# Technology Stack — AstroLumina

Lista completă de tehnologii, tooluri și servicii folosite în proiectul AstroLumina, organizate pe categorii.

---

## 🤖 AI & Productivity

Tooluri utilizate pentru dezvoltare asistată de AI și productivitate.

| Tool | Rol | Detalii |
|------|-----|---------|
| [OpenCode](https://github.com/opencode-ai/opencode) | AI Coding Harness | Interfața principală de lucru cu agentul AI (Agnes). Ghidează fluxul de lucru, skill-urile, sub-agentele. |
| [Oh-My-Opencode-Slim](https://github.com/oh-my-opencode/oh-my-opencode-slim) | Plugin OpenCode | Extensie pentru orchestrarea workflow-urilor, skill-uri, comandă și integrări suplimentare. |
| [Free LLM API](https://github.com/freellmapi/freellmapi) | Aggregator modele AI | Expune modele AI (incluzând Agnes de la Sapiens AI) printr-un API compatibil OpenAI. |
| [Composio](https://github.com/ComposioHQ/composio) | Aggregator MCPs | Aggregă mai mulți MCP servers într-un singur loc, facilitând accesul la tooluri externe din OpenCode. |

---

## ☁️ Infrastructură & Cloud

Platforme și servicii cloud folosite pentru găzduire, stocare, rețea și CI/CD.

| Tool | Rol | Detalii |
|------|-----|---------|
| [Floci](https://github.com/fiddi/floci) | Emulator AWS local | Alternativă locală la AWS pentru lab-uri și învățare (S3, DynamoDB, IAM, EC2, Lambda, etc.). |
| [Cloudflare Pages](https://pages.cloudflare.com/) | Host frontend | Găzduirea aplicației React/Vite în producție. CDN global, CI automat din git. |
| [Render](https://render.com/) | Host API-uri | Găzduirea micro-API-urilor Node.js (AstrologyAPI, BookingAPI, PaymentAPI). Build automat din git. |
| [Cloudflare R2](https://developers.cloudflare.com/r2/) | Stocare obiecte | Bucket S3-compatible pentru PDF-uri, imagini și alte resurse statice. Fără egress fees. |
| [Supabase](https://supabase.com/) | Bază de date PostgreSQL | Alternativă la D2 pentru date structurate cu auth integrat. Folosită în anumite contexte. |
| [Cloudflare D1](https://developers.cloudflare.com/d1/) | Bază de date SQLite | D1 este folosită pentru `event_attendees` (evenimente) — SQLite edge database prin Cloudflare. |
| [Tailscale](https://tailscale.com/) | VPN peer-to-peer | Conexiuni securizate între mașinile din echipă fără expunere publică. |
| [Tailscale MagicDNS](https://tailscale.com/kb/1081/magicdns) | DNS intern mesh | Rezolvare automată a numelor de host în rețeaua Tailscale (`*.ts.net`). |
| [Doppler](https://doppler.com/) | Secret manager / Vault | Gestionarea variabilelor de mediu și secretelor pe toate mediile (dev/staging/prod). |
| [GitHub Actions](https://github.com/features/actions) | CI/CD pipeline | Automatizări: lint, tests, security scans, image builds, deploy. |
| [GitHub Packages](https://github.com/features/packages) | Artifact & image registry | Stocare imagini Docker și pachete npm. Registry privat pentru `ghcr.io`. |
| [GitHub CodeQL](https://codeql.github.com/) | Scanare statică securitate | Analiză SAST integrată în GitHub — detectează vulnerabilități în cod. |
| [Semgrep](https://semgrep.dev/) | Scanare statică cod | Reguli personalizate pentru catch-urile specifice proiectului (nu doar securitate). |
| [Trivy](https://github.com/aquasecurity/trivy) | Scanare container/config | Vulnerabilități în imagini Docker și configurații Kubernetes/Helm. |
| [Gitleaks](https://github.com/gitleaks/gitleaks) | Scanare credențiale | Detectează API keys, token-uri și secretn scrise accidental în cod. |

---

## 💳 Servicii Externe & Integrații

Servicii terțe integrate în aplicație pentru funcționalități specifice.

| Service | Rol | Detalii |
|---------|-----|---------|
| [Stripe](https://stripe.com/) | Procesator plăți | Integrat inițial; migrat treptat către Revolut Pay pentru plata directă. |
| [Revolut Pay](https://revolut.com/business/features/revolut-pay) | Procesator plăti | Principalul procesator actual. Merchant API + Embedded Checkout (Revolut JS SDK). |
| [Resend](https://resend.com/) | Serviciu email | Trimitere emailuri de confirmare booking și livrare produse digitale. |
| [Cal.com](https://cal.com/) | Booking sistem | Sincronizare sloturi disponibile pentru consultații (folosit de BookingAPI). |
| [Sentry](https://sentry.io/) | Error tracking & tracing | Monitorizare erori în timp real, performance tracing, alertări pe toate mediile. |
| [PostHog](https://posthog.com/) | Analytics & loguri | (necesar încă) Platformă de analytics open-source pentru tracking evenimente user și performanță. |
| [RapidAPI — Astrologer](https://rapidapi.com/) | API astrologie | Serviciu terț accesat prin RapidAPI pentru calcule astrologice avansate (folosit de AstrologyAPI). |

---

## 🖥️ Virtualizare & Servere

Infrastructura fizică/virtuală pe care rulează cluster-ul K8s.

| Tool | Rol | Detalii |
|------|-----|---------|
| [KVM / libvirt](https://www.linux-kvm.org/) | Hypervisor Linux | Mașini virtuale pe serverele dedicate (control-plane + workers). |
| [Hyper-V](https://docs.microsoft.com/en-us/virtualization/hyper-v-on-windows/) | Hypervisor Windows | Alternativă pe mașinile cu Windows pentru lab-uri și developement local. |
| [RKE2](https://rke2.io/) | Kubernetes distribution | Cluster K8s certifikat, optimizat pentru edge/environmente self-hosted. |

---

## 🛠️ Infrastructure as Code & Config

Tooluri pentru definirea și gestiunea infrastructurii ca cod.

| Tool | Rol | Detalii |
|------|-----|---------|
| [Ansible](https://docs.ansible.com/) | Configurare servere | Playbook-uri pentru setup-ul nodurilor RKE2 (prerequisites, server/agent roles). |
| [Terraform](https://www.terraform.io/) | Infrastruktură definită ca cod | Module reutilizabile pentru KVM VMs și resurse AWS (lab-uri Floci). |
| [Helm](https://helm.sh/) | Templetizare Kubernetes | Chart `astrolumina` cu values per environment (dev/staging/production). |
| [ArgoCD](https://argoproj.github.io/cd/) | GitOps CD pentru K8s | Sincronizare automată a stării Kubernetes cu repo-ul Git. |
| [Traefik](https://traefik.io/) | Ingress controller | Routing HTTP/HTTPS, middleware, TLS auto, dashboard. Pentru K8s și Docker Compose. |

---

## 🐳 Containerizare & Orchestare

Tooluri pentru construirea și rularea containerelor.

| Tool | Rol | Detalii |
|------|-----|---------|
| [Docker](https://www.docker.com/) | Containerizare | Build imagini, compose files, development local. |
| [Podman](https://podman.io/) | Containerizare daemonless | Alternativă la Docker (rootless, compatible cu Docker CLI). |
| [Kubernetes](https://kubernetes.io/) | Orchestare containere | Cluster RKE2 cu blue-green deployments, HPA, NetworkPolicies. |
| [Prometheus](https://prometheus.io/) | Metrici & alerting | Scraping metrici de la toate serviciile (Node Exporter, cAdvisor, custom). |
| [Grafana](https://grafana.com/) | Dashboard metrici | Vizualizare dashboards pentru toate mediile (Uptime, Error Rate, RPS). |

---

## 🧱 Stack Aplicații

Tehnologiile folosite în fiecare aplicație din stackul AstroLumina.

| Level | Tech | Detalii |
|-------|------|---------|
| **Frontend** | [React](https://react.dev/) + [TypeScript](https://www.typescriptlang.org/) | Aplicație spa cu rutare React Router, tipuri stricte TS. |
| **Build** | [Vite](https://vitejs.dev/) | Bundler rapid, HMR, optimize build. |
| **Styling** | [Tailwind CSS](https://tailwindcss.com/) | Utility-first CSS, dark theme cosmic. |
| **Backend (toate API-urile)** | [Node.js](https://nodejs.org/) + [Express](https://expressjs.com/) | Servere HTTP REST, TypeScript, Zod validation. |
| **Database clients** | [Cloudflare D1](https://developers.cloudflare.com/d1/) + [R2 SDK](https://developers.cloudflare.com/r2/) | Interacțiune cu D1 (SQLite) și R2 (S3-compatible) direct din Node. |
| **Monitoring** | [Sentry](https://sentry.io/) + [Prometheus](https://prometheus.io/) | Erori + metrici custom per serviciu. |
| **Payment** | [Revolut Checkout SDK](https://developer.revolut.com/docs/sdks/merchant-web-sdk/payment-methods/embedded-checkout) | Embedded checkout cu card, Google Pay, Apple Pay, Revolut Pay. |
| **Email** | [Resend](https://resend.com/) | API emailuri transactionale (confirmări booking, livrare produse). |

---

## 📊 Schema arhitecturală simplificată

```
┌─────────────────────────────────────────────────────────┐
│                     Cloudflare Pages                      │
│                  (Frontend React/Vite/Tailwind)           │
│           SPA · Revolut Embedded Checkout · Sentry        │
└──────────────────────┬──────────────────────────────────┘
                       │ HTTPS
┌──────────────────────▼──────────────────────────────────┐
│                    Traefik Ingress                        │
│              (K8s / Docker Compose)                       │
└──────┬──────────────┬──────────────┬─────────────────────┘
       │              │              │
┌──────▼──────┐ ┌─────▼─────┐ ┌─────▼──────────┐
│ AstrologyAPI│ │BookingAPI │ │  PaymentAPI    │
│  Node/Express│ │ Node/Express│ │ Node/Express   │
│ RapidAPI    │ │ Cal.com   │ │ Revolut API    │
│ Sentry      │ │ Resend    │ │ Sentry         │
└──────┬──────┘ └─────┬─────┘ └─────┬──────────┘
       │              │              │
┌──────▼──────────────▼──────────────▼──────────┐
│              RKE2 Kubernetes Cluster             │
│  ┌──────────┐  ┌──────────┐  ┌──────────────┐  │
│  │ Control   │  │ Worker 01 │  │  Worker 02   │  │
│  │  Plane    │  │ (blue)   │  │  (green)     │  │
│  └──────────┘  └──────────┘  └──────────────┘  │
│  ArgoCD · Helm · Prometheus · Grafana           │
└─────────────────────────────────────────────────┘
       │              │              │
┌──────▼──────┐ ┌─────▼─────┐ ┌─────▼──────────┐
│  Cloudflare  │ │  Cloudflare│ │   Doppler      │
│    R2        │ │    D1      │ │  (secrets)     │
│ (PDFs/img)   │ │(event_*)  │ │                │
└──────────────┘ └───────────┘ └────────────────┘
```

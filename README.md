# domctl

Web-based tool for the full domain lifecycle — AI-assisted name generation, availability search, registration, DNS/SSL setup, and ongoing DNS management — via registrar and DNS-provider APIs.

## Overview

domctl provides a single interface to generate, search, register, deploy, and manage domains via Namecheap, Spaceship, Dynadot, and Cloudflare APIs. It handles the end-to-end flow — from name generation and availability checks to registration and automatic nameserver, DNS zone, and SSL configuration — with long operations streamed to the UI in real time.

## Features

- **AI name generation** — Claude API-powered brandable suggestions with SSE streaming, atomic job processing, and configurable generation strategies
- **Multi-registrar support** — Namecheap, Spaceship, and Dynadot integrations for search, purchase, and nameserver management, with parallel rate-limited operations
- **Cloudflare DNS management** — zone creation, A-record configuration, bulk record updates, and DNSSEC
- **Automated provisioning** — one flow: nameservers → Cloudflare DNS zone → A record → SSL (Full Strict)
- **Security** — per-user credentials encrypted at rest (AES-256), JWT auth with access/refresh rotation, role-based access
- **Multi-language UI** — English, Russian, Ukrainian with instant switching
- **Demo mode** — full UI with external write operations disabled

## Demo

Live demo: [domctl.opsctl.tech](https://domctl.opsctl.tech)

Demo credentials on the login page.

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Vanilla TypeScript, esbuild (content-hashed IIFE bundles) |
| Backend | Node.js, Express, TypeScript |
| Database | PostgreSQL 16 |
| Cache / sessions | Redis 7 |
| AI | Claude API (@anthropic-ai/sdk), SSE streaming |
| Auth | JWT (access + refresh), AES-256 credential encryption |
| Integrations | Namecheap, Spaceship, Dynadot, Cloudflare APIs |
| Process | PM2 (cluster mode, zero-downtime reload) |
| CI/CD | GitHub Actions |

## Registrar Integrations

| Feature | Namecheap | Spaceship | Dynadot |
|---|---|---|---|
| Availability check | up to 50 domains | 10 per batch | up to 100 domains |
| Purchase | Synchronous | Async (polling) | Synchronous |
| Nameservers | Per domain | Per domain | Batch (100 domains) |
| WHOIS privacy | Paid, separate call | Included | Separate call |
| Credentials | Username + API key | API key + secret | API key |
| Rate limit | 20/min | ~10/min | 60/min |

## Engineering highlights

- Real-time streaming (SSE) for long-running operations
- Resilient API integration — rate limiting, exponential backoff, 429 retry
- Registrar factory — auto-detect provider, common interface across registrars
- Redis-backed sessions for PM2 cluster mode

## Roadmap

- Apache Kafka event bus (domain lifecycle events)
- Prometheus + Grafana + Loki observability
- Ansible provisioning (replace manual server setup)
- Prisma ORM migration (replacing raw SQL)
- Frontend migration to React + Tailwind CSS
- Real-time updates via Socket.io
- Dynamic RBAC with granular permission nodes
- Test coverage + ESLint/Prettier

## License

All rights reserved. This repository contains documentation and public-facing materials only; the source code is proprietary.

## Author

Kyrylo Pryiomyshev — [GitHub](https://github.com/Vilis322)

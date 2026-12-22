# System Design Interview Notes 🏗️

> Visual study notebook for software and AI engineering interviews — from a single server to distributed, reliable, secure systems.

[![PDF](https://img.shields.io/badge/Read_notebook-PDF-blue)](System-Design-Interview-Notebook.pdf) [![Pages](https://img.shields.io/badge/pages-50-informational)](System-Design-Interview-Notebook.pdf) [![Interview Q%26A](https://img.shields.io/badge/Interview_Q%26A-96-success)](System-Design-Interview-Notebook.pdf)

## 📘 [Open the 50-page PDF](System-Design-Interview-Notebook.pdf)

48 concept diagrams plus a cover architecture, 96 interview questions and answers, 49 clickable references, 48 clickable chapter links and five implementation-oriented code cards. Each chapter combines a visual mental model, a practical example, trade-offs and short revision prompts.

## Learning path

```mermaid
flowchart LR
 A[Requirements and estimates] --> B[Networking and APIs]
 B --> C[Storage and consistency]
 C --> D[Cache, queues and scaling]
 D --> E[Reliability and security]
 E --> F[Industry case studies]
 F --> G[AI serving, RAG and agents]
```

| Pages | Topics |
| --- | --- |
| 3–11 | Requirements, capacity, performance, scaling, DNS, HTTP, TLS, CDN, proxies, APIs |
| 12–24 | SQL/NoSQL, ACID, indexing, replication, sharding, CAP, caches, partitions, queues and rate limits |
| 25–31 | Resilience, failure recovery, microservices, distributed transactions, observability, deployments and security |
| 32–38 | URL shortener, feed, chat, streaming, search, checkout and notifications |
| 39–44 | IRCTC-like booking, Zomato-like tracking, payments, Netflix CDN, Black Friday and startup scaling |
| 45–50 | LLD, LLM inference serving, RAG, agent systems, AI evaluation and interview checklist |

## Industry reading

- [System Design Primer](https://github.com/donnemartin/system-design-primer) — foundational learning roadmap and example problems.
- [CRIS Passenger Reservation System](https://cris.org.in/loadpage?page=proPRS) — rail bookings and peak-demand challenges.
- [Zomato / Eternal: Pulse MQTT infrastructure](https://www.eternal.com/blog/pulse/) — live delivery tracking engineering.
- [Netflix Open Connect](https://netflixtechblog.com/driving-content-delivery-efficiency-through-classifying-cache-misses-ffcf08026b6c) — CDN locality.
- [Shopify BFCM readiness](https://shopify.engineering/bfcm-readiness-2025) — load testing, surge traffic and resilience.
- [Google SRE monitoring](https://sre.google/sre-book/monitoring-distributed-systems/) and [OWASP API Security](https://owasp.org/www-project-api-security/).

The company references describe publicly documented details. The case-study diagrams are educational designs, not claims about an organization's proprietary architecture.

## Related notebook repositories

- [Hugging Face LLM interview notes](https://github.com/Nob1taaaa/hugging-face-llm-interview-notes)
- [AI Agents interview notes](https://github.com/Nob1taaaa/ai-agents-interview-notes)
- [AI Engineering Toolkit](https://github.com/Nob1taaaa/ai-engineering-toolkit)

Independent study material. No affiliation with the referenced companies or the original System Design Primer project.

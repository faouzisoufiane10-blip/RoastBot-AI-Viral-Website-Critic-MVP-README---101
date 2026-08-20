# RoastBot‑AI — Viral Website Critic (MVP README)

🎯 Short description
--------------------
RoastBot‑AI is a lightweight micro‑SaaS that accepts a website URL, captures a screenshot, analyzes the page (visual + basic content checks) with an AI vision/Large Language Model, and returns a short, sharable, humorous but actionable "roast" critique of the site's design, UX, and messaging. The product is intentionally viral: short, funny output encourages sharing on social platforms.

Why build RoastBot‑AI?
----------------------
- Viral potential: short, funny outputs are highly shareable on X, LinkedIn, TikTok.
- Low cost to operate for MVP (screenshots + LLM calls).
- Useful hook for upsells: paid UX audits, SEO packages, design services.
- Great demo project to learn orchestration: headless browser, image processing, LLM prompts, delivery.

Contents of this README
-----------------------
- Architecture & diagrams (Mermaid)
- Requirements & stack choices
- Quickstart (local + Docker)
- API & endpoints
- Example code snippets (screenshot + LLM call)
- Image placeholders & how to generate diagrams
- Marketing: cold emails + pricing model
- Troubleshooting & common errors
- Security, rate limits & ethical notes
- Next steps & roadmap

Architecture (summary)
----------------------
At a high level:
Data flow: User ➜ Screenshot service (headless browser) ➜ Image preprocessing ➜ Vision/LLM analysis ➜ Roast generator ➜ Delivery (UI, email, social share)

Mermaid architecture diagram
```mermaid
flowchart LR
  subgraph Client
    U[User] --> UI[Web Form / Share Link]
  end
  UI --> API[FastAPI / Express API]
  API --> Screenshot[Headless Browser Service]
  Screenshot --> ImageProc[Image Preprocessing]
  ImageProc --> LLM[Vision + LLM Service]
  LLM --> Formatter[Roast Formatter]
  Formatter --> DB[Redis / Postgres (cache & history)]
  Formatter --> Delivery[Web UI / Email / Social]
  subgraph Workers
    Queue[Queue] --> Workers[Background Workers]
    Screenshot --> Queue
    ImageProc --> Queue
  end

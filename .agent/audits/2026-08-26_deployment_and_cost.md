# Deployment and Cost Audit

**Date:** 2026-08-26  
**Type:** Production Deployment / Cost Analysis  
**Status:** Complete  
**Author:** Cursor Cloud Agent  

---

## Executive Summary

Echo AI is **live in production** as a **single Railway service** that runs the FastAPI backend, Celery worker, and a statically exported Next.js frontend together. The public domain `echoai.uk` is proxied through **Cloudflare** onto Railway. There is **no separate Vercel or GCP Cloud Run deploy** in production (those appear only in stale docs).

**Fixed infrastructure cost is about $31–50/month.** Variable cost is dominated by **LLM APIs**, not hosting. Exact Railway invoices were not accessible from this environment (no Railway CLI/login).

---

## Live verification (2026-08-26)

Health check returned healthy on all three URLs:

```json
{"status":"healthy","version":"1.0.0","environment":"production","services":{"redis":"healthy","database":"healthy"}}
```

| URL | Role | Status |
|-----|------|--------|
| https://www.echoai.uk | Primary public site (Cloudflare → Railway) | 200, healthy |
| https://echoai.uk | Apex; 301 to `www.echoai.uk` | redirect then 200 |
| https://echo-ai-production.up.railway.app | Direct Railway hostname | 200, healthy |
| https://www.echoai.uk/login/ | Frontend route | 200 |
| https://www.echoai.uk/dashboard/ | Frontend route | 200 |
| https://www.echoai.uk/api/v1/docs | FastAPI docs | 200 |
| https://www.echoai.uk/api/v1/health/detailed | DB + Redis | both healthy |

Response headers prove the hop chain:

- `server: cloudflare` + `cf-ray` + `cf-cache-status: DYNAMIC`
- `x-railway-edge` / `x-railway-request-id` / `server: railway-hikari` on the origin

DNS nameservers: `yadiel.ns.cloudflare.com` / `aspen.ns.cloudflare.com`. A records are Cloudflare anycast (`104.21.0.194`, `172.67.128.58`).

Landing HTML `Last-Modified` was `Mon, 26 Jan 2026 12:51:40 GMT`, so the **currently served frontend bundle is from January 2026**.

---

## Where backend and frontend are deployed

### Architecture (what actually runs)

```
Browser
  → Cloudflare (DNS + proxy + TLS)   [Free plan]
    → Railway custom domain
      → Service `echo-ai` (1 replica)
           ├── Hypercorn on :8080  (FastAPI API + static Next.js)
           └── Celery worker + Beat (same container, start.sh)
      → Railway PostgreSQL plugin  (DATABASE_URL)
      → Railway Redis plugin       (REDIS_URL, Celery broker)
```

This is a **monolith**, not a split frontend/backend host:

| Piece | Location | How it is built / started |
|-------|----------|---------------------------|
| Backend API | Railway service `echo-ai` | `hypercorn backend.app.main:app --bind 0.0.0.0:8080` |
| Celery worker + Beat | Same container | `celery -A backend.app.worker worker -B` in `start.sh` |
| Frontend | Same container | Next.js `output: 'export'` copied to `/app/frontend/out`, served by FastAPI `StaticFiles` |
| Postgres | Railway plugin | auto `DATABASE_URL` |
| Redis | Railway plugin | auto `REDIS_URL` (`redis.railway.internal`) |
| Edge / DNS | Cloudflare | NS on Cloudflare; orange-cloud proxy to Railway |

Key files: `Dockerfile`, `railway.json`, `start.sh`, `backend/app/main.py` (static mount).

Railway project (from prior handoff): **refreshing-exploration**, service **echo-ai**, auto-deploy from `main`. Project ID in deploy workflow: `83f16003-87ba-455b-bfaf-7e1fb639344c`.

### What is **not** deployed (despite older docs)

| Doc claim | Reality |
|-----------|---------|
| README / `docs/AGENT_GUIDE.md`: frontend on **Vercel** | No `vercel.json`. Frontend is a static export inside the Railway image. |
| README: backend on **GCP Cloud Run** | `cloudbuild.yaml` exists as leftover. CI comment: Railway deploys from `main`. |
| `Dockerfile.worker` as a separate Railway service | CI builds it but production `start.sh` runs the worker **inside** the API container. `railway.json` sets `numReplicas: 1`. |

Local development still splits: `docker compose` for Postgres + Redis; `uvicorn` on `:8000`; `npm run dev` on `:3000`.

---

## Cost

Two different numbers exist in the repo. They answer different questions.

### 1. Platform / hosting (fixed, current production)

Railway usage-based rates (Aug 2026 public pricing):

| Resource | Rate |
|----------|------|
| Plan (Hobby / Pro) | $5 / $20 per month (credits apply to usage) |
| RAM | $10 / GB / month |
| CPU | $20 / vCPU / month |
| Volume | $0.15 / GB / month |
| Egress | $0.05 / GB |

Estimated **always-on** stack matching this architecture (1 app replica + Postgres + Redis):

| Line item | Typical usage | Est. $/month |
|-----------|---------------|--------------|
| `echo-ai` (API + Celery, 1 replica) | ~1.0–1.5 GB RAM, ~0.5 vCPU | $15–25 |
| PostgreSQL plugin | ~0.5 GB RAM + small volume | $6–12 |
| Redis plugin | ~0.25 GB RAM | $3–6 |
| Plan credit (Hobby $5 or Pro $20) | included in usage | $0 extra if usage > plan |
| Cloudflare Free (DNS + proxy) | — | $0 |
| Domain `echoai.uk` | Nominet wholesale ~$5–15/year | ~$0.50–1.25 |
| GitHub Actions (public repo) | lint + Docker build | $0 |
| Sentry Developer (if used) | free tier | $0 |
| **Hosting total** | | **~$25–50 / month** |

Internal docs repeatedly cite **$31/month** for Railway (`docs/AI_AGENT_CONTEXT.md`, `.agent/audits/2026-01-15_production_readiness.md`). That is consistent with a small always-on trio of services. **This environment cannot read the live Railway invoice**, so treat $31 as the last documented figure and $25–50 as the 2026 rate-card range.

GCP alternative in the same audit: **$120–180/month**. Stay on Railway until MRR is material.

### 2. LLM APIs (variable, the real COGS)

Default experiment: **10 iterations/day per monitored prompt**, default model `gpt-4o`. Seed/test data uses ~250 prompt + ~250 completion tokens per iteration.

Using `backend/app/core/pricing.py` (gpt-4o: $0.005 input / $0.015 output per 1K tokens):

| | Calculation |
|--|-------------|
| Cost per iteration | ≈ **$0.005** |
| Cost per prompt / day | 10 × $0.005 = **$0.05** |
| Cost per prompt / month | 30 × $0.05 = **~$1.50** (OpenAI only) |

If an experiment hits OpenAI + Anthropic + Perplexity, multiply by provider count.

| Plan | Price | Monitored prompts | LLM/month (1 provider, gpt-4o) | LLM/month (3 providers) |
|------|-------|-------------------|--------------------------------|-------------------------|
| FREE | £0 | 3 | ~$4.50 | ~$13.50 |
| STARTER | £35 | 10 | ~$15 | ~$45 |
| PRO | £55 | 15 | ~$22.50 | ~$67.50 |
| ENTERPRISE | £169 | 50 | ~$75 | ~$225 |
| ENTERPRISE+ | £599 | 200 | ~$300 | ~$900 |

Stripe processing is extra (~1.5–2.9% + per-charge fee). Pitch-deck **blended COGS of £35/customer/month** includes LLM + infra allocation + payments + support — not the Railway bill alone.

### 3. Customer revenue (not a cost)

| Tier | Monthly price |
|------|----------------|
| FREE | £0 |
| STARTER | £35 |
| PRO | £55 |
| ENTERPRISE | £169 |
| ENTERPRISE+ | £599 |

Blended ACV in handoff: **£70/month**. Gross margin target at launch: **50%**.

---

## Cost vs. stale README

`README.md` still lists GCP + Vercel and “production (low traffic): $50–100”. That is the **old target architecture**, not production. Current production is cheaper on hosting and more expensive on LLM usage as customers add monitored prompts.

---

## Recommendations

1. Open the Railway workspace **Usage** page for the real invoice; this audit is a rate-card estimate.
2. Confirm Hobby vs Pro. Custom domain + production usually means **Pro ($20)**, with usage billed above the credit.
3. Split Celery into `Dockerfile.worker` only if the API container CPU/RAM stays high — that would add a second always-on service (~+$10–20/month).
4. Update `README.md` and `docs/AGENT_GUIDE.md` so they stop saying Vercel/GCP are production.
5. LLM cost is the lever: cheaper models (Haiku / gpt-4o-mini), prompt caching, and capping providers per prompt protect STARTER/PRO margins.

---

## Evidence

Live curl log from this session: `/opt/cursor/artifacts/live-deployment-check.log`

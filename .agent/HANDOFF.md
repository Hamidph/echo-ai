# Echo AI - Agent Handoff Context

> **Last Updated**: August 26, 2026  
> **Session**: Deployment and cost audit (backend + frontend)

---

## Current System State: ✅ WORKING

Production is live on Railway as a monolith (API + Celery + static Next.js). Public site is Cloudflare-proxied at https://www.echoai.uk. Health checks for Postgres and Redis returned healthy on 2026-08-26.

---

## What I Did This Session

- Verified live production: `www.echoai.uk`, apex `echoai.uk` (301 to www), and `echo-ai-production.up.railway.app`
- Confirmed frontend is **not** on Vercel; Next.js static export is served by FastAPI from `/app/frontend/out` inside the Railway container
- Confirmed backend, Celery worker+Beat, Postgres, and Redis all run on Railway (worker is in the same container as the API, not a separate `Dockerfile.worker` service)
- Estimated hosting vs LLM vs customer pricing; documented in `.agent/audits/2026-08-26_deployment_and_cost.md`

---

## Files Modified

| File | Change |
|------|--------|
| `.agent/audits/2026-08-26_deployment_and_cost.md` | New audit: where things are deployed and cost breakdown |
| `.agent/HANDOFF.md` | This session handoff |

---

## Next Steps for Future Agent

1. Pull the real Railway invoice (Usage page) to replace the $25–50 estimate with actuals; confirm Hobby vs Pro.
2. Update stale production docs: `README.md` and `docs/AGENT_GUIDE.md` still say GCP Cloud Run + Vercel.
3. Landing HTML `Last-Modified` was 26 Jan 2026 — check whether Railway auto-deploy from `main` has been idle since then.
4. Stripe Price IDs for ENTERPRISE+ may still need to be set on Railway (previous session).

---

## Known Issues

- README / AGENT_GUIDE describe a split Vercel frontend + GCP/Railway backend that is **not** what production runs.
- `Dockerfile.worker` is built in CI but not used as a separate production service.
- Exact Railway spend is unknown without dashboard access.

---

## Warnings / Gotchas

- Cost has two layers: **hosting ~$31/month** (documented) vs **LLM APIs ~$1.50 per monitored prompt per month** on gpt-4o at 10 iterations/day. LLM spend dominates once customers use STARTER+.
- Frontend API client uses `NEXT_PUBLIC_API_URL` baked in at Docker build time; empty string means same-origin, which is correct for the monolith.
- Do not deploy frontend to Vercel without also changing CORS/`FRONTEND_URL` and dropping static serving in `main.py`.

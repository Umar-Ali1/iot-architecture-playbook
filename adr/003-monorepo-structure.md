# ADR-003 — Monorepo over Separate Service Repositories

**Date:** 2024-Q1  
**Status:** Accepted  
**Context:** Repository structure for a team of 17 engineers across backend, frontend, DevOps, and AI/ML

---

## Context

The system has four main codebases: Django backend, Next.js frontend, Celery workers (ingestion pipeline), and PySpark jobs (data validation, anomaly detection). Three repository structures were considered:

1. **Monorepo** — all code in one repository
2. **Polyrepo** — separate repository per service
3. **Hybrid** — monorepo for backend + frontend, separate for PySpark jobs

---

## Decision

**Monorepo.**

---

## The Core Problem Monorepos Solve for This Team

The backend API and the frontend are tightly coupled — a new API field requires a schema change in Django, a serializer update, and a TypeScript type update in the frontend. In a polyrepo, this cross-repo change requires:

1. PR in backend repo → review → merge → deploy
2. PR in frontend repo → review → merge → deploy
3. Co-ordination between two PR chains that can fail independently

With 17 engineers and 4+ concurrent features in flight, cross-repo co-ordination created a consistent bottleneck. PRs would merge out of order, causing integration failures that neither team could see independently.

A monorepo makes a breaking change atomic: one PR, one CI run, one merge — backend and frontend changes ship together or not at all.

---

## What "Monorepo" Means Here

Not a monolith. The services are still independently deployable. The monorepo is a shared Git repository with a clear directory structure:

```
/
├── backend/        # Django API + Celery workers
├── frontend/       # Next.js dashboard
├── spark-jobs/     # PySpark validation + analytics
├── infra/          # Terraform, Kubernetes manifests
├── .github/
│   └── workflows/  # Per-service CI, shared lint
└── docker-compose.yml
```

Each service has its own Dockerfile, its own CI job, and its own deployment pipeline. The monorepo is a development convenience, not a deployment constraint.

---

## TypeScript Contract Enforcement

The biggest concrete benefit: shared types between the Django serializers and the Next.js frontend.

```
backend/api/schema.yml  ← generated from DRF serializers (drf-spectacular)
        ↓
scripts/generate-types.sh  ← runs openapi-typescript
        ↓
frontend/lib/api.types.ts  ← consumed by all frontend API calls
```

When a backend developer changes a serializer, the type generation script runs in CI. If it produces types that break the frontend TypeScript build, the PR fails. The breakage is caught before merge, not after deployment.

This was impossible in a polyrepo without a shared package registry — which introduced its own complexity.

---

## Why Not Polyrepo

The argument for polyrepo: independent deployments, independent permissions, smaller CI surfaces.

The counterargument for this specific team and project:
- **Independent deployments** are preserved — each service deploys from its subdirectory. The monorepo doesn't force lock-step releases.
- **Independent permissions** weren't required — no regulatory reason to restrict frontend engineers from reading backend code or vice versa.
- **Smaller CI surfaces** — handled by path-based CI triggers in GitHub Actions. Changes to `frontend/**` only trigger the frontend CI job.

The polyrepo benefits didn't apply. The monorepo benefits (atomic cross-service changes, shared types, unified developer environment) did.

---

## What Would Change This Decision

If the system grew to 5+ services with genuinely independent teams and independent release cadences, the monorepo would become a coordination overhead rather than a benefit. The tipping point is when "independent deployability" becomes more important than "atomic cross-service changes." For this system at this team size, it hasn't.

# IZN AI — Privacy & Sovereign Architecture Overview

> Product source code is private. This document explains the public trust, consent, and data-residency boundaries of IZN AI so users, business partners, and investors can evaluate how data is handled.

## Core Design Principles

1. **Self-Hosted AI Inference:** User prompts and document Q&A queries are served by open-weights models running on IZN AI infrastructure rather than routed to third-party commercial AI APIs.
2. **Explicit Mutual Consent:** Contact details in the Verified Directory are never revealed unilaterally; both parties must approve before contact exchange occurs.
3. **Human-Approved Outbound Actions:** Payment reminders in LedgerIQ and mediation proposals require explicit user confirmation before any message is sent.
4. **Evidence-First Engineering:** Every backend and client change follows the public [`ai-agent-working-contract`](https://github.com/NoorSiddiquiDubai/ai-agent-working-contract) (no hardcoded status claims, server-side authorization checks, staging verification before promotion).

## High-Level Data Flow

```mermaid
flowchart LR
    U["User (Web / Android / Safari)"] --> GW["API Gateway & Auth Layer"]
    GW --> VAULT["Encrypted Document Vault"]
    GW --> DIR["Verified Directory (Mutual Consent Gate)"]
    GW --> LEDGER["LedgerIQ (Consent-Gated Reminders)"]
    GW --> LLM["Self-Hosted Open-Weights LLM Inference"]
    VAULT -. "Scoped Document Context" .-> LLM
```

## Trust Boundaries

| Surface | User Guarantee |
|---|---|
| **AI Q&A (UAE tax, visas, tenancy, contracts)** | Answers are informational guidance, not licensed legal or financial advice; queries stay on IZN AI servers. |
| **Verified Directory** | Identity & work verification precedes listing; contact exchange requires two-sided opt-in. |
| **Document Vault** | Files are stored with access controls and shared only when the owner explicitly grants access. |
| **LedgerIQ** | Records obligations privately; outbound reminders require per-action user approval. |

## Questions & Audits

For partner security questionnaires, enterprise pilots, or privacy inquiries: **hello@al-izn.com**.

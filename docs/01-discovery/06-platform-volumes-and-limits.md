# Discovery Session 5: Platform Engineer × Head of Settlement Operations
## Volumes and limits

| | |
|---|---|
| **FDE role** | Platform Engineer |
| **Interviewee** | Head of Settlement Operations, with Core Platforms and FinOps input relayed |
| **Goal of session** | Peaks, cut-off times, latency needs, availability and the cost ceiling |
| **Builds on** | Session 1 (value case ~€2.5M/yr), Session 3 (batch windows, eu-west-1) |
| **Feeds** | Non-functional requirements, the cost and latency criteria, WITHIN |

---

### Q1. Platform: Give me the volume profile: normal day, peak day, worst day.

> **Head of Settlement Ops:**
>
> | Day type | Gross breaks | Unique breaks | Frequency |
> |---|---|---|---|
> | Normal day | ~1,200 | ~1,050 | ~200 days/year |
> | Month-end | ~1,800 | ~1,550 | 12/year |
> | Quarter-end / index rebalance | 2,000–2,500 | ~1,800–2,100 | ~6/year |
> | **Worst observed** | **~3,100** | ~2,600 | March 2026 (quarter-end + index rebalance + quad witching) |
> | Post-holiday Monday | ~1,600 | ~1,350 | ~8/year |
>
> Growth: **+18% last year**. Assume another +15–20% in 2027 from fund launches. **Design for 4,000 a day** without re-architecting.

### Q2. Platform: How do breaks arrive through the day?

> **Head of Settlement Ops:**
> - **~70% in one burst** from the overnight recon, ready about **02:00–02:30 CET**.
> - **~20%** from batch response files after each window (06:40, 11:40, 16:10 roughly).
> - **~10%** trickle in intraday (late confirmations, investment manager allocations).
>
> So on a normal day about **840 breaks land at once at ~02:15**, and on the worst day about 2,200.

### Q3. Platform: What are the hard deadlines the system must meet?

> **Head of Settlement Ops:**
>
> | Deadline (CET) | What must be ready | Why |
> |---|---|---|
> | **05:00** | Overnight burst triaged and evidence packs ready for every break | Analysts need 30 minutes to approve before the 05:30 prep cut-off |
> | 05:30 / 10:30 / 15:00 | Approved lines assembled and validated in `staging/` | Prep cut-offs for 06:00 / 11:00 / 15:30 windows |
> | Response file + 15 min | Response-file breaks triaged | Allows correction before the next window |
> | Intraday breaks | Evidence pack within **15 min** of arrival | Analyst responsiveness |
>
> So the overnight run must process **up to ~2,200 breaks (worst day) between ~02:15 and 05:00**, under 3 hours. Design target: **2,600 in 2.5 hours**, with headroom for growth and retries.

### Q4. Platform: What latency does an analyst tolerate when they open a break?

> **Head of Settlement Ops:** For pre-computed packs, the screen should load **instantly** (under 2 seconds). If they ask a follow-up question ("why not v6?"), **under 30 seconds** is fine. They're used to waiting on legacy screens. A two-minute spinner, though, and they'll go back to doing it themselves.

### Q5. Platform: What availability do you need, and what's the fallback?

> **Head of Settlement Ops:**
> - **Business hours:** 05:00–19:00 CET (Mumbai covers the early start), plus the overnight run 02:00–05:00.
> - **Target:** 99.5% within those hours during the pilot. 99.9% at full rollout.
> - **Fallback:** the manual process **always** works. If the system is down, breaks stay in the normal queue without evidence packs. No ticket may be lost or stuck in a "system processing" state. A time-out returns it to the human queue.
> - **Overnight run failure:** a team lead must be alerted by **03:30** so they can call in extra early staff.

### Q6. Platform: What's the cost ceiling?

> **Head of Settlement Ops / FinOps:**
> - **Rule from the COO:** run cost must stay **under 20% of the value delivered**. Against ~€2.5M a year in direct value, the absolute ceiling is **~€500k a year**, and I want to be well under it.
> - **Pilot cap:** **€25k per month** all-in (inference, compute, storage, document extraction, logging), with alerts at 50%, 80% and 100%.
> - **Unit cost target:** average **≤ €0.40 per break** for inference and extraction, measured monthly.
> - Quick check: ~1,050 unique/day × ~22 business days ≈ **23k breaks/month** (more at quarter-end), so ≤ €0.40 per break means **≤ ~€10k/month** for inference, leaving room for infrastructure.
> - **Implication:** don't send the price/quantity-in-tolerance cases (rule) or chaser cases (workflow) to an LLM at all. That's ~25% of volume at near-zero cost.

### Q7. Platform: Any limits on the AI services themselves: models, region, quotas?

> **Head of Settlement Ops / InfoSec:**
> - Models must be **available in eu-west-1** (or an approved EU inference profile that keeps data in the EU). Confirm with InfoSec which.
> - **Service quotas** (tokens and requests per minute) must cover the 02:15 burst. Request quota increases **early**, since they can take time.
> - **Document extraction** (Textract or a model) must handle ~1,000 PDFs a day, mostly in the overnight run.
> - Use **one approved model family** for the pilot. Model Risk reviews each model separately.

### Q8. Platform: Retention, audit and logging requirements?

> **Head of Settlement Ops / Compliance:**
> - **Audit trail** for every recommendation (inputs seen, sources cited, output, confidence, approver, timestamps): **7 years**, immutable (write-once).
> - Operational logs: 90 days hot, then archive.
> - **Masking in logs:** no unmasked account numbers, no client names outside prod.
> - The audit trail must be **queryable by ticket ID** for SOC 1 testing and client queries.

### Q9. Platform: Disaster recovery and the Mumbai/Dublin split?

> **Head of Settlement Ops:** Both sites use the same system. If eu-west-1 has an issue, we fall back to manual. **No failover outside the EU.** Recovery objectives for the pilot: RTO 4 hours, RPO 1 hour. Data residency matters more than resilience here.

---

## Session outputs

### Non-functional requirements (draft)

| # | Requirement | Pilot target | Full rollout |
|---|---|---|---|
| NFR-1 | Overnight burst throughput | 2,600 breaks in ≤ 2.5 h (02:15 → 04:45) | 4,000 in ≤ 2.5 h |
| NFR-2 | Evidence pack ready for intraday breaks | ≤ 15 min (p95) | ≤ 5 min (p95) |
| NFR-3 | Analyst screen load (pre-computed) | ≤ 2 s (p95) | ≤ 2 s |
| NFR-4 | Follow-up question response | ≤ 30 s (p95) | ≤ 15 s |
| NFR-5 | Availability (02:00–19:00 CET) | 99.5% | 99.9% |
| NFR-6 | Overnight failure alert to team lead | by 03:30 CET | by 03:00 |
| NFR-7 | Unit cost (inference + extraction) | ≤ €0.40 per break | ≤ €0.30 |
| NFR-8 | Monthly run cost | ≤ €25k (hard cap with alerts) | ≤ €500k/yr (≤ 20% of value) |
| NFR-9 | Audit retention | 7 years, immutable | Same |
| NFR-10 | Region | eu-west-1 only; no non-EU failover | Same |
| NFR-11 | Degradation | Timeout returns the ticket to the human queue; no ticket lost | Same |

### Changes to criteria
- Add an **operational metric**: % of overnight breaks with an evidence pack by 05:00 CET (target ≥ 98%).
- Add a **cost metric**: average cost per break ≤ €0.40, with the pilot within the €25k/month cap.
- Confirm the **routing principle**: rule and workflow types bypass the LLM (cost and determinism).

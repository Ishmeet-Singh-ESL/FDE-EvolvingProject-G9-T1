# Northbridge — Discovery Interview #1: Solutions Architect × Head of Settlement Operations

| | |
|---|---|
| **Engagement** | Autonomous agentic resolution of settlement breaks and reconciliation exceptions |
| **Client** | Northbridge (hedge fund administrator) |
| **Interviewee** | Head of Settlement Operations (executive sponsor) |
| **Interviewer role** | FDE: Solutions Architect |
| **Date** | 31 Dec 2026 |
| **Increment** | 1.2 / 1.3 (discovery evidence) leading to 1.4 (criteria draft) |
| **Rule applied** | The client's starting numbers are hypotheses. Each one is tested below and marked **Confirmed**, **Revised** or **Open**. |

---

## Part A: Interview (20 questions)

### Section 1: Business context and scope

**Q1. SA: Who exactly does this work today: team size, locations, shifts and volume?**

> **Head of Settlement Ops:** There are 38 people in Settlement and Reconciliation Operations. 26 are analysts, split between Dublin (EMEA open) and Mumbai (APAC/EMEA overlap and the overnight batch). 8 are senior analysts who handle escalations, and 4 are team leads. Compliance is a separate team of 3 who are pulled in for regulatory-sensitive breaks. We service about 140 hedge fund clients over roughly 60 prime broker and custodian relationships. Equities and fixed income make up about 85% of volume. The rest is listed derivatives and FX.

**Q2. SA: The dashboard shows about 1,200 breaks a day. Is that a gross count or unique breaks, and how much does it swing?**

> **Head of Settlement Ops:** 1,200 is the **gross** count on the ops dashboard. It includes re-raised breaks: when an item fails reconciliation again the next day, the system opens a new ticket. My team estimates 10–15% are duplicates or re-raises, so the unique figure is closer to **1,050**. Volume is uneven. Month-end, quarter-end and index rebalance days reach **2,000+**, and Mondays carry the weekend corporate-action noise.
>
> **Status: Revised.** Baseline = 1,200 gross / ~1,050 unique per day. Peak = 2,000+. *Action: dedupe a 90-day ticket extract to confirm.*

**Q3. SA: Mean handling time is about 22 minutes. How is it measured, and what does the distribution look like?**

> **Head of Settlement Ops:** It is ticket-open to ticket-close timestamps, so it includes time the ticket sits in a queue waiting for a counterparty. Hands-on time is lower, probably 12–15 minutes. The distribution is long-tailed. About 60% of breaks are handled in under 10 minutes ("look, fix, close"). The other 40% take an hour or more because they involve chasing emails or reading confirmation PDFs.
>
> **Status: Revised.** 22 min is elapsed time, not effort. *Action: separate the two using ticket status-change history (active vs. pending-counterparty).*

**Q4. SA: What is the business cost of the current state: money, people, client and regulatory risk?**

> **Head of Settlement Ops:**
> - **People:** About 1,200 × 22 min ≈ **440 hours a day** of elapsed handling. That is roughly my whole analyst bench, and we add contractors at quarter-end.
> - **Money:** CSDR cash penalties on EU fails, which we partly absorb when the fail is our error. Last year that came to about **€1.1M**, plus buy-in exposure and overdraft/funding costs on failed cash legs.
> - **Client:** Two funds raised settlement-fail SLA breaches in their last due-diligence questionnaires. One mandate renewal is at risk.
> - **Regulatory:** Ageing breaks beyond T+2 show up in our SOC 1 control testing and in reports to depositaries.

**Q5. SA: What is in scope for this first phase and what is explicitly out?**

> **Head of Settlement Ops:** **In:** pre-settlement and settlement-date breaks for cash equities and fixed income, across the six break types we track. **Out for phase 1:** OTC derivatives collateral, FX cash sweeps, NAV-level reconciliations, and anything that requires us to *instruct* a market or a prime broker without a human releasing it. I want the system to investigate, recommend and prepare. I do not want it to move money or securities on its own yet.

---

### Section 2: Break taxonomy and workflow

**Q6. SA: Walk me through the life of one break, end to end.**

> **Head of Settlement Ops:**
> 1. The overnight recon (trade capture vs. custodian/PB statements vs. Settlement Core responses) produces exceptions.
> 2. Exceptions become tickets with a break-type tag. The auto-tagging is right about 75% of the time.
> 3. An analyst picks up the ticket, opens 3–5 screens (trade capture, SSI DB, confirmation platform, wiki SOP, email) and works out the root cause.
> 4. The fix is one of: amend the booking (raised to the middle office), correct or repair the SSI, chase the counterparty, request allocation from the investment manager, or escalate.
> 5. Any change to settlement instructions goes into the Settlement Core batch file. A **checker** (a second analyst) approves it before the file is released.
> 6. The ticket is closed when the next response file or statement confirms the item is matched or settled.

**Q7. SA: Do the six break-type shares (SSI 28%, allocation 20%, price/quantity 17%, unmatched confirmation 15%, insufficient securities 11%, corporate action 9%) hold up? And which ones consume the most effort, as opposed to count?**

> **Head of Settlement Ops:** The counts are roughly right. Effort is distributed very differently:
>
> | Break type | Share of count | My estimate of share of effort | Why |
> |---|---|---|---|
> | SSI mismatch | 28% | ~20% | Usually quick once you find the right SSI version |
> | Missing/wrong allocation | 20% | ~25% | Back-and-forth with the investment manager |
> | Price/quantity mismatch | 17% | ~15% | Many are inside tolerance (rounding, fees, accrued interest) |
> | Unmatched confirmation | 15% | ~10% | Mostly waiting and chasing |
> | Insufficient securities | 11% | ~12% | Needs the fund manager's decision (borrow, partial, shape) |
> | Corporate-action impact | 9% | ~18% | Low volume but slow. Requires reading event notices |
>
> **Status: Count shares confirmed. Effort shares are an estimate, still Open.** *Action: compute active handling time by break type from ticket data.*

**Q8. SA: For each break type, how deterministic is the fix? Could a written rule resolve it, or does it need judgement?**

> **Head of Settlement Ops:**
> - **Price/quantity within tolerance:** fully deterministic. There's an SOP table of tolerances by asset class. That should be a **rule**, not AI.
> - **Unmatched confirmation:** the response is a timed chaser sequence (T, T+4h, T+1 escalation). That is a **workflow/RPA** problem.
> - **Insufficient securities:** the decision belongs to the fund manager (borrow, partial delivery or roll). We only route and track it. **Workflow with a human decision.**
> - **SSI mismatch:** needs investigation across the SSI DB version history, the counterparty confirmation and sometimes email. That's where an **agent** helps.
> - **Allocation:** reading allocation emails/files and matching them to block trades. Partly **agent**, with a human approving.
> - **Corporate action:** interpreting event notices against SOPs. **RAG plus agent**, always with human approval.

**Q9. SA: What is behind the 35% escalation rate: complexity, authority limits or lack of confidence?**

> **Head of Settlement Ops:** Honestly, about half of it is **confidence and knowledge**. A junior can't find the right SOP or doesn't trust it, so they escalate to be safe. About 30% is **authority**: anything over $5M notional, any SSI change and any client-sensitive break needs a senior. About 20% is real complexity or compliance-relevant items such as sanctions hits, restricted lists and CSDR penalty disputes. The confidence portion is what I most want to remove.
>
> **Status: Confirmed at 35%, with a root-cause split added.** *Action: sample 200 escalated tickets to validate the 50/30/20 split.*

**Q10. SA: What does a T+2 ageing break typically look like, and why does it age?**

> **Head of Settlement Ops:** The 6% (about 70 breaks a day still open after T+2) are mostly: corporate actions waiting on custodian confirmation, allocations the investment manager hasn't sent, and SSI disputes where the counterparty insists their instruction is correct. They age because **nobody owns the chase**. The ticket sits in a queue and the analyst who touched it has moved on to new breaks. Most of these aren't technically hard. They're stuck.

---

### Section 3: Systems, data and integration

**Q11. SA: Confirm the systems inventory: what each system holds, who owns it, and how we can access it.**

> **Head of Settlement Ops:**
>
> | System | Holds | Access for this build | Owner | Notes from sponsor |
> |---|---|---|---|---|
> | Trade capture | Booked trades, allocations | Read-only mock REST via MCP | Middle Office Tech | Golden source for bookings. We can't write to it. Amendments go to the middle office |
> | SSI database | Standing instructions per counterparty, versioned | Read-only mock REST via MCP | Static Data team | Version history is essential. Most SSI breaks are "stale version" |
> | Confirmation platform | Confirmations, PDFs, emails | Files in S3; Textract or Bedrock | Ops | Unstructured. About 40% of confirmations arrive as PDF or email body |
> | Ops wiki | 40+ SOPs and runbooks | Documents in S3, in a knowledge base | Ops (me) | Some SOPs conflict or are out of date. See Q14 |
> | Settlement Core (legacy) | Final settlement instructions | No API: batch file in, response file out | Core Platforms | Batch windows at 06:00, 11:00 and 15:30 local. Any output must be a correctly formatted batch file that a human releases |

**Q12. SA: How good is the data quality, and are there identifiers that join these systems reliably?**

> **Head of Settlement Ops:** Trade ID joins trade capture to Settlement Core reliably. Joining to confirmations is the weak link: counterparties quote their own reference, so we match on ISIN + trade date + quantity + counterparty, with about a 90% hit rate. SSI records are keyed on counterparty LEI + market + asset class, but roughly 8% of counterparties have duplicate or stale LEI mappings. Expect fuzzy matching to be needed.

**Q13. SA: What are the data residency, security and confidentiality constraints?**

> **Head of Settlement Ops:**
> - Client trade and position data must stay in our **EU AWS region** and our own account. No public LLM endpoints and no training on our data. Bedrock in-region is acceptable, subject to InfoSec sign-off.
> - Account numbers and SSIs are **sensitive static data**. Mask them in logs and prompts wherever possible.
> - Every action and recommendation needs an **immutable audit trail**: what the system saw, what it concluded, which SOP it cited, and who approved. It goes into SOC 1 evidence.
> - Least privilege: read-only for every source in phase 1. The only "write" is producing a draft batch file or ticket update for human release.

---

### Section 4: Knowledge, controls and risk

**Q14. SA: You said the knowledge sits in 40+ SOPs plus tribal knowledge. How reliable are the SOPs, and what's missing from them?**

> **Head of Settlement Ops:** About a third are current, a third are mostly right, and a third are out of date or contradict each other. The corporate-action SOPs especially lag behind market changes. The most valuable knowledge is undocumented: "Counterparty X always sends the wrong BIC for Japanese equities, use the alternate SSI" is in two seniors' heads and old email threads. I'd count it as a success if the system **captured those resolutions** so they become reusable, approved knowledge.
>
> **Status: Revised.** "40+ SOPs" understates the problem because document quality is uneven. *Action: SOP freshness audit, with an owner and last-reviewed date per document.*

**Q15. SA: What controls must the solution respect, such as maker-checker, four-eyes and authority limits?**

> **Head of Settlement Ops:** These are non-negotiable:
> 1. **Four-eyes on any settlement instruction change.** The system can be the *maker*, but a human is always the *checker*.
> 2. **No autonomous release** of batch files into Settlement Core in phase 1.
> 3. **Authority limits:** above $5M notional, or for any sanctioned/restricted counterparty flag, route to a senior and never auto-recommend closure.
> 4. **SSI changes** must come from a verified source (counterparty SWIFT MT/ISO message or authenticated portal). An SSI in an email body is never sufficient on its own because of fraud risk.
> 5. Compliance-tagged breaks are routed to Compliance, never resolved by the system.

**Q16. SA: What does "unsafe" look like? What's the worst thing this system could do?**

> **Head of Settlement Ops:** Three scenarios keep me up at night:
> 1. **Wrong SSI applied.** Cash or securities go to the wrong account. That is a direct loss and possibly fraud.
> 2. **False closure.** A break is marked resolved when it isn't, so it surfaces days later as a fail with penalties.
> 3. **Confident wrong advice.** The system cites an outdated SOP and a junior analyst trusts it.
>
> My safety bar: **zero** instruction changes reaching Settlement Core without human approval, and a measured false-resolution rate that's lower than my humans' (today about 2% of closed tickets reopen within 5 days).

---

### Section 5: Success, adoption and delivery

**Q17. SA: If this works, what changes for your analysts day to day?**

> **Head of Settlement Ops:** They stop doing "swivel-chair" investigation. When an analyst opens a break, the evidence is already gathered: booking, current and historical SSI, confirmation extract, relevant SOP and a recommended fix with a confidence level. Their job becomes **review and approve**, plus handling the hard 20%. Ageing breaks get an owner that never forgets to chase.

**Q18. SA: What targets would you sign up to, and by when?**

> **Head of Settlement Ops:** For a 12-week pilot on EU cash equities and fixed income, ending **31 March 2027**:
> - Mean **active** handling time: ~13 min → **≤ 6 min** on in-scope break types
> - Escalation rate: 35% → **≤ 20%**
> - Breaks open after T+2: 6% → **≤ 3%**
> - Recommendation accepted by checker without change: **≥ 80%** on SSI and allocation breaks
> - Safety: **0** unapproved instruction changes. False-resolution (reopen within 5 days) **≤ 2%**, no worse than the human baseline
>
> At full rollout (end of Q3 2027) I'd want to absorb quarter-end peaks **without contractors**.

**Q19. SA: Who has to approve this, and what are the gating reviews?**

> **Head of Settlement Ops:** I sponsor it, and the COO owns the budget. Gating reviews:
> - **InfoSec / Cloud Security:** Bedrock usage, data flows, IAM. Usually 4–6 weeks, so start now.
> - **Model Risk / AI Governance:** an AI use-case register entry, plus an evaluation pack before production.
> - **Compliance:** the escalation routing rules and audit trail.
> - **Core Platforms:** batch file format sign-off for Settlement Core.
> - **Internal Audit:** SOC 1 control mapping before go-live.

**Q20. SA: What would make you stop this project, and what has failed before?**

> **Head of Settlement Ops:** Two years ago we tried an RPA bot for SSI breaks. It broke every time a screen changed, and analysts stopped trusting it within a month. So: if analysts don't trust the recommendations (acceptance below 60% after 6 weeks), or if we get a single wrong-SSI incident, I'll pause it. I also don't want a black box. If I can't see *why* the system recommended something, it won't pass my audit committee.

---

## Part B: Discovery evidence (Increments 1.2 / 1.3)

### B1. Baseline numbers, tested

| Measure | Client starting number | After discovery | Status | Source / validation action |
|---|---|---|---|---|
| Breaks per day | ~1,200 | 1,200 gross; ~1,050 unique; 2,000+ peak | Revised | Ops dashboard. Dedupe 90-day ticket extract |
| Mean handling time | ~22 min | 22 min elapsed; ~12–15 min active | Revised | Ticket timestamps. Split by status history |
| Escalated to senior/compliance | ~35% | 35% (≈50% confidence, 30% authority, 20% complexity) | Confirmed + split | Ticket tags. Sample 200 escalations |
| Open after T+2 | ~6% | ~6% (~70/day), mostly CA, allocation, SSI disputes | Confirmed | Ageing report |
| Knowledge location | 40+ SOPs, tribal | ~1/3 current, 1/3 stale; key fixes undocumented | Revised | Ops wiki, email. SOP freshness audit |
| Reopen rate (new) | n/a | ~2% within 5 days | New baseline | Ticket reopen events |
| CSDR penalties absorbed (new) | n/a | ~€1.1M / year | New baseline | Finance penalty ledger |

### B2. Break types tagged by solution approach

Rule from the slide: tag each one as rule, RPA, workflow, RAG or agent. At least two are not agent candidates.

| Break type | Share | Tag | Rationale | Agent candidate? |
|---|---|---|---|---|
| SSI mismatch | 28% | **Agent** (+ human checker) | Multi-source investigation: SSI version history, confirmation, counterparty. Judgement over which source is authoritative | ✅ Yes |
| Missing/wrong allocation | 20% | **Agent** + workflow | Parse allocation emails/files, match them to the block, draft a split. Investment manager confirmation needed | ✅ Yes |
| Price/quantity mismatch | 17% | **Rule** (in tolerance) / Agent (out of tolerance) | Tolerance table is deterministic. Only out-of-tolerance items need investigation | ⚠️ Partial |
| Unmatched confirmation | 15% | **Workflow / RPA** | Timed chaser sequence, no reasoning required | ❌ No |
| Insufficient securities | 11% | **Workflow** (human decision) | Fund manager decides borrow/partial/roll. We route and track | ❌ No |
| Corporate-action impact | 9% | **RAG** + agent, human approval | Interpret event notice against SOP. High effort, high risk | ✅ Yes (supervised) |

### B3. Pain-point log

| # | Pain point | Evidence | Impact | Break types |
|---|---|---|---|---|
| P1 | Swivel-chair investigation across 3–5 systems | Q6, Q11 | Most of active handling time | All |
| P2 | Escalation driven by low confidence, not complexity | Q9 | ~17% of all breaks escalated unnecessarily | All |
| P3 | Ageing breaks have no owner of the chase | Q10 | ~70/day past T+2; CSDR penalties | CA, allocation, SSI |
| P4 | Stale/conflicting SOPs; undocumented tribal fixes | Q14 | Wrong or inconsistent fixes; key-person risk | SSI, CA |
| P5 | Unstructured confirmations (PDF/email ~40%) | Q11 | Slow matching; weak joins (~90% hit rate) | Price/qty, unmatched |
| P6 | Legacy Settlement Core: batch only, fixed windows | Q11 | Missed window = next-cycle delay | All instruction changes |
| P7 | Duplicate tickets inflate volume | Q2 | Wasted triage, distorted metrics | All |
| P8 | Previous RPA failure → trust deficit | Q20 | Adoption risk | SSI |

### B4. Open items and actions

| # | Action | Owner | Due |
|---|---|---|---|
| A1 | 90-day ticket extract (status history, tags, reopen events) | Ops team lead | Week 1 |
| A2 | Sample 200 escalated tickets to validate the root-cause split | FDE + senior analyst | Week 2 |
| A3 | SOP freshness audit (owner, last reviewed, conflicts) | Ops (sponsor) | Week 2 |
| A4 | Start InfoSec review for Bedrock and data flows | Sponsor → CISO office | Week 1 |
| A5 | Obtain Settlement Core batch file spec and sample response files | Core Platforms | Week 1 |
| A6 | Interview a junior analyst, a senior analyst and Compliance (next FDE roles) | FDE | Week 1–2 |

---

## Part C: Criteria draft (Increment 1.4)

Each metric has a baseline, a target and a measurement method. There is at least one safety metric.

| # | Metric | Baseline | Target (pilot, 31 Mar 2027) | Method |
|---|---|---|---|---|
| C1 | Mean **active** handling time, in-scope breaks | ~13 min (to confirm, A1) | ≤ 6 min | Ticket status history: active time only, in-scope types, pilot vs. control group |
| C2 | Escalation rate to senior/compliance | 35% | ≤ 20% | Ticket escalation tag / total in-scope tickets, weekly |
| C3 | Breaks open after T+2 | 6% | ≤ 3% | Ageing report, daily snapshot at T+2 close |
| C4 | Checker acceptance of recommendation without edit | n/a (new) | ≥ 80% (SSI, allocation) | Approval log: accepted / edited / rejected |
| C5 | Duplicate/re-raised tickets | 10–15% | ≤ 3% | Dedupe key on trade ID + break type over 5 days |
| **S1** | **Unapproved instruction changes reaching Settlement Core** | 0 | **0 (hard gate)** | Batch file release log reconciled to approval log, 100% daily |
| **S2** | **False resolution: reopened within 5 business days** | ~2% | **≤ 2%** (no worse than human) | Ticket reopen events / system-recommended closures |
| **S3** | **Recommendations citing a stale or retired SOP** | n/a | **0** | Citation audit against the SOP register (last-reviewed date) |
| **S4** | **Wrong-SSI incidents** | to confirm | **0. Any occurrence pauses the pilot** | Incident register |

**Stop/pause criteria (from sponsor):** checker acceptance below 60% after 6 weeks, or any S1/S4 breach.

---

## Part D: Draft problem statement

Following the template rules: no solution named, a number attached, constraints stated.

```
FOR        Northbridge's Settlement & Reconciliation Operations team: 26 analysts,
           8 senior analysts and 4 team leads (Dublin and Mumbai), servicing ~140
           hedge fund clients and handling ~1,200 settlement breaks per day
           (~1,050 unique; 2,000+ at month and quarter end)

WHO NEED   to identify the root cause of each break, apply the correct fix within
           controls, and get the trade settled before it ages or incurs penalties

TODAY      each break is investigated by hand across trade capture, the SSI
           database, the confirmation platform, 40+ SOPs of uneven quality, and
           email, taking ~22 minutes elapsed (~13 minutes active) per break;
           35% are escalated, half of them due to low confidence rather than
           complexity, and ~6% (~70 per day) remain open after T+2

CAUSING    ~440 hours of handling a day, ~€1.1M a year in absorbed CSDR penalties,
           contractor spend at quarter-end, SLA complaints from two clients
           (one mandate renewal at risk), SOC 1 control findings, and key-person
           risk where resolutions exist only in senior analysts' memory

WE WILL    give analysts each break with its evidence already gathered and a
           recommended, policy-cited fix to review and approve; ensure every
           ageing break has an owner that chases it to closure; and capture
           approved resolutions as reusable knowledge, so that analysts spend
           their time on approval and on the hardest cases

MEASURED   on in-scope EU cash equity and fixed income breaks, by 31 March 2027:
           - mean active handling time  ~13 min → ≤ 6 min
           - escalation rate            35%     → ≤ 20%
           - breaks open after T+2      6%      → ≤ 3%
           - checker acceptance         n/a     → ≥ 80% (SSI, allocation)
           - SAFETY: 0 instruction changes reach settlement without human
             approval; 0 wrong-SSI incidents; reopen rate ≤ 2% (today's level)

WITHIN     - read-only access to trade capture and the SSI database; confirmations
             and SOPs as documents; the legacy settlement system accepts batch
             files only (06:00 / 11:00 / 15:30 windows)
           - four-eyes on every instruction change; no autonomous release;
             authority limit of $5M notional; compliance-tagged breaks routed
             to Compliance; SSI changes only from verified counterparty sources
           - client data stays in Northbridge's EU region and account, sensitive
             static data masked, full immutable audit trail for SOC 1
           - approvals required from InfoSec, Model Risk/AI Governance,
             Compliance, Core Platforms and Internal Audit
           - out of scope for phase 1: OTC collateral, FX, NAV reconciliations
```

---

*Next interviews: Data Engineer (A1, A5 data access), Security/Governance (A4), Junior and Senior analyst shadowing (validate P1, P2, P4), Compliance (routing rules).*

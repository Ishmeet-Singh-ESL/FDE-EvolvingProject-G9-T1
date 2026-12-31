# Discovery Session 2: Walk One Real Break End to End (SSI mismatch)

| | |
|---|---|
| **FDE roles** | Client Lead (facilitating), with Solutions Architect and AI Builder observing |
| **Participants** | Head of Settlement Operations, plus the analyst who worked the break (Mumbai) and a Static Data analyst |
| **Break chosen** | One SSI mismatch from the week of 7 Dec 2026. Chosen by the sponsor as "typical, not the worst" |
| **Method** | Replay ticket history, system audit logs and email threads step by step. Ask "what did you look at, and why?" at every step |
| **Feeds** | TODAY (as-is process), the autonomy boundary, the design of the gold dataset, the pain-point log |

> Names of funds and counterparties are anonymised. The ISIN is illustrative.

---

## The break

| Field | Value |
|---|---|
| Fund | "Halcyon Macro Fund" (client) |
| Trade | BUY 250,000 shares of a German equity, ISIN `DE000XXXXXXX` (illustrative) |
| Notional | ~€4.2M (below the $5M authority limit) |
| Counterparty | "Kestrel Securities" (executing broker) |
| Trade date (T) | Mon 7 Dec 2026 |
| Intended settlement date | Wed 9 Dec 2026 (T+2) |
| Break type (auto-tag) | SSI mismatch. Settlement Core response: *unmatched, counterparty settlement agent / place of settlement differs* |

---

## Timeline (alert to closure)

| # | When (CET) | Who | What happened | Systems / sources touched | Active time |
|---|---|---|---|---|---|
| 1 | T 18:40 | Investment manager / middle office | Trade booked in trade capture | Trade capture | n/a |
| 2 | T 22:15 | Settlement Core | Instruction sent in the evening batch. Market matching fails overnight | Settlement Core | n/a |
| 3 | T+1 02:10 | Overnight recon | Exception created → ticket auto-tagged "SSI mismatch" | Recon engine → ticketing (ServiceNow) | n/a |
| 4 | T+1 06:35 | Analyst (Mumbai) | Picks up ticket. Opens the trade in trade capture and confirms the booking is correct | Trade capture | 4 min |
| 5 | T+1 06:40 | Analyst | Opens the SSI DB. Sees *current* SSI for Kestrel / DE / equities = **v6** (agent bank A), and a **v7** (agent bank B) with effective date **15 Dec 2026** | SSI DB (version history) | 6 min |
| 6 | T+1 06:50 | Analyst | Opens Kestrel's confirmation PDF: it shows **agent bank B's BIC**. Suspects v7 should already be live | Confirmation platform (PDF) | 5 min |
| 7 | T+1 07:00 | Analyst | Searches the Ops wiki: SOP-SSI-04 says "never amend SSI from a confirmation; verify via authenticated source" | Ops wiki | 4 min |
| 8 | T+1 07:10 | Analyst | Searches the shared mailbox and finds Kestrel's notice: "custody change effective **1 Dec 2026**", plus a reference to an MT671 SSI update message | Email | 7 min |
| 9 | T+1 07:20 | Analyst → Static Data | Raises a Static Data request with screenshots and the email, and asks them to verify the effective date | Ticketing, email | 5 min |
| 10 | T+1 09:40 | Static Data analyst | Checks the original MT671. Effective date was **1 Dec**; it was keyed as **15 Dec** (data-entry error). Corrects v7's effective date, and a second Static Data person approves (four-eyes) | SWIFT archive, SSI DB | 12 min |
| 11 | T+1 10:05 | Analyst | Re-prepares the settlement instruction with v7 for the next batch. **Misses the 11:00 batch prep cut-off (10:30)** while waiting for the checker | Settlement Core prep screen | 4 min |
| 12 | T+1 14:50 | Checker (second analyst) | Reviews the evidence and approves | Ticketing, Settlement Core prep | 6 min |
| 13 | T+1 15:30 | Settlement Core | Corrected instruction released in the 15:30 batch | Settlement Core | n/a |
| 14 | T+1 ~16:10 | Settlement Core | Response file: matched | Response file | n/a |
| 15 | SD 9 Dec | Market | **Settled on intended date** | Custodian statement | n/a |
| 16 | SD+1 08:00 | Analyst | Confirms settlement in statement recon and closes the ticket | Recon, ticketing | 2 min |

### Measured for this break

| Measure | Value |
|---|---|
| Elapsed, alert to fix released | ~13.5 hours (02:10 → 15:30) |
| Elapsed, alert to closure | ~30 hours |
| **Active human time** | **~55 min across 3 people** (analyst ~37, Static Data ~12, checker ~6) |
| Systems / sources touched | 7 (trade capture, SSI DB, confirmation PDF, wiki, mailbox, SWIFT archive, Settlement Core) |
| Hand-offs | 2 (analyst → Static Data → checker) |
| Batch windows missed | 1 (11:00) |
| Outcome | Settled on time, **with one batch window to spare**. Had the 15:30 window been missed, it would have failed and drawn a CSDR penalty (~€420/day at ~1 bp on €4.2M) |

---

## What the walkthrough surfaced (that no abstract question did)

### F1. The root cause was upstream, in Static Data, not in the trade
The trade was booked correctly. The fault was a **keying error in the SSI effective date**. Fixing the trade alone would not have stopped the next break.

### F2. One root cause created a cluster of breaks
> **Head of Settlement Ops:** "When we pulled the queue, there were **14 other Kestrel German-equity trades** broken the same night with the same root cause. Each became a separate ticket, picked up by four different analysts. Two of them escalated it. One amended the instruction **from the PDF**, which breaks SOP-SSI-04."

So 15 tickets came from one root cause. This explains part of the duplicate and re-raise inflation, and it shows real control risk under time pressure.

### F3. The evidence trail is predictable
Every SSI mismatch investigation follows roughly the same path: booking → current SSI and its version history → confirmation → SOP → mailbox/SWIFT for counterparty notices. That is a repeatable investigation pattern, which makes this type a good candidate for automated evidence gathering.

### F4. The batch window is the real clock, not T+2
What matters is the next batch cut-off (05:30 / 10:30 / 15:00 prep for the 06:00 / 11:00 / 15:30 windows), not the settlement date. The checker queue, not the investigation, cost this break the 11:00 window.

### F5. An "authenticated source" rule exists, but nobody follows it under pressure
SOP-SSI-04 forbids SSI changes based on a confirmation or email. The authoritative source is the MT670/671 message or the counterparty's authenticated portal. Under time pressure, one analyst broke this rule.

### F6. Knowledge stayed in a person's head
> **Analyst:** "I knew to check the mailbox because Kestrel did the same thing in 2025. That isn't written down anywhere."

---

## Autonomy mapping for this break

| Step | Today | Could be done without a human? | Constraint |
|---|---|---|---|
| Gather booking, SSI versions, confirmation, notices | Analyst, ~26 min | **Yes**: read-only evidence gathering | Read-only access only |
| Identify the root cause (SSI effective-date error) | Analyst | **Yes, as a recommendation** with cited evidence | Must cite sources |
| Detect the cluster (14 sibling trades) | Nobody did it systematically | **Yes**: group by counterparty + market + root cause | n/a |
| Correct the SSI record | Static Data, four-eyes | **No**. Agent may *draft* a request with the MT671 reference attached | Only from an authenticated source. Static Data owns the change |
| Re-prepare the instruction | Analyst | **Draft only** | Must pass the batch file format check |
| Approve | Checker | **No**: always a human | Four-eyes |
| Release to Settlement Core | Batch | **No** (phase 1) | No autonomous release |
| Confirm settlement and close | Analyst | **Yes**, if the statement confirms settlement | Closure must be evidenced |

---

## Session outputs

- **Pain points added:** P9, a single root cause spawns a cluster of breaks handled independently. P10, the checker queue is the bottleneck for batch cut-offs. P11, the authenticated-source rule is breached under pressure.
- **Criteria implications:** add a *batch-window hit rate* metric (fix ready before the next cut-off), and a *cluster resolution* metric (all sibling breaks of a root cause handled together).
- **Gold dataset implication:** label each historical break with its **root cause** and **root-cause owner** (trade, SSI/static data, counterparty, investment manager), not only its break type.
- **Next:** repeat a shorter walkthrough for one **allocation** break and one **corporate-action** break before design (Week 2).

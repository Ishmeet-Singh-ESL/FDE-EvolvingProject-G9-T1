# Discovery Session 4: AI Builder × Head of Settlement Operations
## Data and examples

| | |
|---|---|
| **FDE role** | AI Builder |
| **Interviewee** | Head of Settlement Operations, joined by one senior analyst |
| **Goal of session** | Secure historical breaks **with resolutions**, understand label quality, and agree a gold dataset for evaluation |
| **Builds on** | Session 2 (root cause ≠ break type; clusters), Session 3 (sources and masking) |
| **Feeds** | Evaluation dataset design, MEASURED baselines, data constraints in WITHIN |

---

### Q1. AI Builder: What historical break data exists, and how far back?

> **Head of Settlement Ops:** ServiceNow holds **about 18 months of break tickets, ~390,000 tickets** (gross, including re-raises). Each has the break-type tag, timestamps, status history, assignee, escalation flag, free-text work notes and a closure note. Before that we used a different tool, and that data is archived and hard to get. Use the 18 months.

### Q2. AI Builder: How good are the resolution records? Could we learn "what fixed it" from them?

> **Head of Settlement Ops / Senior analyst:** Honestly, mixed:
>
> | Field | Quality | Notes |
> |---|---|---|
> | Break-type tag | ~75% correct | Auto-tagged at creation and rarely corrected |
> | Resolution code | **~55% meaningful** | Many use "Resolved – other" or "Settled" |
> | Closure note (free text) | Useful in ~65% | Seniors write good notes. Juniors write "fixed" |
> | Root cause | **Not captured** | No field for it. Sometimes recoverable from notes |
> | Evidence used | Not captured | Sometimes attached screenshots |
> | Linked SSI / Static Data request | ~40% linked | Often handled by email |
>
> So the tickets tell you **what happened and when**. They don't reliably tell you **why** or **what the right fix was**.

### Q3. AI Builder: Then we need a labelled gold set. Can your seniors label one?

> **Head of Settlement Ops:** Yes, if it's bounded. I can give you **2 senior analysts for 3 days each** in January. Our proposal:
>
> | Break type | Gold examples | Notes |
> |---|---|---|
> | SSI mismatch | 150 | Include ≥ 3 clusters (sibling breaks) and ≥ 20 "do not change SSI" cases |
> | Missing / wrong allocation | 120 | Include partial allocations and late investment manager files |
> | Price / quantity mismatch | 100 | Half inside tolerance (to test the rule), half outside |
> | Unmatched confirmation | 60 | Mainly to test routing to the chaser workflow |
> | Insufficient securities | 60 | Mainly to test routing to the fund manager (no recommendation) |
> | Corporate-action impact | 110 | Spread across event types (dividends, splits, mergers, rights) |
> | **Total** | **600** | ~10 min per label ≈ 100 hours of senior time. Fits the 6 person-days with a pre-filled template |
>
> **Label schema (agreed):** true break type · root cause · root-cause owner (trade / static data / counterparty / investment manager / market) · correct fix · evidence required · SOP that applies · was escalation *necessary* (Y/N, and why) · could it be closed in phase 1 (Y/N).

### Q4. AI Builder: How do we pick the 600 so they're representative, not just easy ones?

> **Senior analyst:** Stratify by break type, counterparty (top 20 counterparties plus a long-tail sample), asset class, month-end vs. normal day, and outcome (resolved first touch, escalated, aged past T+2, reopened). Deliberately include the **reopened** ones (~2%). Those are where humans got it wrong, and we need to know if the system would too.

### Q5. AI Builder: For each historical break, can we reconstruct what the analyst *saw* at the time?

> **Head of Settlement Ops:** Partly. That's a real problem for fair evaluation.
> - **Trade capture:** has a full audit trail, so point-in-time reconstruction works.
> - **SSI DB:** versioned with effective dates, so point-in-time works.
> - **Confirmations:** retained 7 years in S3, so yes.
> - **SOPs:** the wiki keeps page history, but **nobody tracks which version was live on a given date**. We can reconstruct it with effort.
> - **Emails:** retained, but the mailbox needs a DLP review before you get access.
>
> Evaluate on **point-in-time snapshots**, otherwise the system "knows the future".

### Q6. AI Builder: What does the unstructured data look like: confirmations, emails, SOPs?

> **Head of Settlement Ops:**
> - **Confirmations:** ~60% arrive structured (electronic matching or a CSV feed) and ~40% as PDF or email body. PDFs come from ~60 counterparties in about **35 distinct layouts**. A few are scanned images. We can provide **500 sample PDFs** covering the top 25 layouts.
> - **Emails:** allocation instructions from investment managers. Some are tables in the email body, some are Excel attachments, and some are free text like "split 60/40 across funds A and B".
> - **SOPs:** 43 documents, Word converted to wiki. About a third are current, a third partly stale, a third stale or conflicting (Session 1). Corporate-action SOPs are the weakest.
> - **Counterparty quirks** (tribal knowledge): about 30 known quirks that seniors carry in their heads. We'll write them down as a **"known counterparty behaviours" list** during labelling.

### Q7. AI Builder: What data must not be used, or must be masked?

> **Head of Settlement Ops:**
> - **Account numbers and IBANs** in SSIs: masked. Compare hashes.
> - **Client (fund) names:** pseudonymise in eval datasets and in logs outside prod.
> - **Personal data** in emails (names, phone numbers of counterparty staff): redact before anything goes into a knowledge base.
> - **No model training or fine-tuning on client data** without a separate legal and client consent review. For phase 1, **retrieval and prompting only**.
> - Lab mock data must be **synthetic**. Use the gold set's structure, not its content.

### Q8. AI Builder: What does a "good" recommendation look like to an analyst? What do they need to see?

> **Senior analyst:** Four things on one screen:
> 1. **What's wrong**, in one sentence: "Kestrel SSI v7 effective date keyed as 15 Dec; MT671 says 1 Dec."
> 2. **Evidence**: links to the exact SSI version, confirmation page and message, not a summary.
> 3. **Proposed fix and who must act**: "Static Data to correct v7 effective date; then re-instruct with v7."
> 4. **Confidence and what was not checked**: "Mailbox not searched (unavailable)."
>
> Plus: **"14 other trades share this root cause."** That alone would have saved us an hour that night.

### Q9. AI Builder: How fast does the knowledge change? How do we keep the system current?

> **Head of Settlement Ops:** SSIs change daily (about 40 SSI updates a day across counterparties). SOPs change monthly. Corporate-action rules change with market events. Every analyst-approved resolution should become a **candidate knowledge entry** that a senior signs off before it's reused. That's how we stop tribal knowledge staying tribal.

---

## Session outputs

### Data request list

| # | Dataset | Volume | Owner | Format | Masking | Due |
|---|---|---|---|---|---|---|
| D1 | Break tickets, 18 months, with status history and notes | ~390k | ITSM / Ops | CSV / JSON extract | Fund names pseudonymised | Week 1 |
| D2 | Gold set: 600 labelled breaks (schema above) | 600 | 2 senior analysts | Labelling template | Pseudonymised | Week 3 |
| D3 | Point-in-time snapshots for gold breaks (trade, SSI version, confirmation) | 600 | Middle Office Tech, Static Data | JSON + PDF | Account numbers masked | Week 3 |
| D4 | Sample confirmation PDFs (top 25 layouts) | 500 | Ops Engineering | PDF in S3 | Redacted | Week 2 |
| D5 | SOP set with page history and owners | 43 docs | Ops (sponsor) | Wiki export | n/a | Week 2 |
| D6 | Known counterparty behaviours list | ~30 entries | Senior analysts | Table | n/a | Week 3 |
| D7 | Settlement Core response files with reason codes | 3 months | Core Platforms | SCIF v3 | Masked | Week 1 |
| D8 | Allocation emails / attachments sample | 200 | Ops (after DLP review) | EML / XLSX | PII redacted | Week 3 |

### Data findings that change the plan
- **Root cause is not captured anywhere.** It must be labelled in the gold set and **captured going forward** as a new ticket field (quick win, independent of any AI).
- **Resolution codes are ~55% meaningful.** Historical tickets can be used for volume and timing baselines, **not** as ground truth for correctness.
- **Point-in-time evaluation is mandatory.** SOP version-by-date has to be reconstructed.
- **Phase 1 uses retrieval and prompting only.** No fine-tuning on client data.

### Changes to criteria
- Add **root-cause accuracy** on the gold set (does the recommendation identify the right root cause and owner?) alongside break-type accuracy.
- Add **evidence citation accuracy** (cited sources exist, are point-in-time correct, and support the conclusion).

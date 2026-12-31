# Discovery Session 1: Client Lead × Head of Settlement Operations
## Problem and value first

| | |
|---|---|
| **FDE role** | Client Lead |
| **Interviewee** | Head of Settlement Operations (executive sponsor) |
| **Goal of session** | Agree the pain, put a price on an aged break, and define success in the sponsor's words |
| **Builds on** | `01-solutions-architect-discovery-qna.md` (baseline numbers tested) |
| **Feeds** | Problem statement: FOR / WHO NEED / TODAY / CAUSING. Criteria: value metrics |

---

### Q1. Client Lead: In one sentence, what problem are you paying us to solve?

> **Head of Settlement Ops:** My analysts spend most of their day *gathering evidence* rather than *making decisions*. The breaks they don't get to in time age into fails that cost us money, clients and audit findings.

### Q2. Client Lead: Why now? What has changed in the last 6–12 months?

> **Head of Settlement Ops:** Three things:
> 1. **EU T+1 is coming** (October 2027). Today we have two days to fix a break. Soon we'll have one, and our current process doesn't fit in one.
> 2. **Client pressure.** Two funds flagged settlement-fail SLAs in due-diligence questionnaires, and one mandate worth about **€1.8M a year in fees** is up for renewal in Q3 2027.
> 3. **Headcount is frozen** for 2027, but volume grew about 18% last year with new fund launches. I can't hire my way out.

### Q3. Client Lead: What is the full cost of one aged break, meaning one still open after T+2?

> **Head of Settlement Ops:** I asked Finance to work through it with me. Per aged break, on average:
>
> | Cost element | Average per aged break | Who bears it | Basis |
> |---|---|---|---|
> | CSDR cash penalty (EU-settled items, ~45% of aged) | ~€270 | Fund, or Northbridge when we are at fault | €4.8M penalties a year on ~17,600 aged breaks |
> | Analyst re-touch labour (~5 touches × 15 min) | ~€75 | Northbridge | €60/hour fully loaded |
> | Funding / overdraft on failed cash legs | ~€60 | Fund, sometimes us | Treasury estimate |
> | **Direct cost per aged break** | **~€405** | | |
>
> Across ~70 aged breaks a day × 252 days ≈ **17,600 a year**, that's about **€7.1M a year** of cost across the funds we service. About **€2.4M** lands on **Northbridge's own P&L**: €1.1M in penalties we absorb when the error is ours, plus ~€1.3M of re-touch labour.
>
> The indirect cost is larger: buy-in risk on illiquid names, the mandate at risk (€1.8M a year), and SOC 1 exceptions that I have to explain to the audit committee.
>
> **Status:** Finance estimate, not audited. *Action: Finance to confirm the penalty split (fund-borne vs. Northbridge-borne) from the 2026 penalty ledger.*

### Q4. Client Lead: And the cost of a normal, non-aged break?

> **Head of Settlement Ops:** About 13 minutes of active analyst time, roughly **€13 in labour**. Multiply by ~1,050 unique breaks a day and it adds up to about **30 FTE of capacity** spent on investigation. The single break isn't the expensive part. The volume and the tail are.

### Q5. Client Lead: Who feels this pain most, and how does it show up for them?

> **Head of Settlement Ops:**
> - **Junior analysts:** repetitive, high-pressure work, and they escalate when unsure. Attrition was 24% last year, against about 12% in the rest of Ops.
> - **Senior analysts:** buried in escalations. Half of them are "please confirm I'm right" rather than real complexity, so they have no time for the hard cases.
> - **Team leads:** firefighting the 06:00 and 15:30 batch windows.
> - **Fund managers' COOs, our clients:** they see the fails and the penalties on their statements.
> - **Me:** I sign the SOC 1 management assertion and face the client renewal conversations.

### Q6. Client Lead: What does success look like to you personally, 12 months from now?

> **Head of Settlement Ops:** Four things:
> 1. A quarter-end that runs **without contractors and without weekend shifts**.
> 2. My aged-break line on the board pack **halves**, from 6% to 3% or lower, and stays there through EU T+1.
> 3. Juniors **review and approve** instead of digging through screens, and seniors spend their time on the genuinely hard 20%.
> 4. I can open any closed break and see **why** it was resolved that way, with the evidence and the procedure document it relied on.
>
> Not on the list: cutting headcount. I want to absorb growth and T+1 with the team I have.

### Q7. Client Lead: How would you value that? What would you take to your COO?

> **Head of Settlement Ops:**
> - **Capacity:** cutting active handling time from ~13 to ~6 minutes frees about **120 analyst-hours a day (~16 FTE)**. That absorbs 2027 growth and the T+1 compression with no new hires. Avoided hiring is ~€1.0M a year, and quarter-end contractors cost ~€0.3M a year.
> - **Aged-break cost:** halving aged breaks removes ~€3.5M a year of cost across client funds, of which ~€1.2M is ours.
> - **Revenue protection:** retaining the €1.8M mandate.
> - **Total value case to Northbridge:** roughly **€2.5M a year in direct savings**, plus the mandate. I'd want the run cost well under 20% of that.

### Q8. Client Lead: What would make this a failure even if the numbers improve?

> **Head of Settlement Ops:** A single wrong-SSI payment, my analysts not trusting it (the RPA experience again), or an auditor telling me I can't evidence the control. Any one of those three ends it, whatever the metrics say.

### Q9. Client Lead: Who else must agree that this is the right problem?

> **Head of Settlement Ops:** The **COO**, who holds the budget, signs off the value case. The **Head of Client Service** owns the renewal. **Head of Static Data**: as you'll see in the walkthrough, a lot of SSI breaks start in their team. And my **team leads**, because if they don't buy in, the analysts won't.

---

## Session outputs

### Value hypotheses (to validate)

| # | Hypothesis | Baseline | Target | Value | Validation |
|---|---|---|---|---|---|
| V1 | Active handling time falls when evidence is pre-gathered | ~13 min | ≤ 6 min | ~16 FTE capacity; ~€1.3M/yr avoided hiring and contractors | Pilot vs. control group time study |
| V2 | Aged breaks halve when every ageing break has a chase owner | 6% (~70/day) | ≤ 3% | ~€3.5M/yr across funds; ~€1.2M Northbridge | Ageing report + penalty ledger |
| V3 | Confidence-driven escalations fall | 35% | ≤ 20% | Senior capacity freed for complex cases | Escalation tags |
| V4 | Client SLA risk falls | 2 complaints | 0 new complaints; mandate renewed | €1.8M/yr fee retention | Client Service |

### Changes to the problem statement
- **CAUSING:** add the cost per aged break (~€405 direct; ~€7.1M a year across funds; ~€2.4M a year to Northbridge), the mandate at risk (€1.8M a year) and junior attrition (24%).
- **Why now:** EU T+1 (Oct 2027), 2027 headcount freeze, +18% volume growth.
- **Success framing:** capacity and quality, **not** headcount reduction.

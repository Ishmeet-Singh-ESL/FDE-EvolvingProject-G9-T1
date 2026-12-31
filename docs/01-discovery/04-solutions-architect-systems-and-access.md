# Discovery Session 3: Solutions Architect × Head of Settlement Operations
## Systems and access

| | |
|---|---|
| **FDE role** | Solutions Architect |
| **Interviewee** | Head of Settlement Operations, joined by the Core Platforms lead for Settlement Core questions |
| **Goal of session** | Who owns each system, how we reach it, and where Settlement Core's batch constraint stops autonomy |
| **Builds on** | Session 2, the SSI walkthrough (7 sources touched, 2 hand-offs, batch window missed) |
| **Feeds** | Systems inventory, autonomy boundary, WITHIN constraints |

---

### Q1. SA: Let's go system by system. Who owns each one, and who approves our access?

> **Head of Settlement Ops:**
>
> | System | Business owner | Technical owner | Access approver | Lead time for access |
> |---|---|---|---|---|
> | Trade capture | Head of Middle Office | Middle Office Tech | Middle Office Tech + InfoSec | ~2 weeks |
> | SSI database | Head of Static Data | Static Data IT | Head of Static Data + InfoSec | ~2 weeks. Sensitive data, so expect extra scrutiny |
> | Confirmation platform | Me (Settlement Ops) | Ops Engineering | Me + InfoSec | ~1 week |
> | Ops wiki / SOPs | Me (Settlement Ops) | Ops Engineering | Me | Days |
> | Settlement Core (legacy) | Me (Settlement Ops) | **Core Platforms** | Core Platforms change board (monthly) | **4–6 weeks**, gated by the change board |
> | Ticketing (ServiceNow) | Ops Shared Services | IT Service Management | ITSM | ~2 weeks |
> | SWIFT message archive (MT670/671) | Static Data | Payments IT | Payments IT + InfoSec | ~3 weeks. *Not in the original inventory. Surfaced in the walkthrough* |
> | Shared Ops mailbox | Me | Messaging team | Me + InfoSec (DLP review) | ~3 weeks |

### Q2. SA: For each system, how do we reach it in the build environment versus production?

> **Head of Settlement Ops / Core Platforms:**
>
> | System | Build / lab | Production path | Read / write | Freshness |
> |---|---|---|---|---|
> | Trade capture | Read-only mock REST via MCP | Internal REST API behind the API gateway, service account | **Read only** | Near-real-time (< 1 min) |
> | SSI database | Read-only mock REST via MCP (includes version history) | Internal REST API, masked account numbers by default | **Read only** | Real-time |
> | Confirmation platform | Files in S3, extraction with Textract or Bedrock | Same S3 bucket (EU region), event notification on new file | Read only | Within minutes of receipt |
> | Ops wiki | Documents in S3, in a knowledge base | Same. Re-sync nightly | Read only | Nightly |
> | Settlement Core | **No API: batch file in, response file out** | SFTP-backed S3 drop zone | **Write = draft file to staging only** | Three batch windows a day |
> | Ticketing | Not in lab. Use a local mock | ServiceNow REST API | Read + **comment / field update** (no close in phase 1) | Real-time |
> | SWIFT archive | Not in lab. Sample messages as files | Read-only extract | Read only | T+0 end of day |

### Q3. SA: Tell me exactly how Settlement Core works, since that's the hard constraint.

> **Core Platforms lead:**
> - **Format:** proprietary pipe-delimited file ("SCIF v3"): header, instruction lines, trailer with record count and hash total.
> - **Windows:** 06:00, 11:00, 15:30 CET. **Preparation cut-off is 30 minutes before** each window (05:30, 10:30, 15:00).
> - **Inbound:** a file placed in the `outbound/release` folder is picked up at the window.
> - **Response:** a response file arrives 20–40 minutes after the window, with per-line status (accepted, rejected, matched, unmatched) and reason codes.
> - **Failure mode:** **one malformed line rejects the whole file.** That's the biggest operational risk. Today a team lead validates by eye.
> - **No intraday amend.** If you miss a window, you wait for the next one. After 15:30 the next chance is the following morning.
> - **Change process:** any new file producer must be certified through two cycles in UAT. The change board meets monthly.

### Q4. SA: So where does autonomy stop at Settlement Core?

> **Head of Settlement Ops:** Here's the line:
>
> | Action | Phase 1 (pilot) | Later phases (to be decided) |
> |---|---|---|
> | Read response files and parse reason codes | ✅ Autonomous | ✅ |
> | Draft an instruction line for a proposed fix | ✅ Autonomous, written to `staging/` only | ✅ |
> | Validate the draft file (format, record count, hash total, duplicate check) | ✅ Autonomous, and mandatory | ✅ |
> | Assemble the batch file from approved lines | ✅ Autonomous, after human approval of each line | ✅ |
> | **Move the file to `outbound/release`** | ❌ **Human only** (team lead) | Possibly for low-risk types after 3 months of clean evidence |
> | Amend or cancel an instruction already released | ❌ Human only | ❌ |
>
> **Enforce it technically, not just by policy.** The system's IAM role gets **write on `staging/` and no permission at all on `outbound/release`**. The audit trail must show who moved each file.

### Q5. SA: The checker queue cost the SSI break a batch window. Is that a systems issue or a people issue?

> **Head of Settlement Ops:** Both. Checkers work from a general queue with no visibility of which items are racing a cut-off. If approvals were **ordered by time remaining to the next cut-off**, and the evidence pack was ready so the checker spent 2 minutes rather than 6, we'd make most windows. The ticketing system can hold that priority field. We just don't set it.

### Q6. SA: What identity, network and environment constraints apply?

> **Head of Settlement Ops / InfoSec (relayed):**
> - Everything runs in **Northbridge's AWS account, EU region (eu-west-1, Ireland)**. No cross-region inference or data movement.
> - Private connectivity (VPC endpoints) to S3 and Bedrock. No public internet egress from the workload.
> - Service identities per integration, least privilege, no shared credentials. Secrets in a managed secrets store.
> - SSI account numbers are **masked by default** in the API. Unmasking requires a separate permission that the system will **not** get in phase 1. The system compares masked values and hashes.
> - Separate dev / UAT / prod environments. Lab mocks must never hold real client data.

### Q7. SA: What happens when a source is unavailable?

> **Head of Settlement Ops:** The manual process must still work. If the system is down, analysts carry on as today from the ticket queue. If one source is down (say, the SSI DB), the system must **say so in the evidence pack** and mark the recommendation *incomplete*. It must never guess around the missing source.

### Q8. SA: Are there upcoming changes to these systems we should design around?

> **Head of Settlement Ops:**
> - **EU T+1 (October 2027):** batch windows may change. Core Platforms is considering a fourth window.
> - **ServiceNow upgrade** in Q2 2027, which might change the API.
> - **SSI DB vendor migration** planned for 2028. Keep the integration behind an interface.
> - Settlement Core is **not** being replaced before 2029. The batch constraint is here to stay.

---

## Session outputs

### Systems inventory v2 (changes from v1)
- **Added:** ticketing (ServiceNow), the SWIFT message archive (MT670/671, the authenticated SSI source) and the shared Ops mailbox.
- **Settlement Core detail:** SCIF v3 format, three windows with 30-minute prep cut-offs, all-or-nothing file rejection, UAT certification of two cycles, monthly change board.

### Autonomy boundary (agreed)

```
 READ (autonomous)          PREPARE (autonomous)          APPROVE (human)       RELEASE (human)
 trade capture ─┐           evidence pack + root cause    checker per line  ─►  team lead moves file
 SSI DB + hist. ├─► agent ─► draft fix / SSI request   ─►  (four-eyes)          staging/ ─► outbound/
 confirmations  │           draft SCIF line → validate                          (IAM: no system access)
 SOPs / SWIFT  ─┘           batch assembled in staging/
```

### New constraints for WITHIN
- Settlement Core: SCIF v3 batch file only. Prep cut-offs at 05:30 / 10:30 / 15:00 CET. One bad line rejects the whole file. New producer needs UAT certification (two cycles) and change-board approval (4–6 weeks).
- The system has **no permission to release**, enforced through IAM. SSI values are masked, with no unmask permission.
- eu-west-1 only, private connectivity, separate environments.
- Graceful degradation: a missing source gives an *incomplete* recommendation, never a guess.

### Long-lead actions
| # | Action | Owner | Lead time |
|---|---|---|---|
| SA-1 | Book a Core Platforms change-board slot for a new file producer | Sponsor | 4–6 weeks |
| SA-2 | Access requests: SSI DB, SWIFT archive, mailbox (DLP review) | Sponsor + InfoSec | 2–3 weeks |
| SA-3 | Obtain the SCIF v3 spec and 3 months of sample response files | Core Platforms | 1 week |

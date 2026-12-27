# ClaimsTrack Pro — final architecture draft

**Status:** Final draft for review. Design only. No implementation.  
**Date:** 2026-12-27  
**Scope:** Professional claims — CMS-1500 / X12 837P, 835 ERA, 277CA — multi-client RCM follow-up.  
**Out of scope:** 837I, dental, EHR charge capture, patient statements beyond tracking patient balances, and formal HIPAA attestation.

**Baseline:** other-team v2.0 freeze, `/cursor/stores/bc-f9f4f21b-e1d9-4218-8976-4ab66e650a3e/uploads/claimstrack_pro_final_professional_claims_architecture_v2_0.md`  
**Decisions locked in this draft:** Patient AR queue; appeal and correctable denial before expired initial timely filing; CAS posted to service lines; PLB only on the referenced claim, including negative amounts; CAS group CR posted as a line correction; write-off above the representative limit requires approval.

---

## 1. What the system is

ClaimsTrack Pro is the post-billing system of record for professional claim follow-up. It stores the billed 837P image, ingests 277CA acknowledgments and hierarchical 835 remittances, derives balances from an append-only signed ledger, and routes each open claim to exactly one workqueue.

A claim stays open while any collectible amount remains, including patient responsibility. Payer follow-up and patient collections are separate queues.

---

## 2. Invariants

1. A professional claim is a header plus one or more service lines. Lines carry DOS, POS, CPT/HCPCS, up to four modifiers, units, diagnosis pointers, and money. Lines keep stable ids. Lines are never keyed on CPT alone. ICD-10 is never a comma-separated header string.
2. `Patient` and `Subscriber` are separate client-owned entities. Member ID, group number, and relationship live on `Coverage`. No SSN in this design.
3. `financial_events` and `ledger_postings` are the only money authority. Line and claim balances are derived. Status changes and deploys never zero a balance.
4. Every tenant-owned table carries `client_id` and is protected by PostgreSQL FORCE ROW LEVEL SECURITY, for API requests and worker jobs.
5. One workqueue. `ClaimBucket` is retired for live routing. Follow-up SLA, timely filing, and appeal deadline are three separate clocks from the client’s payer calendar.
6. GET requests never assign or mutate a claim. Assignment, lock, version, client scope, lifecycle, and write-off limits are enforced in the write transaction.
7. Locks, jobs, and MFA secrets live in PostgreSQL. No production process `Map`.
8. No real PHI until TLS, httpOnly cookie sessions, all-role encrypted MFA, verified SSO or SSO off, FORCE RLS, PHI view/export audit, encrypted storage, and BAA-capable hosting are live.
9. Every CAS amount posts to a service line. A claim-level CAS is allocated to lines or held as a data exception. It is not kept as a standing header balance.
10. Patient responsibility stays in open AR until it is paid or written off. After the payer balance is finished, the claim moves to the **Patient AR** queue.

---

## 3. Runtime

```
React SPA — 4 role hubs, 3-pane workbench, TanStack Query / Table / Virtual
        │ HTTPS, httpOnly cookie, CSRF
        ▼
Nginx or ALB
        ├── claimsflow-api (Fastify, RLS transaction, state machine, locks)
        └── claimsflow-worker (pg-boss, per-client RLS, ingest, recompute, nightly snapshots)
                ▼
        PostgreSQL 16 — FORCE RLS, claim_locks, pg-boss, partitioned audit log
                ▼
        S3 SSE-KMS — raw 837P / 835 / 277CA, attachments, restore-tested backups
```

A file upload and its job commit in one transaction. Redis is not required for the first production shape. Single EC2 is acceptable only for a non-PHI demo.

---

## 4. Data model

Every table except global `users`, `roles`, and `permissions` carries non-null `client_id`.

### 4.1 Tenancy

- `clients`
- `client_policies`: aging basis, aged days, SLA days, high-dollar threshold, `writeoff_rep_limit` default 25.00, `writeoff_mgr_limit` default 1000.00, `self_claim_enabled` default false, `pm_is_balance_source` default false, `mfa_required`, `session_idle_mins`
- `teams`, unique `(client_id, name)`
- `user_client_access`: role template and permission overrides per client
- Permissions: `claim.read.assigned`, `claim.read.client`, `claim.work`, `claim.reassign`, `claim.self_claim`, `claim.work_patient_ar`, `financial.post`, `writeoff.request`, `writeoff.approve`, `phi.view_unredacted`, `phi.export`, `catalog.admin`, `lock.force_release`

### 4.2 Masters and coverage

- `payers`, unique `(client_id, code)`, with TFL and appeal days and calendar type
- `payer_aliases`, unique `(client_id, lower(trim(alias)))`
- `providers`, `facilities`
- `patients`: MRN, account, name, DOB, sex. No member ID.
- `subscribers`: client-owned policyholder identity
- `coverages`: patient, subscriber, payer, relationship, COB sequence 1/2/3, subscriber member ID, optional patient member ID, group, plan, dates
- `encounters` optional: patient, account, facility, rendering provider, DOS from/to

### 4.3 Claim

`claims`, unique `(client_id, claim_number)`:

- Links: patient, coverage, optional encounter, optional original claim, billing / rendering / referring provider, facility, POS, statement dates, billed date, submitted date
- Caches: latest frequency, latest payer ICN. Authoritative values live on `claim_submissions`
- `payer_sequence` 1/2/3
- `balance_owner`: `PAYER`, `NEXT_PAYER`, `PATIENT`, or `NONE`
- `lifecycle_state`, `display_status_code`, `version`
- `workqueue`, `sla_state`, `is_high_dollar`, `risk_score`, `priority_explanation`
- `timely_filing_deadline`, `tfl_type`, `next_appeal_deadline` cached from open denials
- ready date, SLA due date, follow-up date, last qualifying work, assignee, team
- Derived caches: billed, allowed, paid, contractual, other adjustment, patient responsibility, write-off, denied (informational, never subtracted), payer remaining, patient remaining, total remaining

`total_remaining` = payer remaining + patient remaining.  
`payer_remaining` is the unpaid amount still owed by a payer.  
`patient_remaining` is the unpaid patient responsibility.

- `claim_diagnoses`: pointer 1–12, ICD-10, unique `(claim_id, pointer_pos)`
- `claim_submissions`: sequence, frequency 1/7/8, coverage, payer, COB sequence, ICN, trace, 277CA ack, parent submission
- `claim_lines`: stable id, unique line number, unique line control number when present, line DOS, POS, rendering provider, optional ordering NPI, CPT/HCPCS, mod1–mod4, units, diagnosis pointers, prior auth, optional NDC, charge, and derived line amounts including payer remaining, patient remaining, and line remaining

### 4.4 Remit, ledger, work

- `remittance_batches`: status `RECEIVED` / `BALANCED` / `POSTED` / `EXCEPTION`, BPR, trace, hash, object key
- `remit_claims`, `remit_lines`
- `remit_adjustments`: claim-level or line-level CAS as received, groups `CO` `PR` `OA` `PI` `CR`
- `remit_remarks`: every remark
- `provider_level_adjustments`: PLB, matched claim when the reference identifies one, status `ALLOCATED` or `PROVIDER_EXCEPTION`
- `financial_events`: signed amount, unique `(client_id, source_system, source_txn_id)`, payer name, facility code, rendering NPI
- `ledger_postings`: event, claim, **claim line required**, signed posted amount, optional appeal and denial
- `denials`, `appeals`, `write_off_requests`, `claim_actions`
- notes, follow-ups, attachments, status history, classification history, read-only bucket history
- `claim_locks`, primary key `(client_id, claim_id)`
- `carc_recoverability`, `allocation_runs`, `import_jobs`
- inventory snapshots and records, daily AR and productivity snapshots
- append-only `audit_logs`
- pg-boss jobs

`ledger_postings.claim_line_id` is required. Header-only postings are not used.

---

## 5. Ledger

Positive posted amount increases remaining. Negative posted amount decreases remaining.

| Event | Stored sign | Effect |
|-------|-------------|--------|
| `CHARGE`, `OPENING_BALANCE` | Positive | Increases remaining |
| `PAYMENT` | Negative | Decreases payer remaining |
| `CONTRACTUAL_ADJ`, `OTHER_ADJ` | Negative | Decreases remaining |
| `PR_TRANSFER` | Zero to total remaining | Moves the amount from payer remaining to patient remaining. `balance_owner` becomes `PATIENT` when payer remaining is 0. |
| `PATIENT_PAYMENT` | Negative | Decreases patient remaining |
| `WRITE_OFF` | Negative | Decreases the remaining bucket being written off |
| `REFUND` | Positive | Increases remaining |
| `REVERSAL` | Positive | Restores remaining |
| `RECOUPMENT` | Signed opposite the PLB effect on the check | Restores or reduces remaining on the referenced claim’s lines |
| `CORRECTION` | Signed from the CAS CR amount | Corrects the line. Reopens the claim if it was closed. |
| `PM_RECONCILIATION_ADJ` | Signed | Only if `pm_is_balance_source` is true and the period has no 835 |

Denial rows are non-cash. They do not reduce remaining.

Appeal overturn cash posts as `PAYMENT` linked by `appeal_id`. It is not also posted as a second recovery event.

Each event, its line postings, and the cache recompute commit in one transaction.

Opening balance key: `opening:<claim_id>:<line_id>`.

Current `financial_events` stay quarantined until finance signs the opening-balance mapping.

### 5.1 CAS posting

1. A CAS under a service line posts to that `claim_line`.
2. A CAS on the claim, before service lines, is allocated to lines. Use the line reference on the remit when present. Otherwise allocate only when one line can receive the full amount without ambiguity.
3. If the claim-level CAS cannot be allocated to lines, post nothing and route the claim to `DATA_EXCEPTIONS`.
4. Do not leave the amount on the claim header.

Group rules, all on the line:

- `CO`, non-denial: `CONTRACTUAL_ADJ`
- `OA` or `PI`, non-denial: `OTHER_ADJ`
- `PR` CARC 1, 2, or 3: stays in line remaining as patient responsibility until transferred. If secondary coverage exists, route to secondary billing first. Do not post `PR_TRANSFER` early.
- Denial CAS: create a `denial` row. Do not also reduce remaining.
- `CR`: post `CORRECTION` on the line, signed from the CAS amount. Do not also post the same CR as contractual, other adjustment, or denial. If the line was closed, reopen the claim to `REOPENED_RECOUPMENT` or `IN_PROGRESS`.

### 5.2 PLB

- If the PLB reference identifies a claim, allocate the signed amount to that claim’s lines and post `RECOUPMENT`.
- Positive PLB reduces the check and restores remaining. Negative PLB increases the check and reduces remaining.
- If the reference does not identify a claim, store `PROVIDER_EXCEPTION` and change no claim balance.
- Never spread an unmatched PLB across open claims.

### 5.3 Batch gate

Before any ledger post:

`abs((sum of CLP paid − sum of PLB) − BPR amount) <= 0.01`

An unbalanced batch becomes `EXCEPTION` and posts nothing.

---

## 6. Ingest and matching

835 parser reads ISA delimiters, every CLP, every SVC, every CAS triplet, every remark, and every PLB. DTM 405 is the payment date, never DOS.

CLP02:

- 1, 2, 3: post payment and adjustments
- 4: create denials; remaining stays open
- 19, 20, 21: mark forwarded and queue secondary follow-up; do not change coverage or payer sequence
- 22: post reversal; reopen a terminal claim
- 23: data exception

277CA rejection sets the submission to `REJECTED_277CA` and routes immediately to `CLEARINGHOUSE_REJECTED`.

Claim match, within client:

1. Claim number
2. Payer ICN
3. Account + DOS + payer or alias; one hit matches; several hits fall through
4. Rendering NPI
5. Billed amount or principal CPT
6. Else data exception

Unmatched inventory does not create a claim. A header stub with no lines stays in `DATA_EXCEPTIONS`.

Line match: REF 6R, then DOS + CPT + sorted modifiers + charge, then line number only on an already matched claim.

---

## 7. Lifecycle and write-off

Transitions check the matrix and `expectedVersion`. Stale version returns 409.

| Current | Allowed next | Guard |
|---------|--------------|-------|
| `NEW` | `SUBMITTED`, `CLEARINGHOUSE_REJECTED`, `IN_PROGRESS` | |
| `CLEARINGHOUSE_REJECTED` | `IN_PROGRESS`, `RESUBMITTED` | Resubmit creates frequency 1 |
| `SUBMITTED`, `PENDING_PAYER` | `IN_PROGRESS`, `PAYMENT_IN_TRANSIT`, `PAID_PARTIAL`, `DENIED_NEW`, `BILLED_SECONDARY`, `RESOLVED` | Resolved requires total remaining 0 |
| `DENIED_NEW` | appeal, resubmit, coding, records, COB, `TRANSFERRED_PATIENT_RESP`, write-off approval, `WRITTEN_OFF`, escalate | Taxonomy required. Direct `WRITTEN_OFF` only when the amount is within the rep limit and remaining becomes 0. |
| `RESUBMISSION_REQUIRED` | `RESUBMITTED` | Frequency 7 or 8, ICN, parent submission |
| `APPEAL_REQUIRED` | `APPEAL_SUBMITTED_L1`, peer-to-peer, write-off approval | Creates L1 appeal |
| `APPEAL_SUBMITTED_L1` | L2, `RESOLVED`, `DENIED_NEW`, write-off approval | L2 creates an appeal |
| `PENDING_WRITE_OFF_APPROVAL` | `WRITTEN_OFF`, `DENIED_NEW`, `IN_PROGRESS` | Approver and dollar tier |
| `TRANSFERRED_PATIENT_RESP` | `RESOLVED`, `WRITTEN_OFF`, `IN_PROGRESS` | Resolved requires patient remaining 0 |
| `RESOLVED`, `CLOSED`, `WRITTEN_OFF` | `REOPENED_RECOUPMENT` | Manager/admin, or 835 reversal, CR correction, or allocated PLB |
| `REOPENED_RECOUPMENT` | `IN_PROGRESS`, `DENIED_NEW`, `APPEAL_REQUIRED`, escalate | |

Write-off:

- Amount at or under the rep limit: representative posts with a catalog code.
- Above the rep limit and up to the manager limit: pending request, manager approves.
- Above the manager limit: administrator approves.
- Posted event stores payer name, facility code, and rendering NPI.

`DENIED_NEW` may go directly to `WRITTEN_OFF` only inside the representative limit. Larger denial write-offs go through `PENDING_WRITE_OFF_APPROVAL`.

---

## 8. Queues and clocks

Three clocks:

- Follow-up SLA from client policy and qualifying `claim_actions` only
- Timely filing from the payer rule
- Appeal deadline stored on the denial; claim cache is the earliest open denial deadline

First match wins. One stored queue. `is_high_dollar` is a badge and filter.

1. `CLEARED` — terminal lifecycle and total remaining 0, including patient remaining 0
2. `WRITE_OFF_APPROVAL` — pending write-off
3. `SUPERVISOR_ESCALATION`
4. `DATA_EXCEPTIONS` — missing DOS or payer, stub with no lines, unmatched remit, or unallocated claim-level CAS
5. `APPEAL_URGENT` — open appeal deadline within 14 days
6. `DENIAL_TRIAGE` — open denial with no qualifying action since the denial date
7. `CLEARINGHOUSE_REJECTED` — no wait
8. `TFL_CRITICAL` — filing deadline within 30 days, and the claim still needs submission, correction, or acceptance
9. `TFL_EXPIRED_REVIEW` — filing deadline passed, claim never accepted, and no open appeal or corrected-claim window remains
10. `PATIENT_AR` — payer remaining is 0, patient remaining is greater than 0, and no secondary coverage is still billable
11. Aged SLA queues
12. Current SLA queues
13. `PENDING_CLEAN_ADJUDICATION` — clean submitted claim, fewer than 20 days from submission
14. `NO_DUE`

Rules for the new order:

- An open appeal or a correctable denial is worked before expired initial timely filing.
- `TFL_EXPIRED_REVIEW` is for claims that can no longer be filed or appealed. It is not used to park a denied claim whose appeal window is still open.
- `PATIENT_AR` is a separate queue. Insurance follow-up representatives do not see it unless they have `claim.work_patient_ar`.
- A claim with both payer remaining and patient remaining stays in the payer queue. The patient amount stays visible on the line.
- Patient AR keeps its own follow-up, payment, and write-off. Aging and high-dollar can show as badges inside Patient AR.

Risk score 0–100 sorts inside the selected queue: timely filing or appeal proximity 30, dollars 25, denial recoverability 20, aging 15, SLA stall 10. Recoverable CARCs come from `carc_recoverability`.

---

## 9. Assignment and locks

- GET, including timeline and related patient AR, never assigns a claim.
- Representatives read assigned claims unless they have `claim.read.client`.
- Self-claim is an explicit POST on an unassigned claim, and only when policy allows it.
- A claim assigned to another representative is read-only until reassigned.
- Every write checks `claim_locks(client_id, claim_id)` and `version`. The lock uses the claim’s own client id.
- Manager force-unlock requires `lock.force_release` and an audit row.

---

## 10. Security and deploy

- TLS. HttpOnly Secure cookie. CSRF. No JWT in login JSON or `sessionStorage`.
- One MFA path for every role. Encrypt the TOTP secret.
- Delete unsigned SAML helpers. SSO stays off until a vetted library verifies signature, audience, recipient, time, and replay.
- FORCE RLS on API and worker. No `BYPASSRLS`.
- One PHI redaction path. `PHI_VIEW` and `PHI_EXPORT` audited with `client_id`.
- Deploy runs `prisma migrate deploy` only. No `accept-data-loss`. No balance-zeroing SQL.

---

## 11. Scale and analytics

Recompute walks each client’s open claims in batches of 1,000, reads the latest completed snapshot per type for that client, and updates with set-based SQL against real table and column names.

Open predicate:

`total_remaining <> 0 AND lifecycle_state NOT IN (RESOLVED, WRITTEN_OFF, CLOSED) AND client_id IN caller scope`

Patient AR claims are open. They are excluded from payer-queue counts and included in Patient AR counts and total open AR.

Report separately:

- Payer AR
- Patient AR
- Total open AR = payer AR + patient AR

Aging bands do not overlap. Over-90 means age greater than 90. Multi-client denial totals use each client’s latest denial snapshot. Day-90 is not counted in both the 61–90 band and over-90.

The 500k-claim recompute time is a soak target to measure, not a result already achieved.

---

## 12. UI

Four hubs: AR Workbench, Operations, Revenue Health, Pipelines and Governance.

The workbench shows the 837P header, every service line, and the remit overlay. Save and Next releases the lock and opens the next unlocked claim.

Patient AR is its own queue card. The line grid shows payer remaining and patient remaining separately.

Managers get denial clusters, write-off approval, lock monitor, and allocation. Leadership sees payer AR, Patient AR, and the control report: sum of claim remaining equals ledger remaining.

---

## 13. Build order

**Phase 0.** Stop deploy data-loss and balance SQL. Stop GET assignment. Disable stub SSO and MFA. Fix dashboard client scope, write-off identity fields, open-claim constant, and latest-snapshot flags.

**Phase 1.** Cookie auth, all-role MFA, client-scoped masters, FORCE RLS, durable locks, pg-boss, append-only audit.

**Phase 2.** Canonical schema, 835 and 277CA parsers, matcher, line-level CAS posting, PLB and CR rules, ledger, lifecycle, write-off tiers, Patient AR balances.

**Phase 3.** Retire live buckets. Payer clocks. Queue order in section 8, including Patient AR. Chunked recompute. Snapshot KPIs.

**Phase 4.** Four hubs and the 3-pane workbench.

Exit for the money core: every CAS is on a line or in data exceptions; a multi-line 835 balances to BPR; line remaining, claim remaining, and ledger remaining agree; a patient balance remains open in Patient AR until paid or written off.

Do not add 837I fields. Do not keep “ledger must not change AR.” Do not put real PHI on the current HTTP deployment after Phase 0.

---

## 14. Defaults

| Decision | Default |
|----------|---------|
| Operator | Multi-client billing company; password plus MFA first |
| Ingest | Line-complete files plus 835 and 277CA upload |
| Write-off | Rep 25.00, manager 1,000.00, administrator above that |
| Self-claim | Off unless the client enables it |
| Patient AR | Separate queue; insurance reps excluded unless granted `claim.work_patient_ar` |
| Migration | Clean reset if the current database is demo-only; backfill if live claims must be kept |
| PHI | None until Phase 1 exit and BAA-capable hosting |

These defaults can be overridden before Phase 2.

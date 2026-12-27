# ClaimsTrack Pro — revised professional-claims architecture

**Status:** Revised draft for review. Design only. No implementation.  
**Date:** 2026-12-27  
**Scope:** Professional claims — CMS-1500 / X12 837P, 835 ERA, 277CA — multi-client RCM follow-up.  
**Out of scope:** 837I, dental, EHR charge capture, patient statements beyond tracking patient balances, and formal HIPAA attestation.

**Supersedes:** `/cursor/stores/bc-f9f4f21b-e1d9-4218-8976-4ab66e650a3e/docs/claimstrack-pro-final-architecture-draft.md`  
**Functional rules incorporated from:** `/cursor/stores/bc-f9f4f21b-e1d9-4218-8976-4ab66e650a3e/docs/claimstrack-pro-functional-solution-reconciliation.md`

This revision keeps the professional-claim model and adds the ledger, remit, and queue rules required to post and route real 835 outcomes.

---

## 1. What the system is

ClaimsTrack Pro is the post-billing system of record for professional claim follow-up. It stores the billed 837P image, ingests 277CA acknowledgments and hierarchical 835 remittances, derives payer and patient balances from an append-only ledger, and routes each open claim to exactly one workqueue.

A claim stays open while payer remaining, patient remaining, or an open contract underpayment remains. Payer follow-up and Patient AR are separate queues.

---

## 2. Invariants

1. A professional claim is a header plus one or more service lines. Lines carry DOS, POS, CPT/HCPCS, up to four modifiers, units, diagnosis pointers, and money. Lines keep stable ids. Lines are never keyed on CPT alone. ICD-10 is never a comma-separated header string.
2. `Patient` and `Subscriber` are separate client-owned entities. Member ID, group number, and relationship live on `Coverage`. No SSN in this design.
3. `financial_events` and `ledger_postings` are the only money authority. Balances are derived from bucketed postings. Status changes and deploys never zero a balance.
4. Every tenant-owned table carries `client_id` and is protected by PostgreSQL FORCE ROW LEVEL SECURITY, for API requests and worker jobs.
5. One workqueue. `ClaimBucket` is retired for live routing. Follow-up SLA, timely filing, and appeal deadline are three separate clocks.
6. GET requests never assign or mutate a claim. Assignment, lock, version, client scope, lifecycle, and write-off limits are enforced in the write transaction.
7. Locks, jobs, and MFA secrets live in PostgreSQL.
8. No real PHI until TLS, httpOnly cookie sessions, all-role encrypted MFA, verified SSO or SSO off, FORCE RLS, PHI view/export audit, encrypted storage, and BAA-capable hosting are live.
9. Every CAS amount posts to a service line. A remit claim posts as one unit. An unallocatable claim-level CAS holds that remit claim and does not leave a header balance.
10. Patient responsibility stays in open AR until paid or written off. After the last billable payer, the claim moves to Patient AR.
11. Denial creation is driven by line CAS rules. CLP02 `4` is not the only denial path.
12. A claim is cleared only when total remaining is 0 and no contract underpayment is still open.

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

### 4.1 Tenancy and policy

- `clients`
- `client_policies`: aging basis, aged days, payer SLA days, `patient_recently_worked_days`, `patient_ready_sla_days`, high-dollar threshold, `writeoff_rep_limit` default 25.00, `writeoff_mgr_limit` default 1000.00, `writeoff_cumulative_window` default lifetime of the claim, `self_claim_enabled` default false, `secondary_billing_mode` default `SAME_CLAIM`, `patient_payment_source` (`MANUAL` / `PM_FILE` / `BOTH`), `underpayment_tolerance_amount` default 5.00, `pm_is_balance_source` default false, `mfa_required`, `session_idle_mins`
- `teams`, unique `(client_id, name)`
- `user_client_access`
- Permissions include `claim.work_patient_ar`, `writeoff.approve`, `phi.view_unredacted`, `phi.export`, and `lock.force_release`
- `action_catalog` flags: `is_qualifying_work`, `clears_denial_triage`, `requires_call_ref`, `requires_next_followup`

### 4.2 Masters, coverage, and posting rules

- `payers`, `payer_aliases`, `providers`, `facilities`
- `patients`: MRN, account, name, DOB, sex. No member ID.
- `subscribers`: client-owned
- `coverages`: patient, subscriber, payer, relationship, COB sequence 1/2/3, member IDs, dates, `cob_exhausted`
- `encounters` optional
- `carc_posting_rules`: optional payer and COB sequence, CAS group, CARC, line paid state, result `CONTRACTUAL` / `DENIAL` / `PATIENT_RESP` / `PRIOR_PAYER_OFFSET` / `CORRECTION` / `INFORMATIONAL`
- `payer_fee_schedules`: payer, CPT/HCPCS, optional modifier and POS, effective dates, contract allowed amount

### 4.3 Claim

`claims`, unique `(client_id, claim_number)`:

- Patient, coverage, optional encounter, optional `original_claim_id`, billing / rendering / referring provider, facility, POS, statement from/to, billed date, submitted date
- Latest frequency and payer ICN are caches. Authoritative values live on `claim_submissions`
- `payer_sequence` 1/2/3
- `balance_owner`: `PAYER`, `NEXT_PAYER`, `PATIENT`, or `NONE`
- `lifecycle_state`, `display_status_code`, `version`
- `accepted_at`, `patient_ar_started_at`
- workqueue, SLA, `is_high_dollar`, `has_open_underpayment`, risk score
- timely-filing deadline, appeal-deadline cache, assignee, team
- Derived caches: billed, allowed, paid, contractual, other adjustment, patient responsibility, write-off, denied, payer remaining, patient remaining, total remaining

`payer_remaining` = sum of postings in bucket `PAYER`.  
`patient_remaining` = sum of postings in bucket `PATIENT`.  
`total_remaining` = payer remaining + patient remaining.  
`NON_AR_CASH` never enters those three balances.

- `claim_diagnoses`
- `claim_submissions`: frequency 1/7/8, coverage, payer, COB sequence, ICN, 277CA ack, parent submission
- `claim_lines`: stable id, unique line number, unique line control number when present, `is_synthetic`, line DOS, POS, rendering provider, optional ordering NPI, CPT/HCPCS, modifiers, units, diagnosis pointers, prior auth, optional NDC, charge, `line_work_state`, `underpayment_variance`, `has_open_underpayment`, and derived bucket balances

A claim may have either one active synthetic line or real lines, never both after conversion.

### 4.4 Remit, ledger, and work

- `remittance_batches`: status `RECEIVED` / `BALANCED` / `POSTING` / `PARTIALLY_POSTED` / `POSTED` / `EXCEPTION`
- `remit_claims`: posting status `PENDING` / `POSTED` / `EXCEPTION` / `REVERSED`, CLP sequence in the batch
- `remit_lines`: SVC sequence
- `remit_adjustments`, `remit_remarks`, `provider_level_adjustments`
- `financial_events`: signed amount, unique `(client_id, source_system, source_txn_id)`
- `ledger_postings`: event, claim, claim line, `balance_bucket`, signed `posted_amount`. Claim line is required except for `NON_AR_CASH`
- denials, appeals, write-off requests, actions, notes, follow-ups, attachments, histories
- `claim_locks`, primary key `(client_id, claim_id)`
- inventory, daily snapshots, allocation runs, import jobs, append-only audit log, pg-boss

`source_txn_id` includes batch id, CLP sequence, and SVC sequence so a reversal and its corrected claim in the same 835 do not collide.

---

## 5. Ledger

### 5.1 Buckets

Every AR posting names a bucket.

| Bucket | Meaning |
|--------|---------|
| `PAYER` | Amount still collectible from a payer |
| `PATIENT` | Amount transferred to patient responsibility |
| `NON_AR_CASH` | Cash that is not claim AR, such as payer interest |

A $50 patient transfer writes two postings in one transaction: `-50.00` in `PAYER` and `+50.00` in `PATIENT`. Total remaining does not change. Payer remaining and patient remaining do.

Write-off and refund name the bucket they affect.

### 5.2 Events

Posted amount for payment, contractual adjustment, and other adjustment is the negative of the raw X12 amount. A negative reversal amount therefore restores the prior posting.

| Event | Bucket | Effect |
|-------|--------|--------|
| `CHARGE`, `OPENING_BALANCE` | `PAYER` | Increases payer remaining |
| `PAYMENT`, `PATIENT_PAYMENT` | `PAYER` or `PATIENT` | Decreases that bucket |
| `CONTRACTUAL_ADJ`, `OTHER_ADJ` | `PAYER` | Decreases payer remaining |
| `PR_TRANSFER` | `PAYER` and `PATIENT` | Moves amount between buckets |
| `WRITE_OFF` | `PAYER` or `PATIENT` | Decreases that bucket |
| `REFUND` | `PAYER` or `PATIENT` | Increases that bucket |
| `REVERSAL`, `VOID_REVERSAL`, `RECOUPMENT`, `CORRECTION` | Same bucket as the amount being corrected | Restores or reduces that bucket |
| `PAYER_INTEREST` | `NON_AR_CASH` | Does not change claim AR |
| `PM_RECONCILIATION_ADJ` | Named bucket | Only if PM is the balance source and the period has no 835 |

Denial rows are non-cash. Appeal overturn cash posts as `PAYMENT` linked by `appeal_id`.

### 5.3 CAS posting

A remit claim posts only when every CAS on it can be placed on a service line.

1. Line CAS posts to that line.
2. Claim-level CAS is allocated by line reference, or only when one line can take the full amount without ambiguity.
3. If any CAS cannot be placed, post nothing for that remit claim and keep the raw CAS in data exceptions. Other remit claims on the check may post.

Posting result comes from `carc_posting_rules`:

- `CONTRACTUAL` posts `CONTRACTUAL_ADJ`
- `DENIAL` creates a denial and does not reduce remaining
- `PATIENT_RESP` stays in payer remaining until transfer
- `PRIOR_PAYER_OFFSET`, including `OA-23` on CLP02 2 or 3, does not reduce remaining. Reconcile it to the prior payer’s posted payment and contractual adjustment. A mismatch is an exception
- `CORRECTION` posts `CORRECTION` and does not also post as contractual or denial
- `INFORMATIONAL` changes no balance
- Unmapped codes post nothing and go to data exceptions

`OA-94` is not an offset unless a posting rule says so.

### 5.4 Patient transfer

On the remit transaction, for each line with patient-responsibility CARC 1, 2, or 3:

- If no active next coverage exists for that service date, post `PR_TRANSFER` immediately.
- If next coverage exists, set `balance_owner = NEXT_PAYER` and do not transfer.
- Transfer later only after the final payer remit, or after audited `MARK_NEXT_COVERAGE_UNBILLABLE`.

### 5.5 Reversals, voids, and replacements

Process CLP segments in file order. A CLP02 `22` followed by a corrected CLP in the same 835 is one re-adjudication. Set lifecycle from the net result. Do not raise a false recoupment alarm when the corrected claim replaces the reversal in the same file.

- Frequency 7 on the same claim number creates a new submission. Post charge deltas only for lines whose billed charge changed. Do not void the claim.
- Frequency 7 under a new claim number, after acceptance, posts `VOID_REVERSAL` on the original claim and keeps charges on the replacement.
- Frequency 8, after acceptance, posts `VOID_REVERSAL` on the original lines and closes the claim only when total remaining is 0.

### 5.6 PLB, interest, and batch balance

- A PLB changes claim lines only when its reference identifies that claim. Positive and negative PLB amounts are both applied.
- An unmatched PLB stays a provider exception and changes no claim.
- `AMT*I` and PLB `L6` post as `PAYER_INTEREST` in `NON_AR_CASH`. They do not create a line credit balance.

Batch cash identity, within $0.01:

`sum(CLP paid) − sum(PLB) = BPR amount`

Interest included in the check total is part of that identity. A batch is `POSTED` only when every remit claim is posted. If some claims are held, status is `PARTIALLY_POSTED`, and posted cash plus held claim cash must equal BPR. Held cash is not posted AR.

### 5.7 Opening balance

A header-only stub gets one synthetic line and an `OPENING_BALANCE` posting. The stub stays in data exceptions and cannot be denied or appealed. When real lines arrive, one transaction reverses the synthetic balance and posts the real lines. If real remaining does not equal the prior stub remaining, and no payment or adjustment rows explain the delta, the delta stays in data exceptions.

---

## 6. Ingest and matching

The 835 parser reads ISA delimiters, every CLP, every SVC, every CAS triplet, every remark, PLB, and claim interest. DTM 405 is the payment date.

CLP02 `1`, `2`, `3`, and `4` all run line-level posting rules. CLP02 `19`, `20`, and `21` mark the remit forwarded and queue secondary work without changing coverage. CLP02 `22` is a reversal. CLP02 `23` is a data exception.

277CA rejection routes immediately to `CLEARINGHOUSE_REJECTED`. 277CA does not outrank an 835 denial.

`accepted_at` is the earliest of 277CA acceptance, a recorded payer ICN, or a posted remit whose CLP02 is not 23.

Claim match, within client:

1. Claim number
2. Payer ICN
3. Account + `statement_from_date` + payer or alias
4. Rendering NPI
5. Billed amount or principal CPT
6. Else data exception

Line match uses REF 6R, then line DOS + CPT + sorted modifiers + charge, then line number only on an already matched claim.

Unmatched inventory does not create a claim.

Denial precedence: 835, then denial snapshot. A snapshot opens denial triage only when no 835 remit claim exists for that claim and payer on or after the snapshot denial date.

---

## 7. Lifecycle and write-off

Transitions check the matrix and claim version.

| Transition | Guard |
|------------|-------|
| `PAID_PARTIAL` | At least one posted payment and total remaining > 0 |
| `BILLED_SECONDARY` | Secondary submission, or a forwarded remit |
| `PAYMENT_IN_TRANSIT` | Unposted remit, or payer call reference plus expected pay date |
| `TRANSFERRED_PATIENT_RESP` | Payer remaining 0 and patient remaining > 0 |
| `RESOLVED`, `WRITTEN_OFF`, `CLOSED` | Total remaining 0 and no open underpayment |
| `DENIED_NEW` → `WRITTEN_OFF` | Amount within the representative cumulative limit, and remaining becomes 0 |

Secondary billing mode `SAME_CLAIM` keeps one claim and changes payer sequence only on secondary submission or secondary remit. Mode `NEW_CLAIM` creates the linked secondary claim. A secondary denial opens on that coverage.

Write-off approval:

- Representative may post only when this request, plus posted and pending write-offs on the claim inside the cumulative window, stays within the rep limit.
- Above the rep limit and up to the manager limit, a manager approves.
- Above the manager limit, an administrator approves.
- The posted event stores payer name, facility code, and rendering NPI.

---

## 8. Queues

First match wins. `is_high_dollar` is a badge and filter.

Each line has a work state: paid, denied unworked, denied in work, underpaid, secondary pending, patient open, credit, or cleared. The claim queue is the highest open line condition, using this order:

1. `CLEARED` — terminal lifecycle, total remaining 0, no open underpayment
2. `CREDIT_BALANCE_REVIEW` — payer remaining < 0 or patient remaining < 0
3. `WRITE_OFF_APPROVAL`
4. `SUPERVISOR_ESCALATION`
5. `DATA_EXCEPTIONS` — missing DOS or payer, synthetic stub, unmapped CARC, or held remit claim
6. `TFL_CRITICAL` — `accepted_at` is null and filing deadline is within 30 days; 0–15 days sort first
7. `APPEAL_URGENT` — unsubmitted open denial with appeal deadline within 14 days
8. `CLEARINGHOUSE_REJECTED`
9. `DENIAL_TRIAGE` — open denial with no triage-clearing action
10. `UNDERPAYMENT_REVIEW` — contract underpayment beyond tolerance, even if payer remaining is 0
11. `SECONDARY_BILLING_READY` — `balance_owner = NEXT_PAYER`
12. `TFL_EXPIRED_REVIEW` — never accepted, filing deadline passed, and no open appeal or denial window
13. `PATIENT_AR` — payer remaining 0, patient remaining > 0, no billable secondary coverage
14. Aged payer SLA queues
15. Current payer SLA queues, including submitted appeals waiting on the payer
16. `PENDING_CLEAN_ADJUDICATION` if clean and fewer than 20 days from submission, otherwise `NO_DUE`

Denial triage clears only when every open denial has a line-level triage-clearing action, an action marked for all open denials, or a closing posting. A note, voicemail, or portal-down action does not clear it.

`APPEAL_URGENT` does not include a denial whose appeal is already submitted. Those claims follow the payer response due date in the SLA queues.

Patient AR:

- Sets `patient_ar_started_at` and ages from that date
- Clears the assignee unless that user has `claim.work_patient_ar`
- Uses the patient SLA days
- Is hidden from insurance representatives who lack that permission

Underpayment uses the fee schedule. If no contract allowed amount exists, the claim is not flagged as a contract underpayment. Tolerance default is $5.00.

---

## 9. Assignment, security, and analytics

- GET never assigns a claim.
- Representatives read assigned claims unless they have client-wide read.
- Self-claim is an explicit action on an unassigned claim, and only when policy allows it.
- Every write checks the claim’s own client lock and version.
- TLS, httpOnly cookie, CSRF, all-role encrypted MFA. SSO stays off until assertions are verified.
- FORCE RLS on API and worker. No `BYPASSRLS`.
- Audit rows store field names and masked or hashed PHI. Raw patient diffs require `phi.view_unredacted`, and that view is audited.
- Deploy runs `prisma migrate deploy` only.

Open claims include Patient AR and open underpayment. Report payer AR, Patient AR, and total open AR separately. Aging bands do not overlap. Over-90 means age greater than 90. Multi-client denial totals use each client’s latest snapshot only when no authoritative 835 denial exists.

---

## 10. UI

Four hubs: AR Workbench, Operations, Revenue Health, Pipelines and Governance.

The workbench shows the 837P header, a line summary such as open lines, unworked denials, and patient responsibility, and every non-zero line. Save and Next opens the next unlocked claim.

Patient AR, underpayment review, credit-balance review, secondary billing, and write-off approval are separate manager or specialist queues.

---

## 11. Build order

**Phase 0.** Stop deploy data-loss and balance SQL. Stop GET assignment. Disable stub SSO and MFA. Fix client scope, write-off identity, open-claim rules, and snapshot precedence.

**Phase 1.** Cookie auth, all-role MFA, client-scoped masters, FORCE RLS, durable locks, pg-boss, masked append-only audit.

**Phase 2.** Canonical schema, posting rules, bucketed ledger, 835 and 277CA parsers, matcher, synthetic opening lines, void and replacement reversals, lifecycle guards, Patient AR balances.

**Phase 3.** Queue order in section 8, payer clocks, underpayment and credit-balance queues, chunked recompute, snapshot KPIs.

**Phase 4.** Four hubs and the 3-pane workbench.

Money-core exit: a mixed three-line remit posts payment, denial, and patient responsibility correctly; secondary `OA-23` does not double-count primary payment; a same-file reversal and correction nets to the corrected adjudication; interest does not create a line credit; held remit claims can be replayed; Patient AR stays open until paid or written off; an underpaid claim does not clear only because `CO-45` zeroed payer remaining.

---

## 12. Defaults

| Decision | Default |
|----------|---------|
| Operator | Multi-client billing company; password plus MFA first |
| Ingest | Line-complete files plus 835 and 277CA upload |
| Write-off | Rep 25.00, manager 1,000.00, administrator above that; cumulative window is the life of the claim |
| Self-claim | Off unless the client enables it |
| Secondary billing | Same claim |
| Patient payment source | Manual |
| Underpayment tolerance | 5.00 |
| Patient AR | Separate queue; insurance assignee cleared on entry |
| PHI | None until Phase 1 exit and BAA-capable hosting |

These defaults can be overridden before Phase 2.

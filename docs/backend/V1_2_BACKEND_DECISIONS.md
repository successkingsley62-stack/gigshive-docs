# GigsHive Backend: Decisions Log for v1.2

Every decision made while building the backend that the v1.1 documents do not state, or that goes beyond them.
When v1.2 is prepared, work through this file top to bottom and fold each entry into the document named in
"Docs to update". Related file: `V1_2_AMENDMENTS.md` (corrections found by Backend B).

**How to use it.** Whoever makes a decision adds a row in the same PR, or the next one. One row per decision.
Keep it short: what was decided, why, and where the docs must change.

**Status values.**
- `Implemented`: built and merged or open as a PR, no owner sign-off needed beyond review.
- `Needs owner`: the product owner must confirm or change it before v1.2 is final.
- `Open`: not decided, a planning default is in use.

Decided by Backend A unless stated. Dates are 2026.

## Profiles (Slice B)

| ID | GH | Decision | Why | Docs to update | Status |
|----|----|----------|-----|----------------|--------|
| D-001 | 022 | A worker profile's `attributes` shape per type. Client: `client_kind` (INDIVIDUAL or COMPANY), `company_name` (required for COMPANY), `industry`, `website`. Creator: `years_of_experience`, `availability`, `languages`, `portfolio_links` (max 5). Artisan: `years_of_experience`, `availability`, `service_areas` (state and optional city, max 20), `certifications`. Unknown keys are dropped. Identity numbers and bank details are never stored in `attributes`. | DB design 3.6.1 names the JSON column but not its keys. | DB design 3.6.1 | Implemented |
| D-002 | 022 | A worker picks at most 5 categories, one marked primary (first one if none is named). Clients have no categories. Categories must be active. | Keeps browse and search relevant. | DB design (profile_categories), Blueprint 6.5 | Needs owner |
| D-003 | 022 | One profile per type per user. `profile_type` and `worker_type` never change after creation. | BR-01 and the unique key. | Blueprint 6.4 | Implemented |
| D-004 | 022 | Edit rules by status: INCOMPLETE, REJECTED and ACTIVE are editable; PENDING_REVIEW is locked (409 INVALID_STATE_TRANSITION); SUSPENDED and DELETED return 403 PROFILE_NOT_ACTIVE. Editing an ACTIVE profile does not send it back to review. | Avoids freezing a live worker. Risk: a worker could change the bio after approval. | Blueprint 6.5 lifecycle | Needs owner |
| D-005 | 022 | Draft profile completeness (needed to submit): display name, bio, state, city, and at least one category for workers. Reported to the owner as `completeness.ready` and `missing`. | The docs say "complete" without defining it. | Blueprint 6.5 | Needs owner |
| D-006 | 023 | A client profile becomes ACTIVE directly on submit (no staff review). A worker profile goes to PENDING_REVIEW. Both need a verified email (BR-02) and a complete profile. | OI-04 says clients are not reviewed. | Blueprint 6.5 | Implemented |
| D-007 | 023 | Staff transitions: approve and reject only from PENDING_REVIEW; suspend only from ACTIVE; reinstate only from SUSPENDED. Reject and suspend need a reason (3 to 500 chars) the owner can read; suspend takes an optional end date. A rejected profile can be edited and resubmitted. Each action is audited and fires `ProfileStatusChanged`. | Closes the state machine. | Blueprint 6.5 | Implemented |
| D-008 | 023 | Permissions: `profiles.review` for the queue, approve and reject; `profiles.suspend` for suspend and reinstate. Verification Officer holds the first, Moderator the second. | BR-41, least privilege. | Blueprint staff permission table | Implemented |
| D-009 | 024 | Public worker browse: `GET /workers` and `GET /workers/{id}`, no sign-in, ACTIVE workers only (anything else is 404). Filters: category_id, worker_type, state, city, q (name and headline). Page-based pagination, `per_page` max 50, newest activated first. The projection is built field by field: no address, status reason or owner id. | Safe by construction (BR-42). | Blueprint endpoint list | Implemented |

## Verification and KYC (Slice C)

| ID | GH | Decision | Why | Docs to update | Status |
|----|----|----------|-----|----------------|--------|
| D-010 | 026 | Workers can submit NIN, BVN, CAC or ID_DOCUMENT. NIN and BVN need an 11-digit identifier plus first and last name; CAC needs a registration number and business name; ID_DOCUMENT needs a file and no identifier. Clients are not verified. | Gives staff something to compare against the document. | Blueprint 6.6 | Needs owner |
| D-011 | 026 | Only an HMAC-SHA256 of the normalised identifier and its last four characters are stored. The key is `KYC_HMAC_KEY`, falling back to the app key. Never rotate it casually: a new key breaks duplicate detection. | BR-42. | Blueprint config table, DB design 3.8 | Implemented |
| D-012 | 026 | Typed names are stored encrypted (`submitted_data`). Responses to the worker show status, last four and rejection reason only. The audit log holds the type only, never names or numbers. | BR-42. | DB design 3.8 | Implemented |
| D-013 | 026 | KYC documents upload only through the submission endpoint. Media owner types `kyc_verification` (nobody manages directly; owner and `verifications.review` staff can view) and `profile` (owner only) are registered at boot. | Keeps documents private. | Blueprint 6.7 (Media) | Implemented |
| D-014 | 026 | At most one open (PENDING or IN_REVIEW) attempt per profile and type, and none while a current VERIFIED one exists (409). A rejected or expired attempt can be resubmitted. | Prevents queue spam. | Blueprint 6.6 | Implemented |
| D-015 | 026 | With the manual driver (default) an attempt goes straight to IN_REVIEW. With a provider driver it starts PENDING and `VerificationSubmitted` fires for the async check (GH-027). | OI-04 vendor is still open. | Blueprint 6.6 | Implemented |
| D-016 | 028 | A worker profile can be approved only if it has a current VERIFIED BVN or NIN and a VERIFIED ID_DOCUMENT. Controlled by `KYC_REQUIRED_FOR_WORKER` (default true). Otherwise 409 VERIFICATION_REQUIRED. | OI-04 states the two-part requirement. | Blueprint config table, 6.5 | Implemented |
| D-017 | 028 | The "one VERIFIED identifier per profile" rule is checked when staff approve, not at submission, so a person is never told that a number is already in use. Conflict returns 409 IDENTIFIER_ALREADY_VERIFIED. | Avoids an identity-lookup oracle. | DB design 3.8 | Implemented |
| D-018 | 028 | Staff reviewers see the names the worker typed and the last four characters, never the full identifier. Permission `verifications.review`. | Reviewers need to compare names with the document. | Blueprint staff permissions | Implemented |

## Jobs (Slice D)

| ID | GH | Decision | Why | Docs to update | Status |
|----|----|----------|-----|----------------|--------|
| D-019 | 030 | A draft needs a client profile that is not suspended or deleted. Publishing needs an ACTIVE client profile (BR-10) and a verified email (BR-02). | BR-10, BR-02. | Blueprint 6.8 | Implemented |
| D-020 | 030 | Cancel is allowed from DRAFT or OPEN; close only from OPEN. | The lifecycle table lists OPEN only; drafts need an exit. | Blueprint 6.8 lifecycle | Implemented |
| D-021 | 030 | Budget rules: FIXED has no maximum; RANGE needs a maximum not below the minimum; amounts are 1 to 10,000,000,000 kobo (NGN 100M cap); ONSITE and HYBRID need a state; the completion date must be in the future. | Cross-field rules the docs imply. | Blueprint 6.8 | Needs owner |
| D-022 | 030 | While OPEN, `category_id` and `application_mode` are fixed (BR-16). Once a job has received any proposal, budget and screening questions are frozen (BR-17). Title, description, location and date stay editable. | BR-16, BR-17. | Blueprint 6.8 | Implemented |
| D-023 | 030 | `GET /jobs/{id}` is public for OPEN jobs; the owner sees their job in any status; everyone else gets 404. | Avoids leaking drafts. | Blueprint endpoint list | Implemented |
| D-024 | 030 | `JOB_PREMODERATION_ENABLED` is not implemented (off at launch, OI-10). Publishing goes straight to OPEN. | Scope. | Blueprint 6.8 | Open |
| D-025 | 030 | Screening questions: at most `MAX_SCREENING_QUESTIONS` (5), unique ids, each with text (max 300) and `required`. | BR-17. | Blueprint 6.8 | Implemented |

## Proposals (Slice E)

| ID | GH | Decision | Why | Docs to update | Status |
|----|----|----------|-----|----------------|--------|
| D-026 | 034 | `proposals_count` means proposals received. It rises on first submission only; withdrawing does not lower it and resubmitting does not raise it again. | Keeps the BR-17 lock from being undone by withdrawing. | DB design (job_posts), Blueprint 6.9 | Implemented |
| D-027 | 034 | A withdrawn proposal is resubmitted by editing it (PATCH). There is no separate resubmit endpoint. The job must still be OPEN and the worker still eligible. | BR-12 says "edited and resubmitted". | Blueprint endpoint list | Implemented |
| D-028 | 034 | Added `GET /proposals/mine` and `GET /proposals/{id}` for the worker. | The worker needs to see their own. | Blueprint endpoint list | Implemented |
| D-029 | 034 | Proposal limits: cover letter 20 to 3000 characters; amount 1 to 10,000,000,000 kobo; delivery days 1 to 730. | BR-15 says "the job's configured limits" but no such limits are defined. | Blueprint BR-15, BR-19 | Needs owner |
| D-030 | 034 | BR-15 is not checked against the job's budget: a bid can be below or above it. Ask the product owner whether bids must stay inside the budget range. | Undefined in the docs. | Blueprint BR-15 | Open |

## Cross-cutting

| ID | GH | Decision | Why | Docs to update | Status |
|----|----|----------|-----|----------------|--------|
| D-031 | all | New error codes: `EMAIL_NOT_VERIFIED` (403), `PROFILE_NOT_ACTIVE` (403), `VERIFICATION_REQUIRED` (409), `IDENTIFIER_ALREADY_VERIFIED` (409). `METHOD_NOT_ALLOWED` is also in use and missing from the catalogue. | Needed by the rules above. | Blueprint error catalogue, frontend docs | Implemented |
| D-032 | all | Modules talk through read-only interfaces: `UserDirectoryInterface` (Identity), `ProfileDirectoryInterface` (Profiles), `JobDirectoryInterface` (Jobs), `VerificationStatusInterface` (Verification). They return small data objects, never models. | Module boundary rule. | Blueprint module map (cross-module interfaces table) | Implemented |
| D-033 | 005 | Backend B's amendments A-01 (idempotency error codes) and A-04 (Media defaults) are accepted as built. A-03 (attachment limits) needs the product owner. A-02 and A-05 are documentation fixes. | See `V1_2_AMENDMENTS.md`. | per that file | Implemented |
| D-034 | all | Money is integer kobo everywhere; the API returns `*_kobo` fields and a `currency` of NGN. | Blueprint money rule. | none | Implemented |

## Added 23 Nov

| ID | GH | Decision | Why | Docs to update | Status |
|----|----|----------|-----|----------------|--------|
| D-035 | 031 | `GET /jobs` is public and lists OPEN, unexpired jobs. Pagination is page-based (`page`, `per_page` max 50), the same as worker browse, not cursor-based. No response caching in the MVP; add it if the list gets slow. `mine=true` (sign-in required) lists the caller's own jobs in every status, with an optional `status` filter. | Simple and consistent. A cursor can be added later without breaking callers. | Blueprint endpoint list, 6.8 | Needs owner |
| D-036 | 031 | Filters: category (a parent also matches its active children), work_mode, application_mode, state, city, `min_budget_kobo` and `max_budget_kobo` (match any job whose budget range overlaps), keyword `q`. Keyword search uses the MySQL FULLTEXT index for terms of 3 or more characters, and LIKE for shorter terms. Sorts: `newest` (default), `budget_high`, `budget_low` (by the budget minimum). List rows carry a 300-character summary, not the full description. | Matches the indexes in the DB design. | Blueprint 6.8 | Implemented |
| D-037 | 073 | Screening answers must cover every required question on the job and may answer only the job's own questions. Blank answers are rejected, not dropped. Stored in the job's question order. | BR-17. | Blueprint 6.9 | Implemented |
| D-038 | 073 | A proposal can carry `available_from` (not in the past) and up to 5 `portfolio_media_ids`. Each sample must be a PORTFOLIO file owned by the worker's own profile. | OI-16 sets 5 portfolio samples. | Blueprint 6.9, DB design (proposals) | Implemented |
| D-039 | all | The audit redactor blanks any key whose name contains `account_number`. Audit entries use `last4` instead of `account_number_last4`. | Found when main went red on the bank-account audit test. | Engineering conventions (audit values) | Implemented |

## Added 23 Nov (client side of proposals)

| ID | GH | Decision | Why | Docs to update | Status |
|----|----|----------|-----|----------------|--------|
| D-040 | 035 | `GET /jobs/{id}/proposals` lists proposals on the caller's own job (filter by status, sort by date or amount, page-based). Withdrawn proposals are hidden from the client. `GET /proposals/{id}` can be read by the worker who sent it or by the client who owns the job; everyone else gets 404. | Clients should not see offers workers took back. | Blueprint endpoint list, 6.9 | Implemented |
| D-041 | 035 | Rejecting a proposal takes no reason. The `proposals` table has no reason column. Add one in v1.2 if the product owner wants workers to see why. | Schema has no field for it. | DB design (proposals), Blueprint 6.9 | Needs owner |
| D-042 | 035 | When the client closes or cancels a job, proposals still SUBMITTED become EXPIRED with `decided_at` set. Rejected, accepted and withdrawn ones are untouched. | Blueprint 6.9 says proposals expire on closure. | Blueprint 6.9 | Implemented |

## Added 23 Nov (acceptance)

| ID | GH | Decision | Why | Docs to update | Status |
|----|----|----------|-----|----------------|--------|
| D-043 | 075 | `POST /proposals/{id}/accept` runs in one transaction: the proposal becomes ACCEPTED, every other SUBMITTED proposal on the job becomes REJECTED, the job moves OPEN to IN_PROGRESS (atomic, so two accepts cannot both win) and `ProposalAccepted` fires. The job must be OPEN and unexpired, and the worker profile must still be ACTIVE. | BR-14. | Blueprint 6.9 | Implemented |
| D-044 | 075 | Contract creation is a synchronous listener on `ProposalAccepted`, owned by the Contracts module (GH-046). If the listener throws, the whole acceptance rolls back. Until GH-046 exists, accepting leaves the job IN_PROGRESS with no contract. | Keeps Proposals free of a Contracts dependency while staying atomic. | Blueprint 6.9, 6.10 | Implemented |
| D-045 | 075 | Amount rules (BR-19): a priced proposal takes no `agreed_amount_kobo` (422 if sent) and its price becomes the contract amount. An unpriced application must carry `agreed_amount_kobo`, a positive whole number of kobo up to 10,000,000,000. The proposal row is never changed. The event carries `amountKobo` and `amountWasAgreed`. | BR-19. "Within the job's limits" is still undefined (see D-030). | Blueprint BR-19 | Needs owner |

## Added 24 Nov (job expiry and removal)

| ID | GH | Decision | Why | Docs to update | Status |
|----|----|----------|-----|----------------|--------|
| D-046 | 032 | `php artisan jobs:expire` runs hourly (one server, no overlap). It moves OPEN jobs past `expires_at` to EXPIRED, sets `closed_at`, and expires proposals still waiting. It is safe to run repeatedly. Expired jobs disappear from discovery at once, even before the command runs, because discovery also checks `expires_at`. | Blueprint 6.8. | Blueprint 6.8, scheduler table | Implemented |
| D-047 | 032 | `POST /admin/jobs/{id}/remove` (permission `jobs.moderate`, held by the Moderator role) needs a reason code (SPAM, PROHIBITED_CONTENT, SCAM, DUPLICATE, OTHER) and a written reason. Only OPEN jobs can be removed; a job in progress has a contract and goes through disputes. The job becomes REMOVED, waiting proposals expire, a moderation event (REMOVE) and an audit entry are written. | BR-40. | Blueprint 6.8, staff permissions | Needs owner |
| D-048 | 032 | The owner of a removed job sees `status: REMOVED` and the written reason (`removal_reason`). Nobody else can see the job. | The client needs to know why. | Blueprint 6.8 | Implemented |
| D-049 | 032 | A new `ModerationServiceInterface` in Administration records moderation events for any subject. The `JobClosed` event now covers closed, cancelled, expired and removed jobs (its `status` says which). | Modules must not write each other's tables. | Blueprint module map | Implemented |
| D-050 | 055 | `GET /admin/jobs` (permission `jobs.moderate`) is the staff job queue. It defaults to OPEN, newest published first, and filters by `status`, `category_id`, `client_profile_id` and a text search `q`. It is paged (`page`, `per_page` up to 50) and shows the client name, proposal count and the removal reason. | Blueprint 9 lists the endpoint; the filters are our choice. | Blueprint 9 admin table | Implemented |
| D-051 | 055 | Staff never see DRAFT jobs. Asking for `status=DRAFT` returns 422. | A draft is private to its owner until published. | Blueprint 6.8 | Needs owner |

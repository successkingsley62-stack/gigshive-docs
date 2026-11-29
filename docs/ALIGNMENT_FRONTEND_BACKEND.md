# Frontend and Backend Alignment (November 2026)

> **Status (14 Nov 2026): applied.** Every change listed below is now in the backend documents (Blueprint §3.5 BR-19, §6.13, §9.8, §9.9; Database Design; MVP Plan tasks GH-075 to GH-078) and the frontend documents (Data and State Appendix C.2 shows each request as accepted). Both sets are v1.1 and agree.

Frontend docs: v1.1 (`docs/frontend`). Backend docs: v1.1 (`docs/backend`).

## What was contradictory

The agreed rule is that a job applicant is a **user profile on the same login**, not a separate login or profile.

- The frontend lead's "Careers" proposal did this with a new CANDIDATE profile, organizations and vacancies (Indeed style).
- Backend v1.1 does it differently and more simply: a **job application is a proposal on a job in APPLICATION mode**. The applicant uses their existing worker profile. There is no CANDIDATE profile, organization or vacancy.

**Resolution:** Backend v1.1 stands and is the single model. The Careers proposal is retired. The frontend docs v1.1 follow the backend. Employer vacancies and candidate profiles are recorded as Later. Nothing for them needs adding to the backend docs.

## What the backend docs still need (so both sides match)

### Backend Blueprint §9.9 (endpoints to add)

| Method and path | Purpose | Auth |
|---|---|---|
| GET /jobs (own-jobs filter, for example mine=true) | Owner's job list | Client |
| GET /proposals (mine=true) | Worker's own proposals and applications | Worker |
| GET /profiles/{id} | Owner projection: address, status_reason, suspended_until | Owner |
| GET /profiles/{id}/verifications | Own verification list: status and last four characters only | Owner |
| GET /banks; POST /bank-accounts/resolve | Bank list and account-name resolution before save | Worker |
| POST /proposals/{id}/accept (body: agreed_amount_kobo) | Required when the proposal has no amount (OI-15); returns the contract | Client |
| GET /media/{id}/signed-url | Short-lived URL for private files | Party |
| GET /config/public | Upload limits, screening and attachment limits, review window, revision limit | Public |
| POST /auth/verify-phone; POST /auth/resend-otp | Phone verification | User |
| GET /admin/dashboard; /admin/webhooks/failed; /admin/reconciliation; /admin/staff | Console endpoints missing from §9.9 | Staff |

Also: `/me` returns abilities, staff permissions and profile summaries with status; profile create and edit accept categories (one primary); the funding response returns payment id, authorization URL and the allowed gateway hosts.

### Backend Blueprint §9.7 (error codes to add)

SCREENING_ANSWER_REQUIRED (422), QUESTIONS_LOCKED (409), ATTACHMENT_LIMIT_EXCEEDED (422), AGREED_AMOUNT_REQUIRED (422).

### Backend Blueprint §3.3 and §16.3 / Database Design §7 (open items to close)

| Item | Decision used by the frontend |
|---|---|
| OI-05 | One user may hold a client and a worker profile. |
| OI-15 | The client enters the agreed price when accepting an unpriced application. It becomes the contract amount; the proposal is unchanged. |
| OI-16 | Up to 5 screening questions; answers up to 2,000 characters; up to 5 files of 10 MB (PDF, DOC, DOCX, PNG, JPG, WebP); up to 5 portfolio samples. No SHORTLISTED status in the MVP. |
| OI-04 | Workers: BVN or NIN plus an ID document. Clients: no KYC and no review; ACTIVE once the email is verified. |
| OI-09 | Bearer tokens on the API. The web apps hold them server-side behind a session cookie. |
| OI-10 | Pre-publication job moderation off at launch (configuration switch). |
| OI-01, 02, 03, 06 | Planning values in Frontend Blueprint §16.4 (fees, review window, revisions, refunds, payout approval). Product owner confirms. |

### Backend MVP Plan (new task rows, Slice E / Slice B)

- GH-075: accept with agreed_amount_kobo for unpriced applications.
- GH-076: public configuration endpoint.
- GH-077: bank list and account-name resolution endpoint.
- GH-078: signed-URL endpoint for private media.

### Database Design

- Contract amount source for an unpriced application: the agreed amount supplied at acceptance (no change to `proposals.amount_kobo`).

The full request list with reasons is in `docs/frontend/GigsHive_Frontend_Data_and_State_Design_v1_1.md`, Appendix C.2.

## Job list paging (found building FE-029, 29 November 2026)

- `GET /jobs` pages by number: `meta` is `{total, page, per_page}`. The plan's "cursor list" wording and the early fixtures (`meta.next_cursor`) were wrong for jobs; the frontend fixtures are now corrected. The workers fixtures still carry `next_cursor` and `GET /workers` takes no paging at all, so check that endpoint before building worker discovery.
- The OpenAPI declares no query parameters for `GET /jobs`. The real ones are in D-143 (`docs/backend/V1_2_BACKEND_DECISIONS.md`). Backend action: declare them in the spec so the frontend can stop reading controller code.

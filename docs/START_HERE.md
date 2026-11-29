# Start here

Both teams build the same slices (0, A to K for launch, L to R later). The backend slice letter matches the frontend slice letter, so a pair of engineers can agree on one slice at a time.

## Backend team

Read in this order:

1. `docs/ARCHITECTURE_DECISIONS.md` (D1 to D25). The decisions already made. Do not reopen them.
2. `docs/backend/GigsHive_Backend_Engineering_Blueprint_v1_1.md`. Modules, API, rules (BR-nn), operations. This is the source of truth.
3. `docs/backend/GigsHive_DB_Design_Documentation_v1_1.md`. Tables, enums, constraints. Money is integer kobo.
4. `docs/backend/GigsHive_MVP_Scope_Implementation_Plan_v1_1.md`. Slices, order, acceptance criteria, tickets (GH-nnn).
5. `docs/ALIGNMENT_FRONTEND_BACKEND.md`, section "What the backend docs still need". Close these items first, because the frontend is already built around them.

First actions:

- Slice 0 and A: repo, CI, Sanctum auth, OpenAPI generation. Publish the OpenAPI file early. The frontend generates its API client and mocks from it.
- Add the items from the alignment document to the Blueprint before Slice B. Examples: own verification list, proposal files, agreed price on accept (OI-15), public workers list (needed only for Browse workers, P1).
- Return errors as stable codes (NOT_FOUND, VALIDATION_FAILED and so on). The frontend never shows server text to users in production, so codes are the contract.
- For each slice, tell the frontend which endpoints and example responses are ready, using the same slice letter.

## Frontend team

Read in this order:

1. `docs/ARCHITECTURE_DECISIONS.md`.
2. `docs/frontend/GigsHive_Frontend_Engineering_Blueprint_v1_1.md`. Session, API client, errors. Its stack and folder sections describe the original Next.js plan; the Laravel decision (D16 to D19) replaces them, and `docs/frontend/LARAVEL_ADDENDUM.md` maps the tickets. Its rules (money, security, error display, states) still apply.
3. `docs/frontend/GigsHive_Frontend_Data_and_State_Design_v1_1.md`. Types, routes (section 6), state, money helpers.
4. `docs/frontend/GigsHive_Frontend_MVP_Scope_Implementation_Plan_v1_1.md`. Slices and tickets (FE-nnn).
5. `brand/README.md` for tokens, logo, icons and images. `design/public-site/README.md` and `design/public-site/PAGES_AND_ERRORS.md` for every page and the error rule. Open the design canvas for the live boards.

First actions:

- Slice 0: Laravel app, CI, Tailwind tokens from `brand/`, shared components (header, footer, sidebar, top bar), API client typed against the OpenAPI file, and fixtures so work does not wait for the backend.
- Build the public pages and the system pages (404, 403, 500, 503) first so the site can launch early. Then Slice A (auth), B (profiles), and continue in order.
- Production error rule: never show server messages, codes or stack traces. Show app copy, plus a short reference for 5xx.
- Sample content in the design is only sample. Fee rates, support email and legal text come from the API or the company.

## Working together

- One slice at a time: the backend lead and the frontend lead agree the endpoints, example responses and error codes at the start of the slice.
- If the two documents disagree, the backend Blueprint wins for data and rules, and the frontend documents win for screens. Record the fix in `docs/ALIGNMENT_FRONTEND_BACKEND.md`.
- Questions about scope go to the engineering lead. Do not change a decision in `ARCHITECTURE_DECISIONS.md` without him.

# Frontend v1.1: Laravel addendum

**Status:** Proposed in the same pull request as the amended D16 to D19 in `docs/ARCHITECTURE_DECISIONS.md`. The frontend repository records the decision as ADR 0001.

The v1.1 frontend documents were written for two Next.js apps. The stack is now one Laravel application with two surfaces (D16). **The rules in those documents do not change**: money in integer kobo, no restricted data in the browser, production error rule, states for every screen, slice order, acceptance against the backend on staging. This page says how the ticket wording maps onto the Laravel app. Where a row is marked *proposed*, the source documents do not settle it and the engineering lead should confirm it.

## Stack terms

| v1.1 wording | Laravel app |
|---|---|
| `apps/web`, `apps/admin` | One app, `APP_SURFACE=web` or `admin`; routes in `routes/web.php` and `routes/admin.php` |
| `packages/api-client` | `app/Support/Api/ApiClient.php` plus `app/Features/*/Api` |
| `packages/shared` (money, dates, ids) | `app/Support/Money`, `Dates`, `Api` |
| `packages/ui` | `resources/views/components/ui` |
| `packages/brand` | `resources/brand` and `public/brand`, synced from `brand/` |
| Session proxy, cookie sealing | Laravel session and CSRF; token held in `ApiSession` |
| MSW handlers, fixture factories | `tests/Fixtures/api` and `tests/Support/ApiFake.php` |
| ISR and cached fetches | `PublicCache` |
| Import-boundary lint | Pest `arch()` tests in `tests/Architecture` |
| Zod and React Hook Form | Laravel Form Requests and Livewire forms |
| TanStack Query | Livewire component state and server-side fetches |

## Slice 0 tickets

| Ticket | Laravel reading |
|---|---|
| FE-001 | Repository, `.editorconfig`, Pint, PR template. No workspaces |
| FE-002 | Laravel skeleton, both surface shells, environment config, service providers |
| FE-003 | CI: `composer install`, Pint, Larastan, Pest, `composer audit`, `npm audit`, build, secret scan, asset budgets |
| FE-004 | `ApiClient` (envelope, errors, request id, `Idempotency-Key`), `Features/*/Api` classes, `spec/` mirror of the backend OpenAPI file with a drift check in `tests/Contract` |
| FE-005 | `ApiFake` and typed fixtures in `tests/Fixtures/api` |
| FE-006 | Tailwind preset and tokens from `brand/`, Blade components |
| FE-007 | `Kobo` value object, dates in Africa/Lagos, id handling, idempotency-key helper, status-map framework |
| FE-008 | `ApiSession`, `RequireApiSession`, `EnforceSessionLifetime`, per-surface cookie settings |
| FE-009 | Error views and standard states from `lang/en/errors.php`, with `ErrorReference` on 5xx |
| FE-010 | `tests/Architecture` using Pest `arch()` |
| FE-011 | Request id surfacing, log scrubber, error tracker hook (*proposed*: tracker choice) |
| FE-012 | Pest unit and feature tests; browser and accessibility checks in `tests/Browser` (*proposed*: tool choice) |

Tickets from FE-013 onward keep their scope and acceptance criteria. Only the implementation changes.

## Open points for the engineering lead

1. The tool for browser and accessibility checks (FE-012).
2. The error tracker and its scrubbing filter (FE-011, D20).
3. Whether the asset budgets in D21 stay as written. They are measured on built assets and do not depend on the framework.

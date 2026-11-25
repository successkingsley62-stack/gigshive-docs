# Operations runbook (GH-063)

For whoever runs GigsHive in staging or production. Production readiness work (backups, alerts, secrets, deployment rehearsal) is GH-064; this page records how the system behaves so that work and day-to-day support have one reference. Where a step needs a decision that is not made yet, it says so.

## 1. What runs

| Process | Command | Notes |
|---|---|---|
| Web | PHP-FPM behind nginx | `GET /health` (alive), `GET /ready` (database and Redis checked; 503 if one fails) and `/up` sit at the root; `GET /api/v1/ping` proves routing and the response envelope. |
| Queue worker | `php artisan queue:work --queue=payments,notifications,default --tries=3 --sleep=1` | Queues: `payments` (webhook processing, high priority), `notifications` (emails), `default`. Run at least one worker; restart workers on every deploy (`php artisan queue:restart`). |
| Scheduler | `php artisan schedule:work` (or a one-minute cron running `schedule:run`) | Required. Without it escrow never auto-releases and payouts never send. Run exactly one scheduler; every task also uses `onOneServer` and `withoutOverlapping`. |
| Database | MySQL 8 | All money state lives here. Back it up (section 6). |
| Cache / locks | Redis in production (database store in development) | Used for the config cache, rate limits and scheduler locks. |

## 2. Scheduled tasks

| Task | Frequency | What it does | If it stops |
|---|---|---|---|
| `payouts:process` | every minute | Sends approved payouts to the bank and settles results (also repairs payouts whose result was missed). | Withdrawals sit in REQUESTED/PROCESSING. |
| `contracts:auto-release` | every 10 minutes | Releases escrow for delivered contracts whose review deadline has passed. | Workers are not paid when clients stay silent. |
| `payments:expire-abandoned` | every 10 minutes | Marks payments the client never completed as ABANDONED after one last check with the gateway. | Pending payments pile up; contracts stay unfunded. |
| `payments:reconcile-pending` | every 15 minutes | Asks the gateway about pending payments whose webhook never arrived. | A lost webhook leaves a paid contract unfunded. |
| `jobs:expire` | hourly | Expires open jobs past their lifetime, and their waiting proposals. | Old jobs stay listed. |
| `model:prune` (idempotency keys) | daily | Removes expired idempotency records. | Table grows; no functional impact. |
| `model:prune` (media) | daily | Deletes files soft-deleted longer than `MEDIA_RETENTION_DAYS` (7). | Storage grows. |

Every command can be run by hand (`php artisan <name>`), and is safe to repeat.

## 3. Configuration

**Environment (secrets and wiring).** Set in the host's secret store, never in git.

| Variable | Purpose |
|---|---|
| `APP_ENV=production`, `APP_DEBUG=false`, `APP_KEY`, `APP_URL` | Basics. `APP_DEBUG` must be false. |
| `DB_*`, `REDIS_*`, `QUEUE_CONNECTION`, `CACHE_STORE` | Use MySQL and Redis in production (queue and cache on Redis, or the database queue if Redis is not available). |
| `PAYMENTS_COLLECTION_DRIVER`, `PAYMENTS_PAYOUT_DRIVER` | `fake` in development and tests; `paystack` in staging and production. |
| `PAYSTACK_SECRET_KEY` | Paystack secret key (test key in staging, live key in production). Also verifies webhook signatures. |
| `BANK_ACCOUNT_HASH_KEY`, `KYC_HMAC_KEY` | Keys for hashing bank-account and identity numbers. Losing or changing them breaks duplicate detection; generate once and back up securely. |
| `KYC_DRIVER` | `manual` (staff review) in the MVP. |
| `SMS_DRIVER`, `MAIL_*` | Email and SMS delivery. `log` drivers send nothing. Decision needed: which providers (see section 8). |
| `MEDIA_PRIVATE_DISK`, `MEDIA_PUBLIC_DISK`, `AWS_*` | File storage. Use an object store in production. |
| `API_DOCS_ENABLED` | Off by default in production. |
| `IDENTITY_*`, `PAYMENTS_*`, `WALLET_*`, `MEDIA_*` | Tuning (token lifetimes, rate limits, grace periods). Defaults are sensible. |

**Platform settings (business rules).** Changed live by staff with `config.manage` through `PATCH /admin/config/{key}`; each change is audited and takes effect within a minute. Key values and defaults: worker fee 10%, client fee 0%, review window 7 days, revision limit 2, payment abandon after 30 minutes, job expiry 30 days, minimum payout ₦1,000, auto-approve payouts up to ₦500,000, dual approval off (`PAYOUT_DUAL_APPROVAL_MIN_KOBO`), verification required for workers. Money values are in kobo.

## 4. Deploying

1. Merge only when the PR checks are green (`gh pr checks <n>`). CI runs code style, static analysis, the full test suite and a dependency audit.
2. Put the app in maintenance mode only if the release has a long migration (`php artisan down`).
3. Deploy the new release, then run `php artisan migrate --force`. Migrations are written to be additive; a release that drops or renames a column needs a two-step deploy.
4. `php artisan config:cache && php artisan route:cache && php artisan event:cache`, then `php artisan queue:restart`.
5. Check `/ready`, `GET /api/v1/ping`, and `GET /admin/reconciliation` as a Finance or Super Admin user (`healthy: true`).
6. Watch logs and the failed-webhook count for 15 minutes.

**Roll back.** Redeploy the previous release and run `queue:restart`. Do not roll back migrations that added columns; the old code ignores them. If a release changed money behaviour, stop the scheduler first (section 5) so no payout or release runs mid-rollback.

**Seeding a new environment** (once): `php artisan migrate --force`, then run the seeders for roles and permissions (`IdentitySeeder`), platform settings (`PlatformConfigSeeder`) and the platform wallet (`PlatformWalletSeeder`). Create the first Super Admin staff account with the staff tooling; there is no public sign-up for staff.

## 5. Incidents: what to do

**Stop the money, fast.** Stop the scheduler (or stop only `payouts:process` and `contracts:auto-release`). Nothing sends to a bank and nothing auto-releases while stopped; users can still browse and fund. Queued webhook processing continues, which is safe because it only records what Paystack already did.

| Symptom | Likely cause | Action |
|---|---|---|
| Client paid but the contract is still PENDING_FUNDING | Webhook lost or queue stopped. | Check the queue worker. `php artisan payments:reconcile-pending` fixes it from the gateway. Do not edit rows by hand. |
| Failed webhook events (`GET /admin/webhook-events?status=FAILED`, dashboard `failed_webhooks`) | Processing error. | Read the event's error message and the log. Fix the cause, then the next reconcile run or a redelivery from the Paystack dashboard settles it. Events are recorded before processing, so none are lost. |
| Payout stuck PROCESSING for over 24 hours | Missed transfer result. | `php artisan payouts:process` re-checks with the gateway. If the gateway says failed, the money returns to the wallet once. If the gateway says paid, it settles. Never retry a transfer manually in Paystack without checking our status first, or it can be paid twice. |
| Reconciliation shows a wallet that differs from its ledger | Bug or manual database change. | Stop the money (above). Do not correct the balance directly. Escalate with the wallet id and the ledger entries; corrections are posted as ledger adjustments. |
| Escrow hold over-released, or a funded contract without a hold | Bug. | Stop the money, escalate with the ids from the report. |
| Paystack outage | Provider down. | Funding and payouts answer `PROVIDER_UNAVAILABLE` and change nothing; payouts stay queued and retry. No action beyond a status notice to users. |
| A user says money is missing | Escrow, fees or an in-flight payout. | Look up the contract in `GET /admin/contracts` (escrow state), the payment in `/admin/payments`, refunds in `/admin/refunds`, payouts in `/admin/payouts`. Every money movement has a ledger entry. |

**Payout approval queue.** Finance reviews `GET /admin/payouts?awaiting_approval=1` daily. Unapproved payouts are never sent. A rejection returns the full amount to the worker.

**Audit trail.** Staff actions (approvals, config changes, suspensions, removals) are in `GET /admin/audit-logs`; filter by action, subject or actor.

## 6. Backups and recovery (to be finished in GH-064)

- The database is the system of record. Take daily full backups and keep point-in-time recovery if the host offers it; test a restore before launch.
- Uploaded files are in the object store; enable versioning there.
- After any restore, run `GET /admin/reconciliation` and `payments:reconcile-pending` before turning the scheduler back on.
- Decision needed: retention period and who may restore.

## 7. Monitoring (alerts to wire in GH-064)

Alert on: any non-200 from `/ready`; queue backlog on `payments` for over 5 minutes; failed webhook events greater than 0; any `healthy: false` from the reconciliation report (call it every 15 minutes with a service staff account); payouts PROCESSING for over 24 hours; log lines at `critical` level (for example `payout.amount_mismatch`, `contracts.funded_but_not_pending`); elevated 5xx. Every response carries a `request_id`; logs carry the same id, so a user's screenshot of an error finds the log line.

## 8. Open decisions

- Email and SMS providers for production (`MAIL_*`, `SMS_DRIVER`).
- Object storage provider and bucket policy.
- Backup retention, restore ownership and the on-call contact (GH-064).
- Whether to turn on dual approval for large payouts and at what amount.
- Whether a dispute flow is in the MVP (none exists; see D-113).

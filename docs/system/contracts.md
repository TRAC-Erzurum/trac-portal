# Cross-repo contracts

Rules that the API and UI must both follow. A change to any of these is a cross-repo change: write the contract in the root issue first; the API and UI PRs then proceed in parallel (see [development-flow.md](../workflow/development-flow.md)).

## Routes and proxy

- The API prefixes **all** routes with `/api` (`app.setGlobalPrefix('api')`). Health check: `GET /api/health`.
- Uploaded files are served under `/uploads` by the API.
- In production, the UI container's nginx proxies `/api/` and `/uploads/` to the API service. Traefik only routes to the UI container.
- In local development, the UI dev server proxies `/api` to `http://127.0.0.1:8000`.
- The UI must call the API with relative `/api/...` paths. A hardcoded API host is only for local setups (see `docs/gelistirici.md`).

## Authentication and cookies

- Sessions are a JWT stored in an **httpOnly cookie** set by the API. Client code must not depend on reading the token from JavaScript.
- Cookie options (including `domain` when configured) are set by the API's auth controller. Changing cookie name, path, domain, `sameSite`, or `secure` affects both repos and must be coordinated.
- Google OAuth is supported. The callback URL is configured with `GOOGLE_CALLBACK_URL` (see [configuration.md](configuration.md)).
- Secrets used by auth (`JWT_SECRET`, `COOKIE_SECRET`, `SESSION_SECRET`) are server-side only.

## OIDC provider

- The API acts as an OpenID Connect provider. The issuer is `<origin>/api/oidc`, with origin from `PUBLIC_API_ORIGIN` (`https://${DOMAIN}` in production).
- The UI and API share the same `DOMAIN` origin behind Traefik; the consent page depends on this. Do not split them onto different origins without a plan.

## Roles

Roles are defined in the API (`src/auth/enums/role.enum.ts`) and mirrored in the UI (`src/lib/ui-helpers.ts`, route `meta.minRole`). There are two kinds:

- **GlobalRole** (portal-wide): `guest`, `super_admin`.
- **BranchRole** (per branch membership): `president`, `admin`, `member`, `volunteer`.

Rank, highest first: `super_admin` 60 > `president` 50 > `admin` 40 > `member` 30 > `volunteer` 20 > `guest` 10.

`@Roles(X)` in the API means minimum rank: a request passes if the user's effective role ranks at or above `X`. The UI route `meta.minRole` follows the same meaning.

The API decides access; the UI only hides or shows routes. A role change must update both repos. Adding a role is a cross-repo contract change that needs owner approval.

## Feedback

- `POST /api/feedback` (public, as before) saves the record first. Response: `{ success: true, id, issueUrl? }`. `id` is always present; `issueUrl` only when the GitHub issue was created on this request. A GitHub failure does not fail the request.
- Errors `error.feedbackGithubFailed` and `error.feedbackNotConfigured` are not returned by `POST /api/feedback`. The UI must not depend on them there.
- Admin routes (`SUPER_ADMIN` only; other roles get 403):
  - `GET /api/feedback?category=&githubStatus=&limit=&offset=` returns `{ data, total, limit, offset }`, newest first. `limit` defaults to 50, max 100.
  - `GET /api/feedback/:id` returns one record (404 `error.notFound`).
  - `POST /api/feedback/:id/forward` retries forwarding for one record. Errors: `error.feedbackAlreadySent`, `error.feedbackSecurityNotForwardable`, `error.feedbackNotConfigured` (503), `error.notFound`.
  - `POST /api/feedback/forward-pending` runs one batch now and returns `{ processed, sent, failed }`. 503 `error.feedbackNotConfigured` when the GitHub App variables are missing.
- Security reports are never forwarded to GitHub. They stay in the portal only.
- Issues created by the GitHub App contain a link to the portal record at `/admin/feedback/:id` (the UI route). The UI must keep this route and the `SUPER_ADMIN` guard on it.
- New error keys `error.feedbackAlreadySent` and `error.feedbackSecurityNotForwardable` need entries in both locales.

## Net plans (net schedulers)

- `GET /api/net-schedulers` accepts `status=active|inactive` (default `active`). `inactive` returns paused and ended plans. Any other value returns 400 `error.invalidData`.
- Every scheduler from `GET /api/net-schedulers` and `GET /api/net-schedulers/:id` has a computed `status`: `'active' | 'paused' | 'ended'`. It is not stored.
- `POST /api/net-schedulers/:id/end` (branch `member` or higher, same membership rule as update) sets `endDate` to yesterday (GMT+3) and returns the updated plan. Already ended plans return 400 `error.schedulerAlreadyEnded`.
- `PATCH /api/net-schedulers/:id` with `isActive: true` on an ended plan returns 400 `error.schedulerAlreadyEnded`.
- `DELETE /api/net-schedulers/:id` requires a `SUPER_ADMIN` or a member of the plan's branch. Non-members get 403 `error.notBranchMember`.
- New i18n key `error.schedulerAlreadyEnded` needs entries in both locales.

## Call signs

Source of truth for the rules: issue [TRAC-Erzurum/trac-portal#162](https://github.com/TRAC-Erzurum/trac-portal/issues/162). This section summarizes the contract both repos implement.

Terms: a **person operator** is an `operators` row with `userId` set; an **unlinked operator** has `userId = null`. A **period** is a row in `operator_call_signs` (`callSign`, `validFrom`, `validTo`; null means open). Dates are calendar days in `Europe/Istanbul`.

Core rules:
- A person has one person operator. `operators.callSign` is the current call sign; every past or current call sign is a period.
- A record's call sign (attendee, net manager, import) is bound by date: to the operator whose period covers the record's date, else to the unlinked operator with that call sign (created if missing). A person operator is never chosen without a covering period.
- Transition day: old and new call sign may share one day. Afterwards the old call sign is free.
- Periods of different operators for the same call sign never overlap.
- Net managers store the call sign used on the net date: `nets.operatorCallSign`. Counts and groupings use `operatorId`, never call sign text.
- Ownership checks use the operator → user link, never call sign text.
- Registration creates an unverified operator (`callSignVerified = false`) and a `registration` request. Certificate download as attendee owner and the OIDC `verified` claim need a verified operator.
- On registration reject, the user loses the call sign: the period is deleted, branch memberships are deleted, and the operator is unlinked (`userId = null`). The user has no operator until they enter a new call sign, which creates a new `registration` request.
- Approving a `renewal` or `historical` request transfers the unlinked operator's records in the range to the person operator (attendees, managed nets, and for renewals also schedulers, equipment and branch memberships), then deletes the unlinked operator if nothing references it.

Changed responses:
- Every net object gains `operatorCallSign: string`.
- Operator objects gain `callSignVerified: boolean`.
- `GET /api/operator/search` accepts `date=YYYY-MM-DD` (default today). An item may carry `matchedFormerCallSign?: string` (the "did you mean" item; the item's `callSign` is the current one).
- `GET /api/operator/:id/call-signs` (`VOLUNTEER` and above) returns `Period[]`: ended periods only (`validTo` not null), newest first.

Types:
- `Period = { callSign, validFrom: string|null, validTo: string|null }`.
- `CallSignRequest = { id, type: 'renewal'|'historical'|'registration', status: 'pending'|'approved'|'rejected'|'cancelled', callSign, validFrom, validTo, rejectionReason, createdAt, processedAt }`. For `renewal`, `validFrom = newValidFrom` and `validTo = oldValidTo`.
- `AdminCallSignRequest = CallSignRequest + { user: { id, fullName, email }, currentCallSign, recordCount, conflict: boolean, incomingDmrId: number|null }`.

User routes (cookie auth; `GET /me/call-signs` also works without a call sign):
- `GET /api/user/me/call-signs` → `{ periods: Period[], requests: CallSignRequest[] }`. `requests` holds the 10 most recent.
- `GET /api/user/me/call-sign-requests/preview?type=renewal|historical&callSign=&from=&to=` → `{ recordCount, firstDate, lastDate, conflict }`. `from` is required. `to` is omitted for open-ended ranges; `renewal` ignores `to` and is always open-ended. `firstDate` and `lastDate` ignore the range and are used to prefill dates.
- `POST /api/user/me/call-sign-requests` → `201` with the created `CallSignRequest`. All validation errors on this route are 400.
  - Renewal body: `{ type: 'renewal', callSign, oldValidTo, newValidFrom }`.
  - Historical body: `{ type: 'historical', callSign, validFrom, validTo }`.
- `DELETE /api/user/me/call-sign-requests/:id` → `200` with the cancelled request. It cancels a pending request. Only `renewal` and `historical` requests can be cancelled; any other request, including a `registration` request, returns `404 error.notFound`.

Approver routes (`PortalOrBranchLeaderGuard`; a request outside the caller's scope returns `404 error.notFound`):
- Scope (D9): `SUPER_ADMIN`, or an approved branch `ADMIN` or `PRESIDENT` of a branch where the requester's operator has a pending or approved membership. A request with no such branch is visible only to super admins.
- `GET /api/auth/admin/pending-requests` gains `callSignRequests: AdminCallSignRequest[]`. `GET /api/auth/admin/pending-requests/count` adds them to `total`.
- `POST /api/call-sign-requests/:id/approve` → `200` with the request. `409 error.callSignRequestConflict` when a conflict exists; `400 error.callSignRequestNotPending` when not pending.
- `POST /api/call-sign-requests/:id/reject` with `{ reason?: string }` → `200` with the request. `400 error.callSignRequestNotPending` when not pending.

Error keys (both locales in the UI):
- `error.callSignFutureDate`
- `error.callSignDateOrder`
- `error.callSignAlreadyOwned`
- `error.callSignRequestPending` (400)
- `error.callSignRequestConflict` (409)
- `error.callSignRequestNotPending` (400)
- `error.callSignPeriodOverlap`: a historical range overlaps the person's own periods
- `error.callSignPlainOnly`: the call sign is not a plain call sign (create, 400)
- `error.callSignUsedByBranch`: the call sign is a branch call sign (create, 400)

Implementation decisions (orchestrator, recorded during implementation):
- **(a)** Extra error key `error.callSignPeriodOverlap` (above). `error.callSignRequestPending` is 400.
- **(b)** Only `renewal` and `historical` requests can be cancelled. `DELETE` on a `registration` request returns 404.
- **(c)** D15 clarified: the DMR ID moves to the person only when the unlinked operator is deleted in the transfer.
- **(d)** D4 clarified: a registration period starts the day after the latest closed period of another operator for that call sign (null if there is none). On registration reject, a duplicate unlinked operator with the same call sign is merged into the rejected operator before it is unlinked.

## Çevrim station call sign, logbook and contests (#157)

Rules: the "Decisions" comment of root issue #157 is the source of truth. All times are UTC.

### Çevrim station call sign
- Nets and net schedulers carry `callSign: string | null` on every response. Create and update accept `branchCallSignId` (stores that call sign's text) or `callSign` (manual, stored upper-case, `branchCallSignId = null`).
- `400 error.netCallSignRequired`: create without either field, or starting a net whose `callSign` is null.
- `400 error.netCallSignLocked`: changing the call sign of a started net that already has one (resending the same value is allowed).

### Logbook (`/api/logbook`, logged-in operator, owner only)
- `GET /api/logbook`, `POST /api/logbook`, `PATCH /api/logbook/:id`, `DELETE /api/logbook/:id`, `POST /api/logbook/import` (ADIF, at most 1000 records).
- Entries are blind-matched (plain call signs, ±30 min, band, mode group). Confirmed and çevrim-verified entries are locked: `error.logbookEntryLocked`.
- Error keys: `error.logbookBandRequired`, `error.logbookDuplicate`, `error.logbookEntryLocked`, `error.logbookFutureQso`, `error.logbookImportTooLarge`, `error.logbookInvalidMode`, `error.logbookSelfQso`, `error.logbookStationMismatch`.
- The çevrim's own operator's attendee row is not a QSO (it still counts for çevrim participation).

### Contests
- Read (any logged-in user): `GET /api/contests` (items carry `currentPeriodKey`, `currentPeriodStatus`, `currentPeriodStart`, `currentPeriodEnd`), `GET /api/contests/:id`, `GET /api/contests/:id/periods/:periodKey/standings`, `GET /api/contests/:id/periods/:periodKey/participants/:operatorId`.
- Manage (`BranchAdminGuard`): `POST /api/branches/:branchId/contests`, `PATCH /api/branches/:branchId/contests/:id`, `POST /api/branches/:branchId/contests/:id/cancel`, `DELETE /api/branches/:branchId/contests/:id`.
- Awards: `GET /api/operator/:id/contest-awards` → `{ id, contestId, contestName, periodKey, type, rank, score, serial, issuedAt, canDownload }[]`; `GET /api/contest-awards/:id/certificate` (PDF).
- Finalized periods serve snapshotted standings and breakdowns.
- Error keys: `error.contestLocked`, `error.contestNoResultRule`, `error.contestStartInPast`, `error.contestStartNotAligned`, `error.certificateTemplateUsedByContest`, `error.operatorHasAwards`, `error.branchHasContests`.

## Internationalization

- Turkish is the primary UI language; English is supported.
- Every user-facing string must exist in both locales (`trac-portal-ui/src/i18n/locales/tr.json` and `en.json`).

## Versioning

- The submodule CI writes the release version into the images on a `v*` tag. `API_TAG` and `UI_TAG` in the root compose file only select the image.
- API: `APP_VERSION` is set in the image and returned as `version` by `/api/health`.
- UI: the image contains `/version.json`, which the UI reads. `uiVersion` in the health response is optional and only a fallback.
- Images built from `main` report `pre-release`.
- Image tags follow `v0.x.y`. Root PRs record the submodule commits being promoted.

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

## Audit log

Source of truth: issue [TRAC-Erzurum/trac-portal#199](https://github.com/TRAC-Erzurum/trac-portal/issues/199) (D199–D206). The audit log records state-changing actions by logged-in users, plus sign-in and account actions. It is separate from the `activities` feed.

- **Access:** every `/api/audit-logs` route is `SUPER_ADMIN` only (`@Roles(GlobalRole.SUPER_ADMIN)`). Other roles get 403.
- **No update or delete.** No endpoint, including for super admins, edits or removes a record. Records leave only through retention.
- **No bodies, no query strings.** A row never stores a request body, response body or query string. There is no before/after diff. The identifier submitted at sign-in (email or call sign) is never stored; only a resolved account is.

Record fields (`audit_logs`, one row per recorded action):

- `id` (uuid), `createdAt`.
- `actorUserId` (uuid, null after the user is deleted), `actorCallSign`, `actorName` (snapshot at the time of the action), `actorRole` (effective role at the time, nullable).
- `action`: action key. Derived as `<controller>.<handler>` unless the handler overrides it. The auth and sign-in keys are fixed: `auth.login`, `auth.register`, `auth.googleLogin`, `auth.ssoRegister`, `auth.googleLinkWithPassword`, `auth.googleLinkWithNewPassword`, `auth.logout`, `auth.passwordResetRequest`, `oidc.consentApprove`, `oidc.consentDeny`, `oidc.silentSignIn`. The UI labels live under `auditLog.actions.<key>`.
- `method`, `route`: HTTP method and the route pattern (e.g. `/api/net/:netId/attendee`), never the filled-in URL.
- `target` (jsonb): route params plus identifiers the handler adds. Identifiers only, never free text or personal data. `{}` when none.
- `statusCode`, `success` (`statusCode < 400` unless the handler sets it).
- `ip` (client IP, see [architecture.md](architecture.md)), `userAgent` (cut to 512 characters). Both nullable.

Routes (all `SUPER_ADMIN` only):

- `GET /api/audit-logs` returns records newest first (`createdAt DESC, id DESC`).

  Query parameters (all optional, combinable):

  | Param | Format |
  |---|---|
  | `actorUserId` | uuid |
  | `action` | action key; repeat for several: `action=auth.login&action=net.create` |
  | `from`, `to` | `YYYY-MM-DD`, calendar days in `Europe/Istanbul`, both inclusive |
  | `success` | `true` or `false` |
  | `cursor` | opaque string from the previous response's `nextCursor` |
  | `limit` | default 50, max 100 |

  Response:

  ```json
  {
    "items": [
      {
        "id": "uuid",
        "createdAt": "ISO-8601",
        "actor": { "userId": "uuid|null", "callSign": "string|null", "name": "string|null", "role": "string|null" },
        "action": "string",
        "method": "POST",
        "route": "/api/net/:netId/attendee",
        "target": {},
        "statusCode": 201,
        "success": true,
        "ip": "string|null",
        "userAgent": "string|null"
      }
    ],
    "nextCursor": "string|null"
  }
  ```

  Cursor rules:
  - `nextCursor` is `null` on the last page.
  - The cursor encodes the last row's `createdAt` and `id` (opaque, e.g. base64url). Clients must not parse or build it.
  - The next page continues strictly after that pair, so rows sharing a `createdAt` are neither skipped nor repeated.

- `GET /api/audit-logs/actions` returns `string[]`: the distinct action keys in the table, sorted.
- `GET /api/audit-logs/settings` returns `{ "retentionDays": number }`.
- `PUT /api/audit-logs/settings` takes body `{ "retentionDays": number }`, an integer from 30 to 730. Any other value returns 400. Returns the saved `{ "retentionDays": number }`. Its action key is `auditLog.updateSettings`.

Retention: `retentionDays` defaults to 180. A daily job (`Europe/Istanbul`, night) deletes records older than the setting. Shortening the period deletes older records at the next run, and this cannot be undone. The setting change itself is recorded.

## APRS

Source of truth: issue [TRAC-Erzurum/trac-portal#211](https://github.com/TRAC-Erzurum/trac-portal/issues/211) (D237–D254), phase 1 of #209; the map routes come from [#214](https://github.com/TRAC-Erzurum/trac-portal/issues/214). Positions are read live from APRS-IS (see [architecture.md](architecture.md)).

- **Base path:** `/api/aprs`. The paths in the table below are relative to it.
- **Eligible** (`/me` routes): `@Roles(BranchRole.VOLUNTEER)` (volunteer or above) plus a verified current call sign: the caller's `operators.callSign` with `callSignVerified = true`. APRS uses only that call sign. Below volunteer the answer is 403 `error.forbiddenDescription`.
- **Own data only:** `/me` routes act only on the caller's data. An unknown device, or another user's device, returns 404 `error.notFound`.
- **Positions** are returned only by the map routes (`/stations`, see below). Public responses contain no APRS data.
- **Logged-in users who are not eligible** can still call `DELETE /me/consent`, so they can close APRS.

| Route | Access | Body | Response |
|---|---|---|---|
| `GET /me` | eligible | | `Me` |
| `PUT /me/consent` | eligible | `{ accept: true }` | `Me` |
| `DELETE /me/consent` | logged in | | 204 |
| `GET /me/equipment` | eligible | | `{ equipment: EquipmentRef[], categories: { id, name }[] }` |
| `POST /me/devices` | eligible | `{ ssid, label?, equipmentId?, newEquipment?: { categoryId, label? } }` | 201 `Device` |
| `PATCH /me/devices/:id` | eligible | `{ label?: string \| null, equipmentId?: string \| null }` | `Device` |
| `DELETE /me/devices/:id` | eligible | | 204 |
| `GET /settings` | super admin | | `Settings` |
| `PUT /settings` | super admin | `{ loginCallSign: string \| null, loginSsid: string \| null }` | `Settings` |

```ts
Me = { callSign: string, consentAcceptedAt: string | null,
       connectionState: 'connected' | 'disconnected' | null, devices: Device[] }
Device = { id, ssid, callSign /* with SSID */, label: string | null,
           equipment: EquipmentRef | null, lastHeardAt: string | null,
           lastGridSquare: string | null,
           lastSymbol: { table, code } | null,
           lastDevice: { class, vendor, model } | null, createdAt }
EquipmentRef = { id, label: string | null, categoryName: string }
Settings = { loginCallSign: string | null, loginSsid: string | null, configured: boolean,
             connections: { loginId, connected, connectedSince: string | null,
                            lastLineAt: string | null, userCount }[] }
```

Rules:
- `connectionState` is `null` when the login is not configured or the caller has not consented. `connected` and `disconnected` describe the APRS-IS connection.
- A device can be created before it is heard. `lastHeardAt` and the other `last*` fields are `null` until it is.
- `GET /me/equipment` returns the caller's unpaired, operator-owned equipment, and the categories that have no required properties, own or inherited. `newEquipment.categoryId` must be one of those.
- `label` is at most 100 characters. `equipmentId` and `newEquipment` cannot be sent together.
- The SSID cannot be changed after creation. `PATCH` takes only `label` and `equipmentId`.
- SSID is 1–2 letters or digits, upper-cased. `0` means the bare call sign. The call sign plus SSID is at most 9 characters.
- The login call sign is 3–6 letters or digits, upper-cased. An empty SSID is stored as `0`. Setting both to `null` clears the setting.
- A login SSID without a login call sign is invalid.
- `PUT /me/consent` requires `accept` to be exactly `true`. Repeating it keeps the first `consentAcceptedAt`.
- Invalid input returns 400 `error.invalidData`. Unknown body fields are ignored.
- When a user's call sign changes, the consent, devices and positions stay as they are (D254). APRS uses the current call sign.

Pairing:
- One device pairs with at most one piece of equipment. Pairing is optional, and any equipment category is allowed.
- Only equipment with `ownerType=operator` and the caller's `operatorId` can be paired. If ownership no longer matches, `equipment` is returned as `null`. A new pairing by the owner clears the stale one.
- Deleting equipment keeps the device and its history. Deleting a device keeps the equipment.
- `newEquipment` creates equipment owned by the caller's operator, with quantity 1, in the same transaction as the device. Its status is the active status with `isDefault=true`. If there is none, the active status with the lowest `sortOrder` (then by name). If there is none at all, the request fails with `error.aprsNoEquipmentStatus`.

Deletion:
- `DELETE /me/consent` deletes the consent, all devices, pairings and positions. Equipment stays. Opening APRS again starts from nothing.
- `DELETE /me/devices/:id` deletes the device and its positions. Equipment stays. The same SSID is added again if it is heard again.

Errors (`error.aprs*`):

| Error | Status | Meaning |
|---|---|---|
| `error.aprsCallSignUnverified` | 403 | The caller has no verified current call sign |
| `error.aprsConsentRequired` | 400 | APRS must be turned on first |
| `error.aprsDeviceExists` | 409 | The SSID is already a device of the caller |
| `error.aprsEquipmentNotOwned` | 403 | The equipment is not the caller's |
| `error.aprsEquipmentAlreadyPaired` | 409 | The equipment is already paired with another device of the caller |
| `error.aprsNoEquipmentStatus` | 400 | No equipment status is defined, so `newEquipment` cannot be created |

### Map stations and tracks

`/stations` routes need a session and a verified current call sign, any role. The API enforces every rule; the UI only hides.

`GET /api/auth/check` returns `callSignVerified: boolean` in `user.operator`. The UI uses it to offer the APRS layer without calling an APRS route.

| Route | Query | Response |
|---|---|---|
| `GET /stations` | | `{ stations: Station[], ownOlder: Station[] }` |
| `GET /stations/:callSign/track` | `range=24h\|7d\|30d\|90d` (default `24h`), `since?` (ISO time) | `{ callSign, points: Point[] }` |

```ts
Station = {
  callSign: string,        // with SSID; bare for SSID 0
  baseCallSign: string,
  own: boolean,
  latitude: number, longitude: number,
  positionAt: string,      // time of this position
  lastHeardAt: string,
  speedKmh: number | null,
  symbol: { table: string, code: string } | null,
  device: { class: string | null, vendor: string | null, model: string | null } | null
}
Point = { latitude: number, longitude: number, at: string,
          gapBefore: boolean }   // oldest first
```

Visibility:
- A station is visible when its owner has an APRS consent, a linked operator with a verified call sign and volunteer role or above, and no personal station row (`ownerOperatorId` set, active or not) has that `stationCallSign`.
- Only positions whose `callSign` equals the station's current call sign with SSID are returned. History from an earlier call sign is not shown under the new one.
- Hidden stations are never returned, including to their owner.
- Responses carry only the fields above: never `raw`, `userId`, e-mail, packet comment, `viaRf` or path data. Positions are not logged.

Windows:
- `stations`: visible stations with a stored position in the last 24 hours. Drawn on the map.
- `ownOlder`: the caller's visible stations with no stored position in the last 24 hours but one within 90 days (decided by stored positions, not `lastHeardAt`). Used by search only.
- The marker is the newest stored position; the age shown comes from `lastHeardAt`.
- Others' tracks cover at most 24 hours. The caller's own stations allow every `range`, up to 90 days.

Tracks:
- `:callSign` is one station, matched case-insensitively; a bare call sign means SSID 0.
- `since` returns only points newer than it, still within `range`.
- `gapBefore` is `true` when the stored points had a gap of more than 30 minutes since the previous returned point (for the first point after `since`, since that time). It is computed before thinning. The client breaks the line there, not by comparing `at`.
- A visible station with no points in the range returns an empty list.
- `24h` is never thinned. `7d`, `30d` and `90d` return at most 5000 points per station: above that, points are grouped into time buckets aligned to the Unix epoch and the newest point of each bucket is returned, with the smallest width of 1, 2, 5, 10, 15 or 30 minutes that gives at most 5000 non-empty buckets. If thinning drops a point with `gapBefore`, the kept point of that bucket carries it.

| Error | Status | When |
|---|---|---|
| (session) | 401 | Not logged in |
| `error.aprsCallSignUnverified` | 403 | The caller has no verified current call sign |
| `error.forbiddenDescription` | 403 | A range other than `24h` for another user's station. A guest without a call sign also gets this from the global guard |
| `error.notFound` | 404 | Unknown or hidden station |
| `error.invalidData` | 400 | Invalid `range` or `since` |

UI routes:
- `/account?tab=aprs`: the APRS tab. Only eligible users see it.
- `/admin/aprs`: super admins set the login call sign and SSID and see the connection status. While the login call sign is empty, super admins see an "APRS is not set up" button that leads here. Other users are told nothing.
- `/licenses`: public (`requiresAuth: false`). It lists the bundled libraries (from the build's `licenses.json`) and fonts with their license texts, and the hand-written entries.

i18n: the namespace is `aprs.*`, and the errors are `error.aprs*`. Both go in `tr.json` and `en.json`.

## Personal stations (iGate/digipeater)

Source of truth: issue [TRAC-Erzurum/trac-portal#210](https://github.com/TRAC-Erzurum/trac-portal/issues/210). A volunteer or above registers their own equipment as an iGate and/or digipeater. It is a communication channel without a branch and appears on the public map.

### Data

`branch_communication_channels` holds both branch channels and personal stations.

| Column | Meaning |
|---|---|
| `branchId` | nullable; null for a personal station |
| `equipmentId` | uuid, nullable, unique, FK `equipment`, `ON DELETE CASCADE` |
| `ownerOperatorId` | uuid, nullable, FK `operators`, `ON DELETE CASCADE` |
| `stationCallSign` | varchar, nullable, unique when set; the full call sign with SSID |

- Exactly one of `branchId` and `ownerOperatorId` is set. A row with `ownerOperatorId` also has `equipmentId` and `stationCallSign`.
- A personal station has `type=aprs` and `aprsFrequency=144.8`. `aprsIgateMode` is null when it is not an iGate, `aprsPath` is null when it is not a digipeater.
- SSID is `"0"` to `"15"`; `0` means the bare call sign. There is no SSID column. The call sign with SSID is at most 9 characters.
- The base call sign is the owner's verified call sign at creation. Later edits and call sign renewals keep it.

### Equipment routes

`POST /api/equipment` and `PATCH /api/equipment/:id` accept `station`. Equipment and station are saved in one transaction.

```ts
station?: StationInput | null   // PATCH: omitted = unchanged, null = delete

StationInput = {
  ssid: string,                 // "0".."15"
  isIgate: boolean,
  igateMode?: 'rx_only' | 'tx_rx',   // required when isIgate
  isDigipeater: boolean,
  aprsPath?: string,            // at most 100 characters
  latitude: number, longitude: number,
  country?: string, city?: string, district?: string,
  publicConsent?: true          // required when the station is created
}
```

At least one of `isIgate` and `isDigipeater` must be true.

`GET /api/equipment/:id`, `GET /api/equipment/operator/:operatorId`, `POST /api/equipment` and `PATCH /api/equipment/:id` return `station` on each item. The branch equipment lists do not.

```ts
station: null | {
  channelId, stationCallSign, ssid, isIgate, igateMode, isDigipeater,
  aprsPath, latitude, longitude, country, city, district, isActive
}
```

A passive station is returned only to the owner and super admins.

### Channel routes

`GET /api/communication-channel` and `GET /api/communication-channel/:id` return a personal station in this shape only, for every viewer:

```ts
{
  id, type: 'aprs', isPersonal: true, branchId: null,
  stationCallSign, latitude, longitude, country, city, district,
  aprsFrequency, aprsIsIgate, aprsIgateMode, aprsIsDigipeater, aprsPath, isActive,
  // present only when true or allowed:
  canActivate?: true, canDeactivate?: true,
  equipmentId?: string, ownerOperatorId?: string   // owner and super admin
}
```

- The shape is a whitelist. It never includes equipment photos, notes, label, owner name or the equipment relation. A new field needs a contract change.
- `canActivate` and `canDeactivate` reflect permission only, not the current active state. The UI combines them with `isActive`.
- Branch channels keep their shape, with `isPersonal: false` and without the three station columns.
- `excludePersonal=true` on the list leaves out personal stations. The landing channel list uses it.
- Search also matches `stationCallSign`; the name sort uses it as the second key.
- `PATCH /api/communication-channel/:id/activate` and `/deactivate` work for stations and return the shape above.
- `PATCH` and `DELETE /api/communication-channel/:id` reject stations: a station is managed through its equipment.
- Branch channel routes never include stations. Çevrim and scheduler create/update reject personal channel ids.

Passive visibility:
- The list includes a passive station for its owner, and for super admins with `includeInactive=true`.
- `GET /api/communication-channel/:id` returns 404 `error.communicationChannelNotFound` for a passive station to everyone except the owner and super admins.

### Permissions

| Action | Who |
|---|---|
| Add a station | Volunteer or above with a verified call sign, on own equipment |
| Edit or remove a station | Owner, super admin |
| Set passive | Owner, super admin, leaders of branches where the owner is an approved member |
| Set active | Owner, super admin |
| Delete the channel directly | Nobody |

A station is deleted when it is removed in the equipment sheet, when its equipment is deleted, or when its operator is deleted or unlinked from the account.

### Public visibility

Anonymous visitors see an active station's call sign, exact position, type, APRS Path and iGate mode, plus the other whitelisted fields. This is a deliberate exception to the rule of no call signs on public pages, and it is **limited to personal stations**. Stations appear on the map page and in the channel list, not in the landing page channel list.

### Errors

| Error | Status | When |
|---|---|---|
| `error.invalidData` | 400 | Invalid station input, neither iGate nor digipeater, or call sign with SSID over 9 characters |
| `error.stationConsentRequired` | 400 | Created without `publicConsent` |
| `error.stationCallSignInUse` | 409 | Another station already uses this call sign and SSID |
| `error.stationNotOwner` | 403 | Station on branch equipment, created by a non-owner, or changed by someone other than the owner or a super admin |
| `error.aprsCallSignUnverified` | 403 | Created without a verified call sign |
| `error.stationManagedByEquipment` | 400 | `PATCH` or `DELETE` on a station through the channel routes |
| `error.netPersonalStationChannel` | 400 | Personal station sent to a çevrim or the scheduler |

i18n: the new `station.*` and `error.*` keys go in `tr.json` and `en.json`.

## Internationalization

- Turkish is the primary UI language; English is supported.
- Every user-facing string must exist in both locales (`trac-portal-ui/src/i18n/locales/tr.json` and `en.json`).

## Versioning

- The submodule CI writes the release version into the images on a `v*` tag. `API_TAG` and `UI_TAG` in the root compose file only select the image.
- API: `APP_VERSION` is set in the image and returned as `version` by `/api/health`.
- UI: the image contains `/version.json`, which the UI reads. `uiVersion` in the health response is optional and only a fallback.
- Images built from `main` report `pre-release`.
- Image tags follow `v0.x.y`. Root PRs record the submodule commits being promoted.

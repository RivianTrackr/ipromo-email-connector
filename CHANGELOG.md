# Changelog

All notable changes to the iPromo email connector are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
All dates are UTC; this is an internal service without tagged releases.

## [0.7.0] - 2026-12-02

### Added
- **Send your own mail from Microsoft 365.** Users on `SEND_VIA_GRAPH_USERS` (Leo) now have
  their own `send_email` messages sent from their M365 mailbox through Graph instead of
  SendGrid, so delivery doesn't depend on SendGrid's IP reputation and a copy lands in Sent
  Items. Their mailbox must be in the reps group (the Exchange application access policy).
  Shared senders such as showcase@ still go through SendGrid.
- If Graph refuses a message (over Microsoft's ~4 MB limit, mailbox not allowed, outage),
  that message falls back to SendGrid. Each result and `send_log` row says which way it went
  (`via`); these sends also appear in `rep_send_log`.

## [0.6.1] - 2026-11-30

### Fixed
- **The rep tools never showed up.** `list_reps`, `send_as_rep` and `rep_send_log` were defined
  in 0.6.0 but never registered on the MCP server, so even `REP_SEND_AS_USERS` saw only
  `send_email`. They're now registered for those users. `noUnusedLocals` is on so an unused
  function like that fails the build.

## [0.6.0] - 2026-11-18

### Added
- **Send as a rep** for users on `REP_SEND_AS_USERS` (Leo). Three new tools appear only
  for those users: `list_reps`, `send_as_rep` and `rep_send_log`.
  - Mail goes out through Microsoft Graph from the rep's own mailbox, so recipients see only
    the rep (no "on behalf of"), a copy lands in the rep's Sent Items, and replies go to the rep.
  - Reps are the enabled members of the M365 group `REPS_GROUP_ID`. The list syncs on start and
    every `REPS_SYNC_HOURS` (24), and every send re-checks the rep live, so leavers drop out
    once they're disabled or removed from the group.
  - The rep's signature is built from their M365 profile (name, title, phone) with the
    signature-builder template and added to the end of each message (`signature:false` skips it).
  - Each send is logged as an Email activity on the matching HubSpot contact, owned by the rep
    (`HUBSPOT_TOKEN`; skipped when no contact matches). `send_log` gains `via`,
    `hubspot_status` and `hubspot_id` columns.
- Everything else is unchanged: `send_email` and the showcase endpoint still use SendGrid.

## [0.5.1] - 2026-11-16

### Changed
- **Two more image hosts are allowed by default:** `51122294.fs1.hubspotusercontent-na1.net`
  (HubSpot file manager, portal 51122294) and `showcase.ipromo.com`. An `ALLOWED_IMAGE_HOSTS`
  line in `.env` still replaces the default list, so it must list these too or be removed.

## [0.5.0] - 2026-11-04

### Changed
- **Mail now looks like 1:1 mail, to keep it out of Gmail's Promotions tab.** SendGrid open
  tracking (1x1 pixel) and click tracking (links rewritten through url9892.ipromo.com) are
  off by default; set `EMAIL_TRACKING=on` to bring them back. Subscription tracking
  (unsubscribe footer and `List-Unsubscribe`) and Google Analytics link tagging are now
  explicitly off whatever the SendGrid account defaults are. Applies to `send_email` and
  the showcase endpoint.
- **Every message has a plain-text part.** When the caller doesn't send `text`, one is
  derived from the HTML (`src/text.ts`).

### Added
- **Showcase can send as the rep.** A `*@domain` entry in `SHOWCASE_SENDERS` (e.g.
  `*@ipromo.com`) lets the showcase site send as any address on that domain, still bound by
  `ALLOWED_SENDER_DOMAINS`. Default `from` is the first exact address in the list.

## [0.4.1] - 2026-10-29

### Fixed
- **Fresh sign-ins failed with `oauth_state_mismatch`.** Since the browser SDK was pointed
  at the project domain (`<project>.customers.stytch.dev`), the Microsoft login also
  started there. Stytch's start endpoint sets its `state` cookie with
  `Domain=test.stytch.com` (the host Microsoft calls back to), which the browser drops
  when the response comes from the project domain, so the callback never found it.
  Reconnects only worked while an older Stytch session was still alive. The login now
  starts on Stytch's own API host (`test.stytch.com`, or `api.stytch.com` for live
  tokens); the token exchange and consent stay on the project domain.

## [0.4.0] - 2026-10-29

### Added
- **Send as a shared address.** `send_email` takes an optional top-level `from`. Leave it
  out to send as yourself (unchanged). Set it to a shared address listed in
  `SHARED_SENDERS` to send as that address instead. The default list is
  `showcase@ipromo.com`, open to any signed-in iPromo user. Any other `from` is refused,
  and it must still be on `ALLOWED_SENDER_DOMAINS`.
- **`sent_by` audit column.** When a message goes out as a shared address, `send_log`
  records the signed-in user who sent it. The column is added on startup to existing
  databases. `scripts/report.cjs` shows it in recent sends.

### Changed
- Daily caps for a shared address count against that address, so Claude sends and
  showcase site sends as showcase@ipromo.com share one per-sender cap.

## [0.3.1] - 2026-10-26

### Security
- **Cleared all open Dependabot alerts** (18 vulnerable packages across both lockfiles,
  reported by GitHub as 73 alerts: 1 critical, 29 high).
- **Backend:** `zod` 3 → 4 (memory exhaustion when validating oversized constrained
  collections, GHSA-mrhx-c7xc-m3w5, relevant because every request body is validated with
  zod). In-range bumps: `@modelcontextprotocol/sdk` 1.29 → 1.32, `express` 4.22.3,
  `sharp` 0.35.5, plus transitive fixes for `proxy-addr` (critical), `body-parser`, `qs`,
  `undici`, `axios`, `follow-redirects`, `fast-uri`, `ip-address` and `hono`.
- **Web (consent page):** `vite` 8.1 → 8.3, plus transitive `nanoid`, `postcss` and
  `source-map-js`.

### Changed
- No code changes for zod 4: the MCP SDK (1.32) supports it natively, and the existing
  schemas (`.email()`, `.url()`, `.regex()`) behave the same. Validation error `issues`
  on the showcase endpoint's `400` responses use zod 4's shape (for example
  `code: "invalid_format"` instead of `invalid_string`).

## [0.3.0] - 2026-10-26

### Added
- **`POST /api/showcase/send`** so the showcase site can send email through the connector.
  The site runs on Cloudflare with no fixed outbound IP and can't pass SendGrid's IP
  allowlist, so it sends from this box instead. It authenticates with a static Bearer
  token (`SHOWCASE_API_TOKEN`, compared in constant time), and `from` is limited to
  `SHOWCASE_SENDERS`. It takes the same message shape as `send_email` and goes through
  the same caps and audit log. The endpoint stays closed until the token is set.

### Changed
- The per-message send loop (caps, image inlining, SendGrid, audit log) is now one
  shared `sendBatch` used by both the MCP tool and the showcase endpoint.

## [0.2.5] - 2026-07-16

### Security
- **Upgraded the web (consent page) build chain**: vite 5.4 → 8.1, `@vitejs/plugin-react`
  4 → 6, `@stytch/react` 19 → 20, `@stytch/vanilla-js` 5 → 6. Resolves all five open
  Dependabot alerts — three vite advisories (incl. a high-severity `server.fs.deny`
  bypass), plus `uuid` and `esbuild`, both of which are no longer in the dependency
  tree at all.

### Changed
- `createStytchUIClient` now imports from the root `@stytch/react` (v20 removed the
  `/ui` subpath — this was the one breaking change; vite 8's bundler surfaced it).
- Consent-page bundle shrank 654 KB → 294 KB with Stytch v20.

## [0.2.4] - 2026-07-16

### Changed
- **Raised the default daily send caps**: per-user cap 200 → 10,000/day, and the
  global cap 2,000 → 50,000/day so the higher per-user limit is actually reachable
  across senders. Both remain overridable via `PER_USER_DAILY_CAP` /
  `GLOBAL_DAILY_CAP`. Caps count sent messages per verified sender (recipients on a
  message don't multiply the count).

## [0.2.3] - 2026-07-08

### Added
- **Server-side downscaling of fetched images** (via `sharp`): capped at 640px
  wide and recompressed before inlining — JPEG q75 for opaque images, PNG when
  there's transparency. A ~440 KB poster now inlines at ~44 KB. Best-effort: if a
  frame can't be decoded, the original bytes are used unchanged.
- **`alt` and `width` on `images` entries**, and **default styling on the injected
  `<img>`** (`display:block; border-radius:6px; max-width:480px`) so large originals
  don't render full-bleed. Token-level `[[IMG:id|alt=…|width=…]]` attributes still
  win over the per-image defaults.
- `media.asicentral.com` added to the default image-fetch allowlist.

## [0.2.2] - 2026-07-08

### Added
- **Server-side image fetch via an `images: [{ url, contentId }]` parameter.** For
  callers who have image URLs but can't attach the bytes themselves (e.g. S3
  assets), the connector fetches each URL and inlines it under its `contentId`;
  place it with the existing `[[IMG:contentId]]` token or `<img src="cid:...">`.
- Config for the fetch: `ALLOWED_IMAGE_HOSTS` (allowlist / SSRF control, defaults
  to the merchAI S3 bucket), `MAX_IMAGE_BYTES` (10 MB), `IMAGE_FETCH_TIMEOUT_MS`.

### Security
- The image fetch is deliberately narrow: https-only, host must be allowlisted,
  redirects off the allowlisted host are refused, `Content-Type` must be `image/*`,
  body size is capped, and the request times out. A failed fetch fails only that
  message (with a clear error) instead of sending a partial body.

## [0.2.1] - 2026-07-08

### Added
- **Inline-image placement via `[[IMG:contentId]]` body tokens.** Some upstream
  HTML composers strip author-supplied `<img>` tags — even safe `cid:` references —
  before the message reaches the connector, so an inline image would deliver as a
  file but not sit at its spot in the body. A plain-text token survives sanitizing
  and is swapped for `<img src="cid:contentId">` at the last hop before SendGrid.
  Supports optional `[[IMG:logo|alt=iPromo|width=160]]` attributes. Only tokens with
  a matching **inline** attachment are replaced; ids are restricted to
  `[A-Za-z0-9_-]` and attribute values are HTML-escaped (`renderImageTokens`).

## [0.2.0] - 2026-07-07

### Added
- `send_email` now supports **file attachments** and **inline images**. Each
  message accepts an `attachments` array (base64 `content`, `filename`, `type`,
  `disposition`, `contentId`). Inline images use the `cid:` pattern
  (`disposition: "inline"` + `contentId`, referenced as `<img src="cid:ID">`).
- `deploy.sh` — one-command server deploy: pulls `origin/main`, reinstalls deps
  only when a lockfile changed, rebuilds backend + web, restarts the PM2 process.
- `CHANGELOG.md` (this file).

### Changed
- Raised the MCP request body limit from **5 MB to 30 MB** so base64-encoded
  attachments aren't rejected (SendGrid's total-message ceiling is ~30 MB).
- The production server (`/home/deploy/app`) is now a **git checkout tracking
  `origin/main`**, pulling via a read-only GitHub deploy key (previously a manual
  file-copy deploy). README documents the git-checkout + `deploy.sh` workflow.

### Fixed
- Attachments and embedded images were silently dropped in team testing — the
  tool schema, `OutgoingMessage`, and the SendGrid call had no attachments field,
  so `cid:`-referenced images had no matching message parts. Now wired end-to-end.

## [0.1.0] - 2026-07-07

Initial release — a Claude (Team) custom connector that lets each employee send
email **as their own `@ipromo.com` address** through SendGrid, with identity
verified via Stytch. The server is a resource server only: it validates the
Stytch-issued token, forces `from` = the verified identity, enforces send caps,
sends via SendGrid, and logs every message.

### Added
- **MCP `send_email` tool** over streamable HTTP (`POST /mcp`), accepting a batch
  of fully-rendered messages (`to`/`cc`/`bcc`, `subject`, `html`, `text`,
  `replyTo`). Callers never supply `from` — it is set to the verified identity.
- **Identity & auth** (`src/auth.ts`) — Stytch Connected Apps (federated to
  Microsoft Entra); validates the token and serves OAuth Protected Resource
  Metadata at `/.well-known/oauth-protected-resource`.
- **Sender guardrails** — approved sender domains (default `ipromo.com`), a
  per-user daily cap (default 200/day) and a global daily cap (default 2000/day),
  enforced before send (`src/config.ts`, `src/store.ts`).
- **Audit log & accounting** (`src/store.ts`) — single-file SQLite store with
  `send_log`, `connections`, and `auth_failures` tables; caps counted per UTC day.
- **Delivery** (`src/email.ts`) — SendGrid send with open/click tracking on via
  the branded link domain.
- **Hosted consent UI** (`web/`) — React + Stytch `IdentityProvider` authorization/
  consent page served at `/authorize`, `/login`, `/authenticate`.
- **Operator scripts** (`scripts/`) — `test-send` (deliverability check),
  `inspect-user`, `latest-user`, `delete-user`, and a `report` summary.
- Health check at `GET /healthz`.

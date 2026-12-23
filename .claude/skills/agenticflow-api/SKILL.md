---
name: agenticflow-api
description: Use when calling, integrating, or debugging the AgenticFlow API (api.agenticflow.studio / docs.agenticflow.studio) — voice assistants, calls, phone numbers, SIP trunks, tools, knowledge bases, chat sessions, messaging (WhatsApp/Telegram/SMS/email), chat widgets, or platform webhooks. Also when the user mentions AgenticFlow, Amira voice platform, X-Api-Key, or an endpoint under api.agenticflow.studio.
---

# AgenticFlow API

## Overview

Complete reference for the AgenticFlow Voice AI Platform API — build AI agents for voice, telephony, messaging, and conversational interfaces. **226 REST endpoints + 17 outbound webhook events**, snapshotted from https://docs.agenticflow.studio/docs/api-reference (2026-12-23).

- **Base URL:** `https://api.agenticflow.studio`
- **Auth:** `X-Api-Key: <workspace key>` header on every request (create under Workspace → Settings → API Keys; keys are scoped to one workspace)
- **Idempotency:** send an `Idempotency-Key` header (UUID) on message-send POSTs

## Finding the right endpoint

1. **[endpoints.md](endpoints.md)** — all 226 endpoints as method/path/summary tables, grouped by category. Each summary links to its official doc page; fetch `https://docs.agenticflow.studio/llm-content/<page-path>` (same path, no `/docs` prefix) instead of the linked URL to get clean markdown via curl/WebFetch.
2. **[openapi.yaml](openapi.yaml)** — the full OpenAPI 3.2 spec (request/response schemas, params, enums). Grep for the path, e.g. `grep -n "  /messaging/messages:" openapi.yaml`, then read that region.
3. **Live doc index:** https://docs.agenticflow.studio/llms.txt lists every doc page including guides (messaging billing/quickstart, SIP trunk setup/troubleshooting, widget identity/installation, changelog).

## API categories (endpoint counts)

| Category | Count | Covers |
|---|---|---|
| Assistant | 11 | CRUD + version history/snapshots + Guardrails availability/summary/test |
| Tool | 8 | CRUD + versions; function tools call their own `server.url` |
| Call | 7 | Create/list/get/update/delete calls + live mid-call agent update + sanitized log archive |
| Monitor | 5 | Live-call listen/takeover tokens, control messages |
| Phone Number | 5 | Provision (Twilio or BYO SIP), routing, lifecycle |
| SIP Trunk | 6 | Gateways, digest auth, REGISTER mode, credential clearing |
| Chat | 9 | Sessions, buffered/streaming messages, operator injection |
| File | 4 | Upload/list/get/delete knowledge-base documents |
| Knowledge Base | 9 | CRUD + sources + re-sync + search |
| Folders | 5 | Organize resources by `resourceType` |
| Billing - Invoices | 4 | List/get invoices, download frozen JSON package, admin-only manual mark-paid |
| Messaging | 76 | Channels + signing-secret rotation, onboarding (WhatsApp/Telegram/SMS/email), WhatsApp templates, sends (polymorphic), batches, conversations, contacts, quick replies, opt-outs/consent (TCPA), webhook-delivery debug, media |
| Widget – Admin | 40 | Chat widgets, help-center articles, news, CSAT surveys, audit webhooks, GDPR requests |
| Audio Asset | 4 | CRUD for the org's background-sound / audio library, incl. built-in system sounds |
| Management - Organizations | 8 | CRUD for organizations under a tenant + per-org API-key issue/list/revoke |
| Management - Tenant Overview | 3 | Cross-org tenant status/usage rollups and workflow counts |
| Management - Tenants | 1 | Tenant settings (read-only; PATCH stays dashboard-only) |
| Users | 2 | List/get workspace users; scope depends on key type (org vs tenant) |
| Billing - Plans | 5 | Org plan catalog, assignment, assignment preview, pricing-policy lookup |
| Billing - Plan Switch | 1 | Switch an organization's plan |
| Billing - Status | 2 | Suspend/reactivate an organization |
| Billing - Reports | 9 | Ledger balance/transactions/usage (JSON, CSV, live) per org and per tenant |
| Billing - Revenue v2 | 2 | Tenant revenue KPI summary and full dashboard |

## SIP trunk outbound ANI/DNIS swap — `swapOutboundAniDnis`

Boolean field (default `false`) on the SIP trunk create/update schemas. When enabled, it reverses caller and destination on **outbound** calls only: the caller ID is sent as the destination (DNIS) and the dialled number as the caller (ANI) — the inverse of standard SIP. Leave it off unless the carrier explicitly requires it.

- **Outbound-only**: no effect on inbound calls — those headers are built by the carrier, not by AgenticFlow.
- Call records, transcripts and the `{{customer.number}}` variable always keep the real destination, regardless of this setting.

## Live mid-call agent update — `PATCH /call/{callId}/agent`

Changes a *running* assistant's instructions and/or tools while the caller is still on the line — same connection, same conversation, **not** a transfer/handoff. Typical use: switch language or mode mid-call instead of carrying every variant in one long base prompt.

- At least one of `instructions` / `tools` is required.
- `instructions` + `mode`: `replace` (default) swaps the assistant's instructions for the rest of the call; `append` layers the text on top of the configured prompt, which stays in force.
- `tools` **replaces the whole active set** — resend any tool you want to keep, send `[]` to run with none. Knowledge-base search tools are always retained regardless of what's sent, since they follow the assistant's linked KBs, not this list.
- Returns `200` once the running agent confirms the change; `202` if it was dispatched but not confirmed within the ack window (may still land — check the call timeline via `activeToolNames`/`requestId` on the response, or the call's event log).
- Returns `409` if the call isn't in progress, or if the assistant's model doesn't support live updates.
- Applying a change may require reconnecting to the upstream model (~1s, `reconnected: true` in the response) — the caller's audio leg itself is unaffected.

## Guardrails — availability / summary / try-a-sentence

`GuardrailsConfigSchema` (nested on the assistant) checks every sentence the assistant is about to say or send before it goes out — for `competitors`, `figures`, `facts`, `attribution`. Available on Standard, Gold and Custom pipeline assistants; off by default. Applies to both calls **and chat sessions** (same config, same checks) — a `ChatSessionResponse` carries its own `guardrailSummary` roll-up (`GuardrailSummarySchema`) alongside the per-reply `guardrails` events on each `TimelineMessage`.

- **`enabled: true` with `checks` omitted defaults every check to `monitor`** (log findings, say/send it anyway), not `enforce`. Enforcement per check must be set explicitly.
- **`POST /assistant/{assistantId}/guardrails/test` ("Try a Sentence") always simulates `enforce`**, regardless of the assistant's saved per-check mode — so a `replaced`/`dropped` result here does **not** mean a live call or chat with that check on `monitor` would actually replace or drop the sentence; it only shows what enforcing *would* do. Nothing from this call is saved.
- Pass `guardrails` in the body to try unsaved settings instead of the live config; `useSavedSettings` (default `true`) is forced to `false` whenever `guardrails` is sent.
- `complete: false` in the response means a check timed out — on a real call/chat that sentence would've gone out unchecked (mirrors `failedOpen` in the summary). `truncated: true` means only the first 5 sentences of the input were checked.
- **`GET /assistant/guardrails/availability`** is a platform/plan gate — `available: false` means hide the Guardrails UI entirely here, not just "off for this assistant."
- **`GET /assistant/{assistantId}/guardrails/summary`** (`days`, 1–90, default 7) returns call counts (`hits`, `replaced`, `dropped`, `failedOpen`, per-check breakdown) at the top level **plus a nested `chat` object** (`GuardrailsChatSummary`) with the same shape for the assistant's chat sessions in the window — counts only, no transcripts or sentence text; cross-reference `GET /call/{callId}/logs` or the chat session's timeline for the actual wording of a specific finding.
- **`GET /chat/sessions`** takes a `guardrail` filter (`hits` | `replaced` | `active`) to narrow the list to sessions with findings, with a replaced/dropped sentence, or that just had guardrails on.
- **`holdUnchecked`** (per-check field, default `false`): controls what happens when a check in `enforce` can't finish in time. `false` (default) lets the sentence go out unchecked, counted in `failedOpen`. `true` holds it back instead — the check gets a bit more extra time, and if it still can't complete, the fact line is said/sent as if it were a finding; this is counted in **`held`** (new field on `GuardrailSummarySchema`/`GuardrailsChatSummary`), never in `failedOpen`/`hits`/`replaced`/`dropped`. A held sentence's timeline event carries `rule: unavailable`. Checks running in `monitor` are unaffected by `holdUnchecked`.

## Twilio phone number provisioning — shared SIP credential list

`POST /phone-number` with `provider: twilio` provisions a Twilio Elastic SIP Trunk pointing at our SIP URI, plus a SIP login — this login is now added to a credential list **shared across every Twilio number already provisioned for that same Twilio account**, instead of each number getting its own list.

- **`DELETE /phone-number/{id}`** cleans up in reverse provisioning order (routing rules, then the Elastic SIP Trunk, then the number's own SIP login) but **never deletes a credential list shared by other numbers on the account**. Only a number created before credential lists were shared still owns — and loses — its own list on delete.
- Don't assume deleting the last number for a Twilio account tears down its credential list — other numbers on that account may still reference it.

## Call log archive — `GET /call/{callId}/logs`

Same feed as the dashboard's Logs tab, as JSON. **Archive-only**: records exist only after the call ended *and* the post-call worker flushed the archive. The response carries a `source` field with one of four states:

| `source` | Bedeutung |
|---|---|
| `pending` | Call noch nicht beendet oder Archiv wird noch aufgebaut — Client pollt, bis es umspringt |
| `archive` | Records geladen und sanitized — der Normalfall |
| `expired` | Archiv gemäß Data-Retention-Policy des Assistants gelöscht |
| `unavailable` | Archiv fehlt oder ist unlesbar |

Filter (alle optional, können die Query nur **einschränken**, nie erweitern): `category` (`API`, `Agent`, `Tools`, `Knowledge Base`, `Lifecycle`, `Post-Processing`, `Media Server`, `Telephony`, `System`), `level` (`debug`…`critical`), `event_type` (z.B. `agent_state_changed`), `search` (Substring, max. 200 Zeichen), `limit` (1–10000, default 5000).

Logs werden roh gespeichert (forensische Integrität), die Sanitization läuft beim Lesen: Provider-SDK-Spam und HTTP-Client-Internals werden verworfen; interne Scope-IDs, private IPs, Storage-URLs, Bearer-Tokens und Vendor-Namen redigiert. Rate-Limit pro API-Key/User — siehe `X-RateLimit-*` Response-Header (429 bei Überschreitung).

## Warm-transfer briefing — `TransferPlan.speakFirstSummary`, and `message`/`timeout` are dead fields

`TransferPlan` (nested under a `transferCall` tool's `destinations[].transferPlan`) has two fields that look live but do nothing: `message` and `timeout`. Both predate the current transfer design and are kept only so old configs still validate — they're silently ignored at runtime.

- The line actually spoken to the caller comes from the **destination's own** `message` (`NumberDestination.message` / `SipDestination.message`), not `TransferPlan.message`.
- The consultation timeout on a warm transfer isn't `TransferPlan.timeout` — ringing is bounded by `dialTimeout`, and once the destination answers, a fixed 180s bounds the briefing consultation regardless of what `timeout` is set to.
- **`speakFirstSummary`** (warm mode only, default `true`): the AI opens with the briefing the instant the destination answers. Set it `false` when the destination side may answer before a human does (queue, call group, mobile forwarding) — the AI then stays silent until the person who picked up speaks first, briefs them in reply, and only connects the caller once they've heard the briefing and agreed.

## In-session handoff first message — `handoffFirstMessageMode`

Controls what an assistant says the instant it **takes over a call from another assistant** (an in-session handoff, not a transfer) — separate from `firstMessageMode`, which only governs the very start of the call. Three modes: `assistant-speaks-first` (speaks `handoffFirstMessage`, or `firstMessage` when that's empty), `assistant-speaks-first-with-model-generated-message` (one line generated from `handoffModelGeneratedInstruction`, so it continues the conversation instead of greeting again), `assistant-waits-for-user` (says nothing until the caller speaks).

- Left unset, a handoff falls back to the **start-of-call** behavior (`firstMessageMode`) — which defaults to a generic "Generate a brief greeting to start the conversation" model instruction. That's why a handoff target used to open with a throwaway greeting even when its system prompt asked for a specific question or silence; set `handoffFirstMessageMode` explicitly to fix that instead of fighting it via the system prompt.
- An empty string on `handoffFirstMessage` / `handoffModelGeneratedInstruction` clears the override and falls back to `firstMessage` / the built-in instruction, respectively — it does not mean "say nothing" (use `assistant-waits-for-user` for that).
- These fields are delivered **alongside** the system prompt on handoff, not instead of it.

## Folder nesting — `parentId` / `subfolderCount` and the delete cascade

Folders (`/folders`, `/folders/{folderId}`) now nest **one level deep**: a top-level folder (`parentId: null`) can contain subfolders, but a subfolder cannot itself contain folders. `POST /folders` and `PATCH /folders/{folderId}` take `parentId` to create/move a folder inside a top-level folder of the *same* `resourceType`; a folder that already contains subfolders can't be moved inside another folder.

- **`itemCount`** on a folder counts only items assigned directly to that folder — an item inside a subfolder is counted on the subfolder, not rolled up to the parent. **`subfolderCount`** (new field) is the number of subfolders inside it, always `0` for a subfolder itself.
- **`DELETE /folders/{folderId}` cascade behavior changed**: with `cascade=false` (default), the folder's *own* items no longer end up detached (`folderId` cleared) — they move up one level (into the parent folder for a subfolder, or to the root list for a top-level folder), and its subfolders become top-level folders, keeping their own items untouched. With `cascade=true`, everything is deleted: the folder, its own items, its subfolders, and their items.
- The delete response gained **`subfolderCount`** (subfolders affected) alongside `orphanedCount` (now "items moved up a level", not "detached") and `deletedCount`.

## Edit template — `PATCH /messaging/channels/{channel_id}/templates/{template_id}`

Edits a WhatsApp template's content and resubmits it to Meta for review.

- `name` and `language` are **immutable** — Meta treats them as the template's identity. To change either, create a new template instead.
- Only templates in `approved`, `rejected` or `paused` are editable. One already `pending` (mid-review) rejects the edit with `422`, naming the current state.
- A successful edit resets the template's status to `pending` — the async status worker flips it once Meta decides, same as a fresh `Create template` call.

## Outbound webhooks (platform → your server)

Call webhooks subscribe via `assistant.webhookEvents`. Five events: `assistant-request` (pre-call, must answer within 7s), `status-update` (call lifecycle), `transcript` (partial/final chunks), `end-of-call-report` (the key post-call event — transcript, recording, analysis), `tool-function-call` (per LLM tool invocation, sync or async).

12 more events cover chat sessions, messaging channels, and widgets (`chat-message`, `chat-session-status-update`, `chat-session-end-report`, `messaging-message-received`/`-status-changed`/`-failed`, `messaging-reaction-added`/`-removed`, `messaging-contact-opted-in`/`-out`, `widget-message-incoming`, `widget-audit-event`) — these are configured per-channel or per-widget (e.g. `PATCH /messaging/channels/{channel_id}`, the `/widget/admin/widgets/{widget_id}/audit-webhook-endpoints` CRUD), not via `assistant.webhookEvents`.

Full list: see the Webhooks section in [endpoints.md](endpoints.md) and https://docs.agenticflow.studio/docs/api-reference/webhook-events

## Messaging channel signing secret — `GET .../signing-secret` / `POST .../signing-secret/rotate`

Both endpoints share one response shape (`SigningSecretResponse`: `channelId`, `secret`, `rotatedAt`), but they behave differently:

- **`GET /messaging/channels/{channel_id}/signing-secret`** — reveals the **current** secret in plaintext. Repeatable: calling it again just returns the same value (until the next rotation). Needed by headless integrations to verify the HMAC signature on outbound-webhook deliveries; requires `messaging.manage` on the channel's org (the same permission already lets the caller send as the channel and read every conversation, so this isn't a privilege escalation).
- **`POST /messaging/channels/{channel_id}/signing-secret/rotate`** — generates a **new** secret and returns it once; the previous secret is invalidated immediately. Any consumer still verifying signatures with the old value starts failing verification the instant this returns — there's no overlap/grace window, so coordinate rotation with everyone who checks the signature before calling it.

## WhatsApp onboarding — three ways to connect a number

`POST /messaging/onboarding/whatsapp/...` has three distinct paths depending on who holds the credentials:

- **`connect-ticket`** — mints a 10-minute single-use ticket (JWT-authenticated partner dashboard call) carrying tenant/org/user context, and returns a platform-hosted popup URL. The popup authenticates every later step with the ticket alone, then the flow finishes via `embedded-signup`. Use this to launch the hosted no-code flow, not to onboard a number directly.
- **`embedded-signup`** — completes the Meta Embedded Signup handshake: frontend forwards the `code` (+ `wabaId`, optional `phoneNumberIds`) from `FB.login`, the API exchanges it server-side for a token, subscribes AgenticFlow's Meta App to the WABA, registers every phone, and persists one Channel per phone. Customer never sees a token (Tech Provider flow).
- **`manual`** — customer pastes an access token + WABA id + phone number id directly (from Meta's App Dashboard → WhatsApp → API Setup, or a System User token). The only option for Meta's test number or customers who can't complete Embedded Signup. **API Setup tokens expire in 24h** — use a long-lived System User token for anything production.

Other messaging onboarding endpoints (`/messaging/onboarding/telegram`, `/messaging/onboarding/sms/twilio`, `/messaging/onboarding/email`) are plain BYO-credential connects (bot token / Twilio account / Resend API key + verified sending domain) — see [endpoints.md](endpoints.md) for links.

## Mark invoice paid — `POST /billing/invoices/{invoice_id}/mark-paid`

For **manual-contract (off-Stripe) invoices only** — records a payment that landed outside Stripe and triggers the same ledger credit a Stripe `invoice.paid` webhook would. **Idempotent**: calling it again on an already-paid invoice just returns the unchanged record, no duplicate credit.

- Body is optional: `paidAt` (defaults to now) and a free-text `note` (max 500 chars).
- **Auth is tiered, not just "admin"**: platform admins can mark any invoice; tenant admins can mark invoices owned by their own tenant *or* by any org under that tenant (they're the merchant of record for org manual-contract billing); **org admins are blocked outright** — a 403 here usually means an org-level caller tried this.
- Logs an `ActivityLog` row for audit.
- Related: `GET /billing/invoices/{invoice_id}/json` returns a **frozen** snapshot (issuer/bill-to as they were when issued, not current data) as a raw, unwrapped JSON document (no `{success, data}` envelope) — meant to be saved to a file, not parsed like other responses.

## Audio assets — `/audio-asset`

Org-owned background-sound library, plus platform built-ins.

- **`isSystem: true` sounds are undeletable** (`403`) and always sort first in `GET /audio-asset`. Every org can use them; nobody can delete them.
- **Delete is soft**: the stored object stays (versioned bucket, 30-day recycle bin). Repeated upload/delete cycles accumulate objects — there's no per-org quota today.
- **`DELETE` is blocked (`409`, naming the assistants) only while a SAVED assistant** references the asset as its background sound. An `assetId` passed ad-hoc via `POST /call` `overrides.backgroundSound` (or an inline ephemeral assistant) is invisible to `referenceCount` — deleting an asset used only that way succeeds, and those calls silently run without ambience (`Background audio asset unavailable` in the log) instead of failing.
- **Upload dedupes by content hash**: re-uploading identical bytes returns the existing asset rather than creating a copy. Every upload is decoded twice (structure + the exact call-playback path), so a file that's accepted is guaranteed playable.

## Tenant/org usage — `/usage` vs `/usage/live`

Both `GET /billing/{orgs,tenants}/{id}/usage` and the `/usage/live` sibling report usage aggregates, but from different sources:

- **`/usage`** (and its `/usage/csv` export) is aggregator-backed — pre-rolled, daily. Use it for finance reports and CSV exports, not for "what's my balance right now."
- **`/usage/live`** reads `ledger_transactions` directly, reflecting the last-second debit. Use it for a live-updating dashboard panel.

## Tenant overview & workflow summaries — `null` means unavailable, not zero

`GET /management/tenant/overview`, `.../organizations/{org_id}/workflows/summary` and `.../tenant/workflows/summary` all distinguish "counted zero" from "couldn't count":

- A `null` workflow count (with `available: false`) means Workflows isn't configured for that deployment or the workflow engine couldn't be reached — **not** that the org has zero flows. Zero is reported as an actual `0`.
- `getTenantOverview` carries a `warnings` array — read it before treating the response as complete; a section that failed to build reports `null` there and says why.
- `getTenantWorkflowSummary`'s `totals` sums only the organizations it could count: when `countedCount < organizationCount`, `totals` is a **floor**, not the true total, and uncounted orgs show as `null` in the per-org map. `truncated: true` means the tenant has more orgs than fit in one response — again a floor, not silently dropped.

## Widget brand asset uploads — `upload-logo` / `upload-header-bg` / `upload-launcher-icon` / `upload-reply-avatar`

`POST /widget/admin/widgets/{widget_id}/upload-logo|upload-header-bg|upload-launcher-icon|upload-reply-avatar` do **not** accept the file itself — they share `BrandAssetUploadRequest` (`filename`, `mimeType`, `sizeBytes`, max 10 MiB) and only hand back upload credentials. Three-step flow:

1. `POST` the file's metadata to the matching endpoint → response (`BrandAssetUploadResponse`) carries `presignedPutUrl` (valid until `presignedExpiresAt`) and the future `publicUrl`.
2. `PUT` the raw file bytes to `presignedPutUrl` yourself, before it expires.
3. `PATCH` the widget and set `workspaceLogoUrl` / `headerBackgroundImageUrl` / `launcherIconUrl` / `replyAvatarUrl` to the `publicUrl` from step 1 — the upload endpoint never updates the widget record. `replyAvatarUrl` empty falls back to `workspaceLogoUrl` for the avatar shown next to each reply.

`413`/`415` come back for an oversized or wrong-mimetype request at step 1, before any presigned URL is issued.

## Widget identity token secret — `POST /widget/admin/widgets/{widget_id}/rotate-identity-token-secret`

Signs the visitor identity tokens used to authenticate end users into a widget session. Same call does two different things depending on state:

- **First call** generates the secret — until it exists, identity tokens are refused outright.
- **Later calls rotate** it: the previous secret keeps verifying tokens for **7 more days** (`previousValidUntil` in the response), then stops. There's no way to shorten or extend that grace window.
- `newSecret` is returned **once**, in the response body only — it isn't retrievable afterwards, so store it immediately (mirrors the signing-secret pattern above, but with a 7-day overlap instead of an instant cutover).
- `previousValidUntil` is `null` on the very first call (nothing to grace-period from).

## Conversation hand-off — `assignedToUserId` / `ignoreAssignment` (409 `conversation_assigned`)

When a team member takes a conversation over in the dashboard, `ConversationResponse.assignedToUserId` (+ `assignedToName`) is set and the same field is carried on the `messaging-*` webhook events.

- While assigned, `POST /messaging/messages` with a **non-template** send authenticated by an API key is refused with `409 conversation_assigned` — this stops an automated bot from talking over the human who took over.
- Template sends and sends made from the dashboard itself are **never** refused, assignment or not.
- Pass `ignoreAssignment: true` (default `false`) on the send request to force it through anyway — for automations that must reach the contact regardless of a human takeover.
- `PATCH /messaging/conversations/{conversation_id}` (`ConversationPatchRequest`) can set or clear `assignedToUserId` directly.

## Call recording start time — `CallRecording.startedAt`

`startedAt` on a call's `recording` object (`CallResponse.recording`, same shape in the `end-of-call-report` webhook) is only set when the recording began **mid-call** — e.g. at a transfer into an assistant that records. It's `null` when the recording covers the whole call from the start, so don't treat `null` as "unknown start time."

## Knowledge base search — `POST /knowledge-base/{kbId}/search`

Runs the exact same retrieval the assistant's knowledge-base tool runs during a live call — same embedding, same index, and by default the knowledge base's own `searchConfig` (`topK`, `scoreThreshold`); pass `query`/`topK`/`scoreThreshold` in the body to override per-request. Results come back highest-score-first with full chunk text + source.

- Not a preview of what the assistant *will* say — it's the raw ranked-chunk retrieval. On a real call, the assistant only reads the chunks up to a ~2,000-token budget in this order; a chunk that crosses the budget is shortened and everything after it is dropped. Don't assume the full result list all made it into context on a call.
- `422` if the knowledge base hasn't finished indexing yet (no sources ingested). `404` if `kbId` belongs to a different organization than the caller's.

## Workspace users — `GET /auth/users` / `GET /auth/users/{user_id}`

Read-only lookup of the people who can sign in to a workspace (name, email, status, roles) — inviting, editing and removing users stays dashboard-only. Needs `user.view`.

- **Scope depends on the key type, not on a parameter you control**: an organization API key only ever sees its own organization's members. A tenant API key sees the tenant's own users by default, or — by passing `organizationId` — the members of one of its organizations. An organization key passing `organizationId` for any org other than its own gets `403`, not that org's users.
- `GET /auth/users` includes invited-but-not-yet-accepted users (`status: invited`), not just active ones; filter with `status` (`active`/`invited`/`disabled`) if you only want one state.
- `GET /auth/users/{user_id}`: a tenant key can read any user of its tenant, including organization members; an organization key is limited to its own organization's members (`403` otherwise).

## Tenant settings — `GET /management/tenant/settings`

Read-only; there is no corresponding `PATCH` in the API — changing tenant settings stays dashboard-only, even though `tenant.settings.view` is a real, assignable permission.

- Previously `tenant.settings.view` was grantable and documented but every route behind it was dashboard-only, so a tenant key holding it got `401` everywhere. This endpoint is the first (and currently only) API route that actually honors it.

## Common mistakes

- Guessing field names from memory instead of grepping `openapi.yaml` — schemas here are the source of truth.
- Forgetting the `X-Api-Key` header or using a key from the wrong workspace.
- Sending free-form WhatsApp messages outside the 24h window — pre-flight with the window-check endpoint or use a template.
- Deletes are mostly **soft**-deletes (assistants, tools, KBs, chat sessions, widgets); template deletion on Meta is **irreversible**.
- Treating `GET /call/{callId}/logs` as live-streaming — it is archive-only. Während des Calls kommt `source: pending` zurück; für Live-Monitoring stattdessen die Monitor-Endpunkte nutzen.
- `PATCH /call/{callId}/agent`: `tools` additiv senden statt des kompletten gewünschten Sets — das Feld **ersetzt** die aktive Toolliste vollständig (Ausnahme: KB-Search-Tools bleiben immer erhalten).
- `POST /billing/invoices/{invoice_id}/mark-paid` als Org-Admin aufrufen — schlägt mit 403 fehl; nur Platform- und Tenant-Admins dürfen manuelle Zahlungen bestätigen.
- `PATCH .../templates/{template_id}` mit geändertem `name`/`language` senden, um ein Template umzubenennen — beide Felder sind unveränderlich; stattdessen ein neues Template anlegen. Ein Edit-Versuch während `pending` (in Review) scheitert mit 422.
- `swapOutboundAniDnis` aktivieren und erwarten, dass es Inbound-Calls oder gespeicherte Call-Daten beeinflusst — es vertauscht nur SIP-Header bei Outbound-Calls; Inbound sowie Call-Records/Transcripts bleiben unverändert.
- `POST .../signing-secret/rotate` aufrufen, ohne vorher alle Webhook-Consumer zu informieren — die alte Signatur wird sofort ungültig, es gibt kein Überlappungsfenster.
- `POST .../rotate-identity-token-secret` mit dem Signing-Secret-Verhalten (sofortiger Cutover) verwechseln — hier bleibt das alte Secret noch 7 Tage gültig (`previousValidUntil`); `newSecret` wird trotzdem nur einmal in der Response zurückgegeben.
- Bei WhatsApp-Onboarding ein 24h-API-Setup-Token (aus `manual`) in Produktion einsetzen statt eines langlebigen System-User-Tokens.
- Einen `assetId` löschen, der nur per `POST /call overrides.backgroundSound` referenziert wird, und ein `409` erwarten — `referenceCount` zählt nur gespeicherte Assistants; der Delete geht durch und künftige Calls laufen stumm ohne Ambience.
- Einen `null`-Workflow-/Usage-Count aus den Management-Endpunkten als `0` behandeln — `null` heißt "nicht ermittelbar" (Workflows nicht konfiguriert / Engine nicht erreichbar), nicht "keine Flows".
- `GET .../usage` für ein Live-Dashboard-Panel verwenden und aktuelle Debits erwarten — der Endpoint ist aggregator-backed und hinkt hinterher; dafür `.../usage/live` nutzen.
- `DELETE /management/tenant/organizations/{org_id}` als reversibel behandeln — der Delete kaskadiert und entfernt die Ressourcen der Organisation.
- Den `key` aus `POST .../organizations/{org_id}/api-keys` nicht sofort sichern — das volle Credential wird nur einmal in der Response zurückgegeben.
- Die Rohdatei an `upload-logo`/`upload-header-bg`/`upload-launcher-icon` senden und ein fertiges Bild erwarten — die Endpoints liefern nur Metadaten + presigned URL; Upload per `PUT` und das Setzen des Widget-Felds sind separate Schritte.
- `TransferPlan.message` oder `TransferPlan.timeout` setzen und eine Wirkung erwarten — beide Felder werden ignoriert; die Caller-Ansage kommt aus dem `message` der Destination, das Konsultations-Timeout ist bei warmen Transfers fest 180s (Ringing wird über `dialTimeout` begrenzt).
- Nach einer manuellen Übernahme (`assignedToUserId` gesetzt) weiter automatisiert per API-Key senden und `409 conversation_assigned` übersehen — Template-Sends sind davon ausgenommen; für normale Sends `ignoreAssignment: true` setzen, falls die Automation trotzdem senden soll.
- `recording.startedAt` als fehlend/Fehler interpretieren — `null` heißt nur, dass die Aufnahme den gesamten Call abdeckt; gesetzt ist es nur, wenn die Aufnahme erst bei einem Transfer mitten im Call begann.
- `POST /knowledge-base/{kbId}/search`-Ergebnisse 1:1 als das behandeln, was der Assistant im Call sieht — der Assistant liest die Chunks nur bis zu einem ~2.000-Token-Budget; spätere Treffer der Liste landen nie im Kontext.
- Ein `replaced`/`dropped` Ergebnis von `POST .../guardrails/test` als Beweis für das Live-Verhalten eines Calls nehmen — der Test simuliert immer `enforce`; steht der jeweilige Check beim Assistant auf `monitor`, würde der Satz im echten Call trotzdem gesprochen.
- Annehmen, Guardrails-Zähler in `GET .../guardrails/summary` seien reine Call-Zahlen — die Chat-Session-Zahlen stecken separat im verschachtelten `chat`-Objekt und müssen dort gelesen werden.
- `handoffFirstMessage` oder `handoffModelGeneratedInstruction` auf `""` setzen und erwarten, dass der Assistant beim Handoff schweigt — ein Leerstring löscht nur den Override (Fallback auf `firstMessage`/Standardinstruktion); für Schweigen `handoffFirstMessageMode: assistant-waits-for-user` setzen.
- Nach `DELETE /folders/{folderId}` mit `cascade=false` erwarten, dass die eigenen Items des Folders ungebunden (`folderId: null`) sind — sie landen stattdessen eine Ebene höher (im Parent-Folder bzw. in der Root-Liste); Subfolder werden dabei zu Top-Level-Foldern und behalten ihre Items.
- Beim Löschen der letzten Telefonnummer eines Twilio-Accounts erwarten, dass die geteilte SIP-Credential-Liste mitgelöscht wird — sie wird nur entfernt, wenn sie (Legacy-Fall) nicht von anderen Nummern des Accounts geteilt wird.
- `holdUnchecked: true` setzen und erwarten, dass ein zu langsamer Check einfach wie bisher `failedOpen` zählt — der Satz wird stattdessen zurückgehalten und per Fact-Line ersetzt, gezählt in `held`, nicht in `failedOpen`/`hits`/`replaced`/`dropped`.
- Als Org-API-Key eine fremde `organizationId` an `GET /auth/users` übergeben und eine Nutzerliste erwarten — es kommt `403`; ein Org-Key sieht ausschließlich die eigene Organisation, unabhängig vom Parameter.
- `GET /management/tenant/settings` für Schreibzugriff halten, weil `tenant.settings.view` existiert — die Permission deckt nur dieses Read-Only-GET ab; Änderungen bleiben Dashboard-only.
- `GET /chat/session` mit `?assistantId=a,b` oder `?source=widget,whatsapp` aufrufen und mehrere Treffer erwarten — beide Filter sind jetzt Arrays, aber nur per wiederholtem Query-Parameter (`?assistantId=a&assistantId=b`), nicht komma-separiert.

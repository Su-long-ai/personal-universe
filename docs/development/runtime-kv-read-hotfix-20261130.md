# Runtime KV read-amplification hotfix — 2026-11-30

## Production status

The Cloudflare Worker `personal-universe-runtime-bridge` is serving the tested side-index hotfix.

- previous known production v3: `4bb69c7e-20e3-4fb6-a17c-f648e5476aa0`
- previous v3 bundle SHA-256: `8100ad59651dc63c02fb0429bfd72704f9e2105b4606fb86c6860c9aff659f5e`
- hotfix bundle SHA-256: `df82f166b3d88dda5f3037def953384b8b5a9d83bb3ec38dbbcf95e566c37d16`
- first hotfix version promoted: `5eb0e901-48c2-4c5d-ae37-4017dc401a46`
- current production version after a concurrent re-upload: `0f627e1e-6ec2-4c82-b07e-e470e30529ec`
- the current production module downloaded from Cloudflare hashes exactly to the hotfix SHA above.
- Scheduler `mutateFrontier` bytes are unchanged from v3; SHA-256:
  `5546aff62157a92fc5b2a7a44860b5e79632ab0e081bb4ae8aece7e0a644ee91`.

The concurrent uploader used a generic `runtime-bridge-upload-*` annotation. Therefore the downloaded module hash, not the annotation label, is the authoritative production verification.

## Root cause

Production v3 projected the event inbox by listing every `event:<project>:*` key and then fetching every event payload.

Before the hotfix:

1. `listPendingEvents()` listed all event keys and performed one KV read for every event, while returning at most 20.
2. `countPendingEvents()` called `listPendingEvents()`; once pending events reached 20, it listed and fetched the whole inbox a second time.
3. At roughly 462 event receipts, one `get_project_state` cost roughly 462 event-payload reads and one `get_runtime_status` roughly 924 event-payload reads, excluding unrelated bounded reads.
4. A scheduler snapshot reading both state and status therefore amplified one logical observation into roughly 1.3k–1.4k KV reads. This matches the observed 96.25k/100k daily free-tier read usage.

## Fix

The hotfix adds a side index:

`event-index:<project>:<receipt_id>`

Its value is a constant marker and KV key metadata stores:

`{"v":1,"status":"pending|consumed","received_at":"ISO-8601"}`

Readers list the event keys and side-index keys, classify indexed events from metadata, and fetch only payloads that must actually be returned. Any legacy or unindexed receipt falls back to the original payload path, so partially migrated data is safe.

New event writes and pending-to-consumed transitions update the original event plus its side index. If side-index maintenance fails, the index entry is removed best-effort so subsequent reads fail safe to the original event payload.

Scheduler claim, fencing, attach, renew, `nudge_scheduler`, and `quiesce_scheduler` logic is byte-identical to the prior production v3.

## Migration evidence

The migration added side-index keys only; it did not rewrite historical event receipts.

Final List-only verification:

- event keys: 463
- side-index keys: 463
- missing side index: 0
- orphan side index: 0
- invalid metadata: 0
- pending: 418
- consumed: 45

One event arrived during migration and the live hotfix indexed it automatically.

## Behavioral verification

The exact final production candidate passed Workerd/Miniflare coverage for:

- fully indexed inbox,
- fully legacy inbox,
- partially migrated mixed inbox,
- new event write creating the index,
- acknowledgement changing index status from pending to consumed.

A later Cloudflare production download matched the tested candidate exactly by SHA-256.

After deployment, `get_runtime_status(personal-universe)` returned pending count 418. The duplicate legacy `task.available` subscription was removed with the official `events/unsubscribe` method. The sole remaining subscription is `sub_aaa0cdc56dcd4c49cee174c6d10bde9c`.

## Expected steady-state cost

At the observed inbox size:

- old `get_project_state`: O(N), about 463 event payload reads;
- new `get_project_state`: at most the returned pending window, normally <=20 event payload reads when the index is complete;
- old `get_runtime_status`: about 2N, around 926 event payload reads;
- new `get_runtime_status`: 0 event payload reads for the pending count when the side index is complete.

KV List operations remain, so the Scheduler must stay event-driven rather than using state/status as a heartbeat loop.

## Source / rollback

`runtime-kv-read-hotfix-20261130.patch` records the source-level change against the exact staged v1.7.15 business-logic baseline used to derive the serving bundle. Do not apply it blindly to an older runtime snapshot; reconcile against the actual serving source/bundle first.

Rolling back Worker code does not require deleting `event-index:*` keys. Old code ignores them, so keeping the index is safe.

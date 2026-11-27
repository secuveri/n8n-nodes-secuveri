# n8n-nodes-secuveri

[secuveri](https://secuveri.com) for [n8n](https://n8n.io): identity verification, AML screening and block lists.

- **secuveri** node: create a verification link (optionally sent by email or SMS), get one or many finished verifications, screen a person against sanctions lists and PEPs, add to a block or allow list.
- **secuveri Trigger**: starts a workflow when a verification finishes (any outcome, approved, or declined), needs review or expires. It subscribes a webhook when the workflow is activated and checks every delivery's signature.

## Install

In n8n: **Settings > Community nodes > Install**, package `n8n-nodes-secuveri`.

## Credentials

Create an organization API key in the [secuveri dashboard](https://app.secuveri.com) under **Settings > API keys** and paste it into the **secuveri API** credential. A `sk_test_` key works in the sandbox: no real people, no charges, and sandbox sessions can be finished at once with a chosen outcome. Use a live key only for production.

Tick the scopes for the operations your workflows use:

| Operation | API call | Scope (label in the dashboard) |
| --- | --- | --- |
| Verification > Create Link | `POST /v1/sessions` | `sessions:write` (*Create sessions*) |
| Workflow dropdown (Create Link and Trigger) | `GET /v1/workflows` | `sessions:write` (*Create sessions*) |
| Verification > Get, Get Many | `GET /v1/verifications` | `results:read` (*Read results*) |
| AML Screening > Screen | `POST /v1/aml/screen` | `aml:screen` (*AML screening*), charged per screening |
| List Entry > Add | `POST /v1/lists` | `lists:write` (*Change lists*) |
| secuveri Trigger | `POST/GET/DELETE /v1/webhooks` | `webhooks:manage` (*Manage webhooks*) |

A call without the scope it needs fails with `403`.

## Example: send a verification link and act on the result

Two workflows: one starts the verification, the other reacts when it ends.

### 1. Create the link

Add the **secuveri** node with **Resource** *Verification* and **Operation** *Create Link*:

| Parameter | Example | Meaning |
| --- | --- | --- |
| Workflow Name or ID | *KYC onboarding* | A published secuveri workflow: which checks the person goes through. |
| Additional Fields > Email | `{{ $json.email }}` | Prefills the email step. Needed when the link is sent by email. |
| Additional Fields > Send the Link | *By Email* | secuveri sends the link itself. Leave it out to send the `url` yourself. |
| Additional Fields > Your Reference | `{{ $json.crm_id }}` | Your ID for the person. It comes back in every result and trigger event. |
| Additional Fields > Language | *German* | Language of the verification pages and the email. |
| Additional Fields > Return URL | `https://example.com/thanks` | Where the person lands at the end. |

The node outputs the new session:

```json
{
  "session_id": "3f1c2a9e-6b7d-4e21-9a0f-2c8d5e7b1a44",
  "verification_id": "VRF-8CAF1DB6",
  "status": "CREATED",
  "created_at": "2026-11-27T09:14:03.512Z",
  "url": "https://verify.secuveri.com/verification/VRF-8CAF1DB6?t=…",
  "session_token": "…",
  "link_sent": { "channel": "email", "status": "queued" },
  "reused": false
}
```

`url` is the hosted link to give the person, for example in your own email or chat message. `link_sent.status` is `queued` when secuveri accepted the email or SMS for delivery. `reused: true` means an unfinished session for the same reference and workflow was returned instead of a new one, so a retried workflow does not create duplicates. Store `verification_id` if you want to look the result up later.

### 2. React to the result

In a second workflow, add the **secuveri Trigger**:

- **Event** picks which webhook events start the workflow:
  - *Verification Finished*: the verification ended automatically, or a reviewer decided it (`verification.completed`, `verification.reviewed`). Verifications still waiting for review are skipped.
  - *Verification Needs Review*: it was held for a person on your team to decide (`verification.review_required`).
  - *Verification Expired*: the person did not finish in time (`verification.expired`).
- **Outcome** (only for *Verification Finished*) filters by verdict: *Any*, *Approved* (verdict `APPROVED`), or *Declined or Failed* (every other verdict, including failed checks).
- **Workflow Name or ID** limits the trigger to verifications of one secuveri workflow. *Any Workflow* takes them all.

When you activate the n8n workflow, the trigger subscribes its webhook URL in secuveri and keeps the signing secret. Each delivery's `secuveri-signature` header is checked; unsigned, altered or older-than-five-minutes deliveries are ignored. Deactivating the workflow removes the subscription.

Each event becomes one item:

```json
{
  "id": "9d4e7a12-5c3b-4f8e-a1d0-6b2c8e4f7a93",
  "event_type": "verification.completed",
  "created_at": "2026-11-27T09:21:47.090Z",
  "verification_id": "VRF-8CAF1DB6",
  "session_id": "3f1c2a9e-6b7d-4e21-9a0f-2c8d5e7b1a44",
  "workflow_id": "0b8f4f5e-3c2a-4d1b-9e7f-6a5c4b3d2e1f",
  "vendor_data": "crm-10442",
  "metadata": null,
  "status": "COMPLETE",
  "verdict": "APPROVED",
  "manual_override": false,
  "identification_method": "nfc",
  "test": false
}
```

Match the person with `vendor_data`, then for example update the CRM record, or route *Declined or Failed* to a review queue. `id` stays the same when secuveri retries a delivery, so you can use it to drop duplicates. Events carry no personal data; use **Verification > Get** with the `verification_id` for the stored summary (status, verdict, reason and times).

## Other operations

- **Verification > Get Many**: finished verifications, newest first, up to 100. Filter by status (*Finished*, *Failed*, *Needs Review*, *Check Error*, *Expired*) or by your reference.
- **AML Screening > Screen**: a full name, optionally date of birth (`YYYY-MM-DD`), three-letter nationality and whether to include PEPs. Returns `state` (`CLEAR` or `POSSIBLE_MATCH`) with the `hits` per list (SECO, EU, UN, OFAC, UK, PEP) and a `signed_result`. Charged per screening.
- **List Entry > Add**: puts an email, phone, IP address or range, two-letter country or your reference on the block or allow list, with an optional reason and expiry. A blocked value declines a verification that presents it; an allowed one skips the velocity, IP-country and risky-contact holds.

All nodes can also run as tools for the n8n AI Agent.

## Links

- API reference: https://app.secuveri.com/docs
- Support: hello@secuveri.com

## Develop

```sh
npm install
npm run build && npm run lint && npm test
```

Releases are published from GitHub Actions with npm provenance, which n8n requires for verified nodes: bump `version` in `package.json`, then push a tag `v<version>` (for example `v0.1.0`). Then submit the package in the n8n Creator Portal for verification.

MIT licence.

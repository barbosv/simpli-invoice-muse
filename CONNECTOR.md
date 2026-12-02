# Simpli Invoice

- `custom.simpli-invoice` connects Muse to Simpli Invoice through its hosted MCP server at `https://simpli-invoice-mcp.simplitica.co/mcp`.

- It authenticates with the registered `oauth2_code` credential and calls only `simpli-invoice-mcp.simplitica.co`.

- The server is `simplitica-cloud-tools` version 1.0.0 and runs against the `chatgpt-d1-production` production database.

- Helpers live in `~/workspace/custom-connectors/custom.simpli-invoice/bin/`.

- `mcp_client.py` lists tools and calls them over Streamable HTTP with the registered credential.

## Connect

- The connection was registered with `credentials.request_api_access` and these details. Reuse them to reconnect.

```json
{
  "provider": "simpli-invoice",
  "auth_scheme": "oauth2_code",
  "issuer_domain": "dev-i8usug5fp48kepvr.us.auth0.com",
  "authorization_url": "https://dev-i8usug5fp48kepvr.us.auth0.com/authorize",
  "token_url": "https://dev-i8usug5fp48kepvr.us.auth0.com/oauth/token",
  "token_endpoint_auth_method": "none",
  "scopes": "cloud:access offline_access",
  "resource": "https://simpli-invoice-mcp.simplitica.co/mcp",
  "revoke_url": "https://dev-i8usug5fp48kepvr.us.auth0.com/oauth/revoke",
  "api_hosts": ["simpli-invoice-mcp.simplitica.co"]
}
```

- Production is the default. Reconnect any existing development registration with the production `resource` and `api_hosts` above, and update the installed helper to the production endpoint. Keep the issuer unchanged: this Auth0 tenant also serves production.

- There is no `registration_url` because dynamic client registration is disabled on the Auth0 tenant, so the Muse client is pre-registered in the Auth0 dashboard instead.

- The public Auth0 Muse client is `tpc_syqDJoVehDrSc7LnLpamE4`. Its Muse callback (`https://agent.meta.ai/api/hatch/oauth/callback`) is already configured by the maintainer. Installers do not need Auth0 dashboard access. If Muse displays a different callback or Auth0 reports a callback mismatch, contact support rather than creating a client or changing the issuer.

- Muse is a public OAuth client: enter only the client ID above in credential capture, with no client secret. Use Authorization Code with PKCE S256 and the Refresh Token grant. The client ID is public and may ship in this repository.

- After migrating from `client_secret_post`, call `credentials.request_api_access` with the Connect JSON above and `"reconnect": true` to replace the old registration. Confirm that capture accepts the client ID without a secret, then prove access with `get_business_context`. If capture requires a secret despite `"token_endpoint_auth_method": "none"`, report that Muse limitation; do not switch Auth0 back to confidential authentication.

- Before the first change in a conversation, prove access with a harmless read.

```text
python3 ~/workspace/custom-connectors/custom.simpli-invoice/bin/mcp_client.py call-tool --name get_business_context --arguments-file <path-to-json>
```

- Write the arguments as one JSON object in a workspace file. Keep credentials out of that file.

## Credentials

- The registered connection holds the credential. Helpers import `/opt/muse/skills/custom-connector-setup/bin/dynamic_credentials.py`, which returns an `hsurr:` surrogate and places it where the provider reads the key. Muse swaps in the real credential only on an approved request to a registered host.

- Never put a key, token, password or cookie in this doc, a helper, a command argument, an environment variable or a log. Never ask the user to paste one in chat.

- Keep redirects disabled on authenticated requests.

- On a 401 or 403, check the request first. Confirm that the helper attached the credential, that the host is registered and that the placement and scopes match. A Cloudflare 403 with error 1010 means the helper sent Python's default User-Agent; keep the browser User-Agent from `mcp_client.py`.

- Only when a request that carried the credential is still rejected, call `credentials.request_api_access` with the details above and `"reconnect": true`.

## Read business context

- `get_business_context` reads the current business profile and the business-local date. Use it to prove access and to get the profile revision before you draft.

```text
python3 ~/workspace/custom-connectors/custom.simpli-invoice/bin/mcp_client.py call-tool --name get_business_context --arguments-file <path-to-json>
```

```json
{}
```

- The call takes no arguments and returns the business profile with its revision plus today in the business timezone.

## Manage the business profile

- `set_business_profile` creates or replaces the business profile. This is a write that applies immediately with no native review step — get the user's approval in chat first.

```text
python3 ~/workspace/custom-connectors/custom.simpli-invoice/bin/mcp_client.py call-tool --name set_business_profile --arguments-file <path-to-json>
```

```json
{
  "operationKey": "<unique-key>",
  "expectedRevision": 0,
  "value": {
    "businessName": "<name>",
    "addressLines": ["<line>"],
    "phone": null,
    "email": null,
    "website": null,
    "tax": {
      "enabled": false,
      "ratePercent": "0",
      "label": "Tax"
    },
    "paymentTermsSummary": null,
    "timezone": "America/New_York"
  }
}
```

- Pass `expectedRevision` 0 to create a profile and the current revision to replace one.

- Use a fresh operation key for each call so a retry cannot apply the change twice.

- The call returns the saved profile with its new revision. Keep that revision for the next write.

## Search customers

- `search_customers` searches owned customers with a bounded page. Use it before you create a document so you never guess a customer ID.

```text
python3 ~/workspace/custom-connectors/custom.simpli-invoice/bin/mcp_client.py call-tool --name search_customers --arguments-file <path-to-json>
```

```json
{
  "query": "<name or contact text>",
  "limit": 20
}
```

- The limit runs from 1 to 100. Pass `afterId` from the last result to fetch the next page.

- `get_customer` reads one owned customer by ID. Pass the ID from a search result.

```text
python3 ~/workspace/custom-connectors/custom.simpli-invoice/bin/mcp_client.py call-tool --name get_customer --arguments-file <path-to-json>
```

```json
{
  "id": "<customer-id>"
}
```

- The call returns the customer with its revision, contact details, billing address lines, and saved job sites. Keep the revision for document calls.

- `create_customer` persists a new customer. This is a write and it needs the user's approval first.

```text
python3 ~/workspace/custom-connectors/custom.simpli-invoice/bin/mcp_client.py call-tool --name create_customer --arguments-file <path-to-json>
```

```json
{
  "operationKey": "<unique-key>",
  "expectedRevision": 0,
  "value": {
    "name": "<name>",
    "email": null,
    "phone": null,
    "savedJobSites": []
  }
}
```

- Name is required. `billingAddressLines` is optional — omit it or pass `[]` when unknown. Do not ask the user for a billing address just to create a customer or draft.

- `search_saved_rates` searches owned saved rates with a bounded page. Use it to reuse a rate the user already saved.

```text
python3 ~/workspace/custom-connectors/custom.simpli-invoice/bin/mcp_client.py call-tool --name search_saved_rates --arguments-file <path-to-json>
```

```json
{
  "query": "<rate text>",
  "limit": 20
}
```

- The limit runs from 1 to 100. Pass `afterId` from the last result to fetch the next page.

- `get_pricing_guidance` returns advisory pricing options from limited owned data. Market guidance is unavailable.

```text
python3 ~/workspace/custom-connectors/custom.simpli-invoice/bin/mcp_client.py call-tool --name get_pricing_guidance --arguments-file <path-to-json>
```

```json
{
  "query": "<work description>",
  "unit": "each",
  "kind": "service",
  "limit": 10
}
```

- The unit is one of `each`, `hour`, `day`, `sq_ft`, `linear_ft`, `cu_yd`, `lb`, `gal`, or `job`.

- The kind is one of `service`, `labor`, `materials`, `fee`, or `other`.

- The limit runs from 1 to 20.

## List documents

- `list_documents` lists owned documents with filters and unpaid totals. Use it before you update a document so you have its current revision.

```text
python3 ~/workspace/custom-connectors/custom.simpli-invoice/bin/mcp_client.py call-tool --name list_documents --arguments-file <path-to-json>
```

```json
{
  "limit": 20
}
```

- Filter with `state`, `documentType`, `customerId`, `dueBefore`, `dueAfter`, or `overdue`.

- The state is one of `draft`, `finalized`, `sent`, or `paid`.

- The document type is one of `invoice` or `estimate`.

- `overdue` returns receivable invoices only (`finalized` or `sent`) whose due date is before the business-local today. Drafts and estimates are never overdue.

- The limit runs from 1 to 100. Pass `afterId` from the last result to fetch the next page.

- The call returns document summaries plus totals over the full filter match (stable across pages). `count` is every matching document. `unpaidCount` and `unpaidTotal` sum only receivable invoices (`finalized` or `sent`) inside that match — drafts, estimates, and paid invoices are excluded from unpaid.

- Treat the server totals as authoritative and never recompute money yourself.

- `get_document` reads one owned document by ID.

```text
python3 ~/workspace/custom-connectors/custom.simpli-invoice/bin/mcp_client.py call-tool --name get_document --arguments-file <path-to-json>
```

```json
{
  "id": "<document-id>"
}
```

- The call returns the full document with its revision, lines, and totals. Keep the revision for update calls.

## Preview, create, update, and convert documents

- `preview_document` calculates an unsaved draft preview without allocating a number. Use it to check totals before you create a draft.

```text
python3 ~/workspace/custom-connectors/custom.simpli-invoice/bin/mcp_client.py call-tool --name preview_document --arguments-file <path-to-json>
```

```json
{
  "businessRevision": 1,
  "customerId": "<customer-id>",
  "customerRevision": 1,
  "input": {
    "documentType": "invoice",
    "issueDate": "2026-11-23",
    "serviceDate": null,
    "dueDate": "2026-12-23",
    "title": "<title>",
    "notes": null,
    "paymentTermsSummary": null,
    "jobSiteId": null,
    "lines": [
      {
        "title": "<line title>",
        "detail": null,
        "quantity": "1",
        "unitPrice": "100.00",
        "unit": "each",
        "kind": "service"
      }
    ],
    "discountAmount": "0"
  }
}
```

- Pass the current business revision and the current customer revision from their read calls.

- The document type is one of `invoice` or `estimate` and the lines list holds 1 to 200 lines.

- The call returns the calculated preview with its totals and no document number.

- `create_document` persists a numbered draft that requires native review. This is a write and it needs the user's approval first.

```text
python3 ~/workspace/custom-connectors/custom.simpli-invoice/bin/mcp_client.py call-tool --name create_document --arguments-file <path-to-json>
```

- Use the same arguments as `preview_document` plus an `operationKey`.

- Use a fresh operation key for each call so a retry cannot create a duplicate draft.

- The call returns the created draft with its ID, number, revision, and totals.

- `update_document` persists changes to a draft that requires native review. This is a write and it needs the user's approval first.

```text
python3 ~/workspace/custom-connectors/custom.simpli-invoice/bin/mcp_client.py call-tool --name update_document --arguments-file <path-to-json>
```

```json
{
  "operationKey": "<unique-key>",
  "id": "<document-id>",
  "expectedRevision": 1,
  "patch": {
    "title": "<new title>"
  }
}
```

- Pass the current document revision from a read call. A stale revision fails with `revision_conflict`.

- The patch can change the title, dates, notes, payment terms, job site, lines, discount, or customer selection.

- `convert_estimate_to_invoice` persists an invoice draft from an estimate that requires native review. This is a write and it needs the user's approval first.

```text
python3 ~/workspace/custom-connectors/custom.simpli-invoice/bin/mcp_client.py call-tool --name convert_estimate_to_invoice --arguments-file <path-to-json>
```

```json
{
  "operationKey": "<unique-key>",
  "id": "<estimate-id>",
  "expectedRevision": 1,
  "issueDate": "2026-11-23",
  "dueDate": "2026-12-23"
}
```

- Pass the current estimate revision from a read call. A stale revision fails with `revision_conflict`.

- The call returns the new invoice draft with its ID, number, revision, and totals.

## Open in app

- `open_in_app` returns a single https link for native review in Simpli Invoice. Show that exact link to the user as a normal link.

```text
python3 ~/workspace/custom-connectors/custom.simpli-invoice/bin/mcp_client.py call-tool --name open_in_app --arguments-file <path-to-json>
```

```json
{
  "id": "<document-id>"
}
```

- The call returns the document ID, its revision, the https URL, and `requiresNativeReview` set to true.

- Never invent or substitute a custom-scheme link. This tool does not launch the app by itself.

- Every draft needs review in the iPhone app before it can be sent.

## Recover from errors

- The server returns `invalid_input` when the arguments fail validation. Check the required fields and the value types and try again with corrected arguments.

- The server returns `not_authorized` when the credential is missing or rejected. Check the request first and reconnect only when a request that carried the credential is still rejected.

- The server returns `not_ready` when the cloud record is not ready. Read the business context first and confirm the profile exists before you retry.

- The server returns `entitlement_required` when the account lacks the entitlement. Tell the user and stop.

- The server returns `revision_conflict` when the expected revision is stale. Read the current record and retry with its revision.

- The server returns `operation_conflict` when the operation key was already used with different arguments. Read the existing result or use a new operation key for a new change.

- The server returns `not_found` when the ID does not exist in the cloud. Search again and confirm the ID before you retry.

- The server returns `resync_required` when the stored state is stale. Read the current record before you try again.

- The server returns `storage_unavailable` when the server store failed. Wait and retry a read first to see whether the change already landed.

- The server returns `invalid_configuration` when the server configuration is wrong. Tell the user and stop.

- The server returns `number_collision` when the document number collided. Retry the create with a fresh operation key.

- The server returns `numbering_exhausted` when no document numbers remain. Tell the user and stop.

- After a failed or timed-out change, check the current state with a read before trying again, because the first request may have completed.

## Limits

- Only documents and customers created through this connector or through ChatGPT are visible. The phone's local invoices and customers never appear.

- There is no upload or sync from the phone in this version.

- Never send an invoice or collect a payment through this connector.

- Never delete anything through this connector.

- Never change a finalized invoice total or finalize an invoice through this connector.

- Never generate a PDF or save rates automatically through this connector.

- Muse uses `cloud:access offline_access` so it can refresh; ChatGPT MCP stays access-only (no `offline_access`). After a revoke then re-approve, a surviving Muse refresh grant can re-bind the live epoch — rotate or shorten refresh lifetime if that is unacceptable.

- Before connecting Muse, enroll the physical iPhone and enable **Settings → Connect → Connect to Agents** using the same Apple or Google account. This unified switch approves the supported integrations needed for cloud drafts and native review.

- Production secretless OAuth reconnection succeeded for an existing enrolled user on November 30, 2026. Fresh-user installation and enrollment still require a separate end-to-end check.

- The end-to-end draft flow has not been independently verified for a fresh user. If Settings → Connect is absent from the installed iPhone release, wait for a Connect-enabled release before installing.

## Related skills

- [Simpli Invoice](~/workspace/custom-skills/simpli-invoice/SKILL.md)

- Use `muse.skill_search` to find other skills and `muse.connector_search` to find other connectors.

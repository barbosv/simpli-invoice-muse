# Simpli Invoice for Muse

Connect Muse to your Simpli Invoice cloud account to read business context, find customers, check unpaid totals, and prepare invoice or estimate drafts for review on your iPhone.

## Requirements

- A physical iPhone with a Simpli Invoice release that includes **Settings → Connect**. Version 2.1 does not include this setup; if Connect is missing, wait for the Connect-enabled App Store release.
- An active Simpli Invoice subscription and a Muse account with custom connector support.
- The same Apple or Google account in Simpli Invoice and Muse.

## 1. Prepare your iPhone

Open **Simpli Invoice → Settings → Connect**, sign in with Apple or Google, register the iPhone, and turn on **Connect to Agents**. Complete this before connecting Muse. This grants access to your own cloud account only.

## 2. Install the files in Muse

There is no marketplace or one-click install. Download this repository, then copy these files into your own Muse workspace (the `~` paths below refer to Muse’s workspace, not your Mac):

| Repository file | Muse workspace destination |
| --- | --- |
| `simpli-invoice/SKILL.md` | `~/workspace/custom-skills/simpli-invoice/SKILL.md` |
| `simpli-invoice/skill.yaml` | `~/workspace/custom-skills/simpli-invoice/skill.yaml` |
| `CONNECTOR.md` | `~/workspace/custom-connectors/custom.simpli-invoice/CONNECTOR.md` |
| `simpli-invoice/bin/mcp_client.py` | `~/workspace/custom-connectors/custom.simpli-invoice/bin/mcp_client.py` |

You can give Muse the repository link and ask it to install these files using its Custom Connectors and MCPs setup workflow. The helper uses Muse’s built-in credential surrogate support; it is intended to run inside Muse.

## 3. Connect your account

Ask Muse to register the OAuth connection using the **Connect** JSON in `CONNECTOR.md`. Enter this public client ID when requested:

```text
tpc_syqDJoVehDrSc7LnLpamE4
```

Use **no client secret**. Authorization Code with PKCE **S256** is required. Sign in with the same Apple or Google account used on the iPhone.

The production MCP endpoint and OAuth resource are both `https://simpli-invoice-mcp.simplitica.co/mcp`. The issuer is `https://dev-i8usug5fp48kepvr.us.auth0.com/`; its name contains `dev`, but this tenant also authenticates production. Do not change the issuer or create another Auth0 application.

For an existing development or secret-based registration, ask Muse to reconnect using the current Connect JSON and `"reconnect": true`. Update the installed helper too.

## 4. Verify with a read

Ask Muse: **“Read my Simpli Invoice business context without changing anything.”** It should call `get_business_context`. If you have not configured a business profile, follow its setup instructions and explicitly approve any profile write.

After that, request a draft and review it in the iPhone app before sending. Muse must show you the customer, line items, prices, total, and due date and get your agreement before creating a draft.

## Limits

The connector reads cloud records created through supported agents. It does not expose invoices stored only on your phone. It cannot send invoices, collect payments, delete records, finalize invoices, change finalized totals, generate PDFs, or automatically save rates. Business-profile and customer writes apply immediately and require your approval.

## Troubleshooting

- **Cloud connection inactive:** finish phone registration and Connect to Agents using the same sign-in account. Confirm you installed the production files.
- **Cloud connection unavailable:** contact support; this indicates a service lookup failure. Do not add a client secret.
- **HTTP 403 from Cloudflare (error 1010):** reinstall `simpli-invoice/bin/mcp_client.py` from this repository. Production blocks Python's default urllib User-Agent; the published helper sends a browser User-Agent.
- **Secret required:** ensure the registration uses `token_endpoint_auth_method: none`; if Muse still insists, report the capture limitation.
- **Missing Connect screen:** install the Connect-enabled App Store release when available. Installing the plugin alone cannot enroll your account.

Setup and support: https://simplitica.co/simpli-invoice/mcp

## Verification status

Production secretless OAuth was successfully reconnected by an existing enrolled user on November 30, 2026. A fresh-user installation and enrollment still needs a separate end-to-end check. No claim is made that a new customer’s complete flow has been verified.

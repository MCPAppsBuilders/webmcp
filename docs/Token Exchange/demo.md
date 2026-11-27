# Checking a shipment after the tab closes

A customer has an existing web session and an order named `A1042`. They authorize their agent to check shipping status later. The demonstration succeeds when the agent obtains the status from a remote MCP server after the merchant tab is closed. It should be possible to see which system made each authorization decision. This is the implementation brief for the planned demo.

## Setup

| Component | Example configuration |
| --- | --- |
| Merchant website and subject-token issuer | `https://shop.example`. Two synthetic customer accounts own different orders. A first-party cookie identifies the signed-in account. The site's login can be independent of OAuth. |
| Agent runtime | Can invoke the website's registered WebMCP tool and deliver the full result to its MCP client internally. Show only an operation status to the model. |
| MCP client inside the agent | Server-side client `order-agent`, registered at `https://auth.example` with its own credential. Its client authentication secret or private key stays in that backend. |
| Authorization server | Trusts the merchant issuer, validates its purpose-specific assertion and consumes its issuance record. Advertises the exchange grant. For the demo, a subject token lives for 60 seconds, is redeemable once and grants at most `orders:read` for one resource. |
| Remote MCP server | Canonical resource `https://mcp.example/mcp`. Exposes an order-status tool, validates the access token's target and scope, and checks ownership of the requested order. |

Use a controlled HTTPS environment and test accounts when implementing the demo. The example origins and credential placeholders in this folder are illustrative. The [protocol notes](protocol.md) give the tool fields, trust checks and token request.

## Walkthrough

1. Sign in as the owner of order `A1042`. Establish the remote MCP endpoint independently and let the client validate its protected resource and authorization server metadata.
2. Ask the agent to check the order's shipping status after the tab closes. Its runtime invokes `oauth_prepare_token_exchange` with the verified resource, authorization server issuer, intended client and `orders:read`.
3. The website identifies the current customer and presents a scoped approval for the demo client to read that customer's orders. On approval it issues a short-lived subject token. The runtime hands the credential to its own MCP client.
4. The MCP client authenticates at the token endpoint and exchanges the subject token for a resource-specific access token. The authorization server validates the issuer, user mapping, grant, target and client binding, then consumes the issuance record.
5. Close the merchant tab. Before the access token expires, use the MCP client to call the server's order-status tool for `A1042`. Display the fixture's shipment status to the user.
6. Capture the observable results with a request correlation ID, the target resource, approved scope, decision and HTTP or protocol outcome. Check the model transcript and logs for credential exposure using test-only values.

## Acceptance checks

| Case | Expected observation |
| --- | --- |
| Approved customer and correct client | The MCP server returns the fixture's shipping status after the tab closes. The request uses the access token and succeeds without a request to the merchant page. |
| User declines or the website session has ended before issuance | The site returns no subject token. No exchange occurs. |
| A different authenticated client presents the subject token | The authorization server refuses the request because the grant names a different redeemer. |
| Changed target or expanded permissions | No token grants the unapproved resource or broader permissions. The demo rejects the mismatched request. |
| Expired subject token, untrusted issuer or wrong recipient | The authorization server rejects the input. The resource receives no usable access token. |
| Two simultaneous redemptions of the same subject token | Exactly one exchange succeeds. Retrying a consumed input yields no second access token. |
| Website subject token is sent directly to the MCP resource | The resource rejects that credential. |
| Correct access token, another customer's order | The resource withholds the other customer's order, including when the requested scope is valid. |
| Missing host-side credential routing | Flag the missing capability before preparing a secret for the agent. Inspect model input and ordinary telemetry for absence of either token. |

Closing a tab is the condition the demo demonstrates. Account logout, offline access, refresh tokens and application-state transfer each require an explicit policy beyond this scenario.

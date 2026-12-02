# Demo: checking a shipment from a signed-in site

A shopper has order `A1042` on a merchant site. The agent is already on the site with an authenticated session, and it has discovered the merchant's remote MCP endpoint. The shipment status should be obtainable after the merchant tab closes.

Use a site fixture with a session cookie to represent an existing login, a developer-implemented WebMCP handler and a test MCP service that supports the ID-JAG flow described by [MCP ext-auth](https://github.com/modelcontextprotocol/ext-auth/blob/main/specification/stable/enterprise-managed-authorization/2026-07-28/enterprise-managed-authorization.mdx). The fixture may use a trusted test issuer and a pre-registered MCP client to exercise redemption. The issuer integration is a fixture choice. The primitive should also work with a handler backed by a different site login implementation.

## Walkthrough

1. Start on the signed-in site and confirm the agent already has the remote MCP resource. Identify its resource authorization server and check its ID-JAG profile support.
2. Ask the agent to track order `A1042`. It invokes the proposed WebMCP primitive for the resource and the read-only permission. The site's handler uses the session and begins the authorization flow.
3. Complete any interaction requested by the handler. Verify that the host's authorization component obtains an ID-JAG intended for this MCP client and target authorization server. The handler integration decides how to obtain it. See the [primitive boundary](protocol.md).
4. Have the MCP client redeem the ID-JAG with the JWT bearer grant and receive an access token for the MCP resource. Close the site tab.
5. Call the MCP order-status tool and verify that it returns the fixture's shipment status. Use trace events with a correlation ID and record the actor, stage and outcome without logging credential values.

## Acceptance checks

| Case | Expected observation |
| --- | --- |
| Valid session, known target and authorized user | The site handler starts authorization. The client's ID-JAG is redeemed and the shipment check succeeds after the tab closes. |
| Site session expired or authorization declined | The handler reports the appropriate outcome. The client gets no access token through that attempt. |
| The target lacks ID-JAG support | The host reports that the ID-JAG path is unavailable. It sends no grant to an unverified endpoint. |
| Wrong grant audience, untrusted issuer, expired ID-JAG or wrong MCP client | The resource authorization server refuses redemption. |
| Valid MCP access token and another shopper's order | The MCP resource withholds that order's status. |
| Inspect the primitive's model-visible result and ordinary telemetry | No cookies, vault credentials, identity assertions, ID-JAGs or access tokens appear. |

This demo begins after website login and service discovery. It tests authorization for a new MCP call within the issued access token's lifetime.

# Checking a shipment after the tab closes with ID-JAG

This is the implementation brief for the planned demo. Set up one synthetic shopper who owns order `A1042` and a second shopper who owns a different order. Use the fixed HTTPS origins and client registrations in the [protocol notes](protocol.md). Give the shopper a first-party storefront session established through the demo OIDC IdP so the later OIDC flow can reuse the IdP's login.

## Walkthrough

1. Open `A1042` in the storefront. Ask the agent to check its shipping status after the tab closes.
2. The agent calls the storefront's `prepare_shipment_access` WebMCP tool. Show which registered agent will receive read access to which service. Approve the request and verify that the tool returns a request reference.
3. Start the OIDC authorization-code flow for the agent client using the existing IdP session. The IdP binds the approved request to that session and client. The backend receives the ID token addressed to the agent's IdP client registration.
4. Exchange the ID token at the IdP for an ID-JAG. Redeem the ID-JAG at the resource authorization server for an MCP access token. Show the stages and decisions in the demo UI or logs using a correlation ID. Keep the token values and client credentials on the backend.
5. Close the storefront tab. Trigger the queued shipment check before the access token expires. Verify that the MCP resource returns the order status without a call to the storefront or the browser.
6. In a separate run, try the resource server's ordinary OAuth authorization-code flow with PKCE if it can reuse the same login. Record which interactions and approval decisions each path requires.

## Acceptance checks

| Case | Expected observation |
| --- | --- |
| Valid approval and existing IdP session | The agent obtains the ID token for its own registration, then an ID-JAG, then the MCP access token. The shipment check succeeds after the tab closes. |
| Approval denied, absent or expired | The client obtains no access token through this path. |
| Request reference is presented for a different client or IdP user | The IdP refuses to bind the request. |
| The storefront's own OIDC ID token is presented at the IdP token endpoint | Exchange fails because the token's audience does not match the authenticated agent client. |
| Wrong resource authorization server or changed resource and scope | The flow yields no access for the wrong server, resource or scopes. |
| Untrusted signer, expired ID-JAG or different authenticated redeemer | The resource authorization server rejects redemption. |
| Concurrent redemption of one ID-JAG | A single redemption succeeds under the demo's replay policy. |
| ID token or ID-JAG presented to the MCP resource | The resource rejects the credential. |
| Valid access token and another shopper's order | The resource refuses to return that shipment status. |
| Access token expires before the scheduled check | The check stops and surfaces the expired authorization. |
| Inspection of WebMCP results, model context and telemetry | No cookies, ID tokens, ID-JAGs, access tokens or client secrets appear. |

For a repeatable demonstration, use a short-lived ID-JAG and a five-minute access token. The check is scheduled within that window. Longer background access, refresh, account logout and revocation are separate lifecycle decisions.

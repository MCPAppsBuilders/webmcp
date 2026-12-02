# WebMCP handoff and ID-JAG

This candidate uses an existing storefront login to start authorization for a remote MCP client. The exchange and redemption follow the server-side, authenticated-client path in [revision 06 of the IETF ID-JAG Internet-Draft](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-identity-assertion-authz-grant-06). The storefront approval and its handoff to OIDC are demo-specific. See the [original WebMCP proposal](https://github.com/MCPAppsBuilders/webmcp/issues/1) for the initial direct exchange design.

## Roles and identifiers

| Role | Example identity | Responsibility |
| --- | --- | --- |
| Storefront | `https://shop.example` | Checks its first-party session and records the customer's approval. |
| Identity provider and its authorization server | `https://id.shop.example` | Reuses the SSO session when allowed. Issues the MCP client's ID token and signs the ID-JAG. |
| Agent host and its MCP client | `shipment-agent-idp` at the IdP and `shipment-agent-mcp` at the resource authorization server | Uses independently registered client credentials on the backend. The IdP knows the mapping to the target registration. |
| Resource authorization server | `https://auth.example` | Trusts the configured IdP and client mapping. Redeems the ID-JAG and issues a resource access token according to local policy. |
| MCP resource | `https://mcp.example/mcp` | Validates the access token and enforces the scope and order ownership. |

The client validates protected resource metadata and the selected authorization server's issuer metadata. It preserves the exact resource identifier from protected resource metadata. Both authorization servers and their trust relationship are configured for the demo. Support for JWT bearer alone does not establish support for this profile or trust in an issuer. Revision 06 describes profile discovery using `authorization_grant_profiles_supported` with `urn:ietf:params:oauth:grant-profile:id-jag` at the resource authorization server. [RFC 9728](https://www.rfc-editor.org/rfc/rfc9728.html) · [RFC 8414](https://www.rfc-editor.org/rfc/rfc8414.html) · [ID-JAG draft, §7](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-identity-assertion-authz-grant-06#section-7)

## 1. Start on the signed-in site

The provisional `prepare_shipment_access` tool accepts the canonical resource and requested scope. The known client and issuer mapping comes from merchant-side demo configuration. The backend checks the first-party session, protects the approval endpoint against CSRF, displays the client, resource and scope to the shopper, and records the approval. The proposal assumes an existing, verified link between the merchant account and the IdP account, including when client-specific OIDC subjects differ.

On approval the tool returns a status and an opaque `handoff_id`. The reference identifies a short-lived request record for the approved user, client, resource and scope. Possession of the reference confers no permission. The host uses it to correlate a registered OIDC flow on the backend. The demo IdP looks up the record, checks expiry and binds it to the authorization transaction only after verifying the same user and intended client. An implementation can pass the reference as an IdP-specific request parameter. Use a single authorization transaction per reference and retain a server-side association between the issued identity assertion and the approved grant for the exchange policy.

The client uses OIDC authorization code with PKCE, a registered redirect URI, transaction-bound state and nonce. On callback it validates the ID token, including issuer, signature, audience, expiry and nonce, before using it. The merchant's browser cookie and the ID token it obtained for its own OIDC client stay with their intended parties. The agent receives an ID token addressed to its own IdP registration. A stale or absent SSO session can require user interaction at the IdP. The WebMCP result carries no OAuth tokens. [OpenID Connect Core](https://openid.net/specs/openid-connect-core-1_0.html#CodeFlowAuth) · [OAuth Security BCP, RFC 9700](https://www.rfc-editor.org/rfc/rfc9700.html)

## 2. Obtain the ID-JAG from the identity provider

The agent client makes an authenticated POST to the IdP token endpoint. The table shows decoded form fields.

| Field | Example value |
| --- | --- |
| `grant_type` | `urn:ietf:params:oauth:grant-type:token-exchange` |
| `subject_token` | ID token issued by the IdP for `shipment-agent-idp` |
| `subject_token_type` | `urn:ietf:params:oauth:token-type:id_token` |
| `requested_token_type` | `urn:ietf:params:oauth:token-type:id-jag` |
| `audience` | `https://auth.example` |
| `resource` | `https://mcp.example/mcp` |
| `scope` | `orders:read` |

The IdP authenticates the client and verifies that the ID token was issued by the IdP for the authenticated client. It checks the shopper's authorization and target mapping under local policy. Its response places the signed ID-JAG in the RFC 8693 `access_token` field with `issued_token_type=urn:ietf:params:oauth:token-type:id-jag` and `token_type=N_A`. The ID-JAG's `aud` names the resource authorization server, its `resource` identifies the MCP resource, and its `client_id` identifies `shipment-agent-mcp`. The client keeps the ID-JAG in its backend and uses it only at redemption. [RFC 8693](https://www.rfc-editor.org/rfc/rfc8693.html#section-2) · [ID-JAG draft, §§3 and 4.3](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-identity-assertion-authz-grant-06#section-4.3)

## 3. Redeem the ID-JAG at the resource authorization server

The same agent authenticates with its registration at the resource authorization server and sends a form-encoded POST to that server's validated token endpoint.

| Field | Example value |
| --- | --- |
| `grant_type` | `urn:ietf:params:oauth:grant-type:jwt-bearer` |
| `assertion` | Signed ID-JAG from the IdP |

The server checks the JWT type `oauth-id-jag+jwt`, trusted issuer and signature, audience, expiration, and the client binding. It resolves the user within the issuer's trust relationship and applies its own resource and scope policy. For this single-resource demo it requires an exact match to the allowed resource and a scope limited to `orders:read`. It uses atomic single redemption by issuer and `jti` as demo policy. It then returns an access token targeted to the MCP resource. Any retry after a confirmed or ambiguous redemption failure requires a fresh authorized grant. [RFC 7523 §2.1](https://www.rfc-editor.org/rfc/rfc7523.html#section-2.1) · [ID-JAG draft, §4.4](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-identity-assertion-authz-grant-06#section-4.4)

The client calls the MCP resource with that access token. The resource checks its own audience, expiry and scope, and enforces ownership of the requested order. The client keeps every token out of WebMCP tool results, model context, chat and telemetry. A denied approval or inconsistent client, user, target or scope ends the attempt without a usable access token. [MCP Authorization](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization)

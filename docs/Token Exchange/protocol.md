# WebMCP primitive for initiating ID-JAG authorization

This is a candidate responsibility boundary. The primitive name, Web API shape, permission model, and transport for the authorization handoff are still to be defined.

## Starting point

- The agent is on the site and the current browsing context has an authenticated session. If the agent used credentials from a vault to establish that session, those credentials were used in the site's login flow.
- The agent already knows the remote service. The worked example assumes a protected MCP resource and a capable MCP client. An endpoint obtained through a UCP profile can use the same path when it is a protected MCP endpoint with the required authorization support.
- The host recognizes the site origin and validates the target resource and resource authorization server through their applicable metadata. For MCP, the extension describes detection via `authorization_grant_profiles_supported` containing `urn:ietf:params:oauth:grant-profile:id-jag`. The advertised profile indicates capability. Trust in a particular issuer and client is a deployment decision. [MCP ext-auth, §6](https://github.com/modelcontextprotocol/ext-auth/blob/main/specification/stable/enterprise-managed-authorization/2026-07-28/enterprise-managed-authorization.mdx#6-discovery) · [RFC 9728](https://www.rfc-editor.org/rfc/rfc9728.html) · [RFC 8414](https://www.rfc-editor.org/rfc/rfc8414.html)

## Contract to explore

| Party | Responsibility |
| --- | --- |
| Agent host | Invoke the primitive for the current site and discovered resource. Associate the pending authorization with the invoking origin, selected authorization server and intended MCP client. Accept the result through its authorization handling. |
| WebMCP primitive | Dispatch the authorization intent to a developer-defined handler at the signed-in origin and correlate its outcome to the invocation. |
| Website handler | Use the authenticated site session and apply the site's identity and authorization policy. Decide how to identify the user for the target, whether further interaction is needed, and how to start a trusted ID-JAG issuance flow. Report completion, a need for interaction, denial or unavailable support to the host. |
| MCP client | Obtain the ID-JAG through the host's authorization handling, then redeem it at the verified resource authorization server and use the access token for MCP. |
| Resource authorization server | Apply local policy for trusted issuers, users, clients, resources and scopes. Validate the ID-JAG and issue the MCP access token when permitted. |

The initial request needs to identify the remote resource. The intended OAuth client, selected authorization server issuer and requested scopes are candidate context. Their source and representation in the eventual API are open. The browser's origin and the host's verified target and client context carry authority alongside the site's own policy. A model-supplied URL or client identifier does not establish that authority.

The handler has room to support a legacy login, an existing federation or an integration with a trusted issuer. It may arrange for the host to continue an issuer or client flow, or arrange protected delivery of the resulting ID-JAG where the deployment supports that. The site owns any approval, policy or user interaction on its side. A site without a valid issuance path can report that this authorization method is unavailable.

Candidates for the handoff include an authorization status with a transaction reference resolved within the host's credential handling, or protected credential delivery to the intended client. In either case, keep cookies, vault credentials, identity assertions, ID-JAGs and access tokens out of model-visible tool results, URLs and telemetry. A reference can correlate the transaction. Authorization still depends on the verified session, resource, client and local policy. The site handler's internal implementation and the wire representation of its result are intentionally unspecified.

## Reusing the ID-JAG mechanism from MCP ext-auth

[Enterprise-Managed Authorization, revision 2026-07-28](https://github.com/modelcontextprotocol/ext-auth/blob/main/specification/stable/enterprise-managed-authorization/2026-07-28/enterprise-managed-authorization.mdx) specifies the ID-JAG mechanism for enterprise SSO to the MCP client. WebMCP starts from a signed-in website and delegates the start of authorization to the website handler. For the MCP portion we reuse the exchange and redemption described by the extension, subject to the deployment's supported profile.

| Stage | MCP mechanism | What must line up |
| --- | --- | --- |
| Obtain an ID-JAG | When the host has a suitable identity assertion, the MCP client can request `urn:ietf:params:oauth:token-type:id-jag` from the issuer with RFC 8693 Token Exchange, as in ext-auth §4. | The issuer recognizes the subject credential and client. The requested `audience` is the resource authorization server issuer. For this proposal the request also supplies the canonical MCP `resource` and requested scope. |
| Redeem the ID-JAG | The MCP client sends `grant_type=urn:ietf:params:oauth:grant-type:jwt-bearer` and `assertion=<ID-JAG>` to the resource authorization server's verified token endpoint, as in ext-auth §5. | The server trusts the issuer, verifies the signature, audience, expiry and intended client, and applies policy for the MCP resource and scope. The server issues an access token targeted to the MCP resource. |
| Call MCP | The MCP client sends the resource access token to the MCP endpoint. | The MCP resource enforces the token's audience, permissions and access to the requested object. |

A logged-in site session establishes identity for the site's handler. A cookie or legacy login does not itself produce a valid ID-JAG. The ID-JAG must be issued under a trust relationship and be usable by the MCP client that redeems it. The exact relationship among the site, any IdP and that client is an integration decision. [MCP ext-auth, §§4–5](https://github.com/modelcontextprotocol/ext-auth/blob/main/specification/stable/enterprise-managed-authorization/2026-07-28/enterprise-managed-authorization.mdx#4-token-exchange) · [IETF ID-JAG draft, §4](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-identity-assertion-authz-grant-06#section-4)

Once the host has the credential it needs for the MCP leg, [ext-auth #20](https://github.com/modelcontextprotocol/ext-auth/issues/20) provides background on that broader class of handoffs. The extension is the specification reference for ID-JAG processing.

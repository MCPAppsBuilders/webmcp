# Can a signed-in website authorize an agent's MCP client to keep working after the tab closes?

[Protocol and trust](protocol.md) · [Demo scenario](demo.md) · [WebMCP issue review](research.md) · [Original discussion in this fork](https://github.com/MCPAppsBuilders/webmcp/issues/1)

A signed-in shopper asks an agent to check an order's shipment after closing the merchant tab. The agent already knows the remote MCP resource. The merchant page starts the authorization while the shopper is present, and the MCP client carries out the later check using its own access token.

## Proposed flow with ID-JAG

1. A WebMCP tool checks the merchant session and records approval for a known agent client, one MCP resource and read-only access. It returns a short-lived request reference to the host. The host can use this reference to start authorization, which still requires the correct user session and client.
2. The merchant and the agent client use a common OpenID Connect identity provider. The agent client starts an authorization-code flow with PKCE at that provider, which can reuse the shopper's existing SSO session. The provider issues an ID token for the agent's registered OIDC client.
3. Once the MCP client holds the identity assertion, it authenticates at the identity provider and exchanges the ID token for an **ID-JAG** under RFC 8693. This is the point at which the MCP-side discussion about exchanging a credential the host already holds becomes relevant. [IETF draft, §4.3](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-identity-assertion-authz-grant-06#section-4.3) · [modelcontextprotocol/ext-auth#20](https://github.com/modelcontextprotocol/ext-auth/issues/20)
4. The client presents the ID-JAG to the resource's authorization server as a JWT bearer assertion under RFC 7523. That server issues the access token the client uses for remote calls. The merchant tab can close once the client has that access token. [IETF draft, §4.4](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-identity-assertion-authz-grant-06#section-4.4)

ID-JAG specifies a new authorization grant profile and JWT assertion type. The OAuth wire values remain `urn:ietf:params:oauth:grant-type:token-exchange` at the IdP and `urn:ietf:params:oauth:grant-type:jwt-bearer` at the resource authorization server. The demo pins revision 06 of the IETF Internet-Draft. MCP already uses the pattern in its Enterprise-Managed Authorization extension. The WebMCP-to-OIDC handoff and merchant approval are specific to this proposal. [IETF draft](https://datatracker.ietf.org/doc/draft-ietf-oauth-identity-assertion-authz-grant/06/) · [MCP Enterprise-Managed Authorization](https://blog.modelcontextprotocol.io/posts/enterprise-managed-auth/)

```mermaid
sequenceDiagram
    participant W as Storefront
    participant C as Agent and MCP client
    participant I as Identity provider
    participant A as Resource authorization server
    participant M as MCP resource
    C->>W: Request scoped approval
    W-->>C: Approval reference
    C->>I: Start OIDC with PKCE
    I-->>C: ID token for agent client
    C->>I: Token Exchange
    I-->>C: ID-JAG
    C->>A: JWT bearer grant
    A-->>C: MCP access token
    Note over C,M: Storefront tab closes
    C->>M: Read shipment status
```

## What the demo should establish

Can a merchant page initiate authorization for an existing login and a particular resource, then step out before the client makes a later call? The trial assumes an IdP and resource authorization server with a preconfigured trust relationship. A site with an isolated session would need a way to federate or establish the user's identity at a trusted IdP. If the resource authorization server can authorize the client through ordinary OAuth with the same login and an acceptable user experience, that flow also covers the use case.

The scenario concerns new calls to a known remote service. WebMCP's continuation tokens address resuming an outstanding web tool invocation. [WebMCP continuation tokens](https://github.com/webmachinelearning/webmcp/blob/47e2b993ea9fd0599ffca3f58588eb3fd5f474f2/continuations-explainer.md)

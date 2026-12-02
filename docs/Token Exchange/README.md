# Starting ID-JAG authorization from a signed-in website

[Primitive and handler contract](protocol.md) · [Demo scenario](demo.md) · [WebMCP issue review](research.md) · [Original discussion](https://github.com/MCPAppsBuilders/webmcp/issues/1)

The agent arrives on a website with an active signed-in session. It may have established that session earlier using credentials from its vault. It has already discovered a remote service associated with the site, for example an MCP endpoint advertised by a merchant or discovered through UCP. The question is how the agent can start getting an ID-JAG for that service from the page it is already using.

## Proposed WebMCP primitive

1. The agent invokes a WebMCP primitive on the signed-in origin for the discovered resource. The primitive dispatches the request to a handler implemented by the website developer.
2. The handler uses the existing site session to initiate authorization for that user and target. The website developer decides how to do that with the site's authentication, including legacy systems. The outcome is delivered through the host's authorization path, which obtains an ID-JAG for the intended MCP client.
3. The MCP client redeems the ID-JAG at the resource authorization server using the JWT bearer grant. It calls the MCP resource with the resulting access token. Once authorization succeeds, it can make the remote call after the website tab closes.

The WebMCP proposal covers the trigger, dispatch to the site handler, and handoff back to the host. The primitive name, API shape, and exact handoff are open design questions. The starting conditions are an active site session and a discovered remote service.

## Relationship to MCP ext-auth

MCP's stable [Enterprise-Managed Authorization extension](https://github.com/modelcontextprotocol/ext-auth/blob/main/specification/stable/enterprise-managed-authorization/2026-07-28/enterprise-managed-authorization.mdx) already describes two steps we reuse. An OAuth Token Exchange can obtain an ID-JAG from a trusted issuer, and the MCP client presents that ID-JAG to the resource authorization server using the JWT bearer grant. Enterprise-Managed Authorization starts with SSO to the MCP client. Our scenario starts with an agent on a signed-in website, and the website handler decides how to initiate the authorization. Issuer trust and client binding still have to hold at redemption. [IETF ID-JAG draft](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-identity-assertion-authz-grant-06)

After the host has an identity assertion accepted by the issuer, or already holds the ID-JAG, [modelcontextprotocol/ext-auth#20](https://github.com/modelcontextprotocol/ext-auth/issues/20) is useful context for how the MCP client completes authorization with a credential available to the host.

Discovery, the site login flow, vault access, and resuming an outstanding WebMCP tool invocation are outside the scope of this proposal. For a service discovered through UCP, the worked path applies when the discovered endpoint is MCP and its authorization server supports ID-JAG redemption. [UCP overview](https://ucp.dev/specification/overview/) · [WebMCP continuation tokens](https://github.com/webmachinelearning/webmcp/blob/47e2b993ea9fd0599ffca3f58588eb3fd5f474f2/continuations-explainer.md)

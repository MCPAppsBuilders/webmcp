# Issuing a subject token from a signed-in website

The proposed WebMCP tool lets the website issue a short-lived credential using its existing login and the customer's authorization. The agent's MCP client can then request an access token for one remote resource. This document records a candidate contract and one trust configuration to try in the demo. The proposal is open for discussion in this fork. [Issue #1](https://github.com/MCPAppsBuilders/webmcp/issues/1)

## Before issuance

The agent already knows the remote MCP resource URI. Its MCP client validates the resource's protected resource metadata, selects an authorization server from it and validates that server's metadata before using its token endpoint. Preserve the canonical resource URI, including a path that distinguishes services or tenants. In the demo the authorization server advertises the token-exchange grant and is configured to accept the website's issuer and the registered client. Advertising grant support alone says nothing about which issuers the server trusts. [MCP authorization server discovery](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/authorization-server-discovery) · [RFC 9728 §3.3](https://www.rfc-editor.org/rfc/rfc9728.html#section-3.3) · [RFC 8414 §3.3](https://www.rfc-editor.org/rfc/rfc8414.html#section-3.3)

If the authorization server already recognizes the user's sign-in, authorization code with PKCE may cover the use case. The proposed tool is relevant when the website has its own session and the target authorization server has an explicit trust relationship with its issuer.

## Candidate WebMCP tool

The working name is `oauth_prepare_token_exchange`. The site registers it using `document.modelContext.registerTool()`. Its implementation asks the website backend to issue the credential. The November 2026 WebMCP draft defines tool registration and execution. Credential issuance and the host's internal handling of this result are parts of the proposed design. [WebMCP draft](https://webmachinelearning.github.io/webmcp/#model-context-container) · [Reviewed source](https://github.com/webmachinelearning/webmcp/blob/47e2b993ea9fd0599ffca3f58588eb3fd5f474f2/index.bs)

| Tool input | Presence in this proposal | Meaning |
| --- | --- | --- |
| `resource` | Required | Canonical URI of the single protected MCP resource for which access is requested. |
| `authorization_server` | Required | Issuer identifier selected from the resource's validated metadata. The client resolves the token endpoint separately. |
| `client_id` | Required for this profile | Identifier of the intended OAuth client at that issuer. The client authenticates at exchange. |
| `scope` | Optional | Space-delimited requested permissions. Omission requires a known, authorized default for this client and resource. |

For example, the following arguments request read access to orders.

```json
{
  "resource": "https://mcp.example/mcp",
  "authorization_server": "https://auth.example",
  "client_id": "order-agent",
  "scope": "orders:read"
}
```

The website returns the exchange input to the runtime.

```json
{
  "subject_token": "<website-issued-assertion>",
  "subject_token_type": "urn:ietf:params:oauth:token-type:jwt",
  "expires_in": 60
}
```

The tool returns the newly issued `subject_token` and its `subject_token_type`. It can include `expires_in` as the remaining lifetime of the input credential, in seconds. The type and lifetime above illustrate one deployment. An opaque subject token is also possible when the issuer and authorization server agree on its type and validation method. The runtime passes the value directly to its MCP client in credential-handling code. The model can receive a status such as “authorization prepared”. The internal handoff has no prescribed transport.

## Who trusts whom

| Party | What it validates or enforces |
| --- | --- |
| Website and issuer | Identify the account from the live web session. Validate the requested client, target issuer, resource and permissions against server-side policy. Check an existing grant or obtain the user's approval for that combination. Protect the session-backed issuance endpoint against CSRF. The session cookie stays at the website. |
| Agent runtime and MCP client | Associate the tool with the expected website origin. Route the subject token within the runtime and exclude credentials from model input, chat, URLs and telemetry. Authenticate the MCP client at the validated token endpoint using its own registered credentials. |
| Resource's authorization server | Trust the website issuer and its validation keys or service by explicit configuration. Validate the subject token, map the issuer-scoped user to a local account and match the authenticated client, target and permitted scopes. Issue only the access allowed by the grant, request and local policy. |
| Remote MCP server | Validate the access token for its own resource and enforce permissions and object ownership when servicing each call. The website assertion is an input to the authorization server. |

For the demo, the website signs a JWT with a dedicated issuer key. The authorization server pins the accepted issuer, algorithms and assertion purpose. It validates the signature, subject, intended recipient and expiry. A shared issuance record keyed by `(iss, jti)` binds the account, intended client, resource, permission ceiling and expiry. The server checks the record and consumes it atomically on successful exchange. A production profile across operators would also need agreement on tenant and account mapping, key rotation and how the restrictions travel or can be looked up. Short lifetime and single redemption are choices for this demo. [RFC 8725 §3](https://www.rfc-editor.org/rfc/rfc8725.html#section-3) · [RFC 9700 §2](https://www.rfc-editor.org/rfc/rfc9700.html#section-2)

## OAuth exchange at the resource's authorization server

In this JWT example the input assertion's `aud` identifies the authorization server (`https://auth.example`). The exchange's `resource` identifies the intended protected service (`https://mcp.example/mcp`). The resulting access token is valid for that resource. OAuth also defines an optional `audience` request parameter for a logical target of the output token. RFC 8693 leaves the format and restriction claims of a generic subject token to the applicable token profile. [RFC 8693 §§2.1 and 2.1.1](https://www.rfc-editor.org/rfc/rfc8693.html#section-2.1) · [RFC 8707 §2](https://www.rfc-editor.org/rfc/rfc8707.html#section-2)

The MCP client sends a form-encoded HTTPS POST to the validated token endpoint, using its registered client authentication method. The table gives decoded form values. The `resource` parameter is optional in RFC 8693 and included in MCP token requests. The example explicitly asks for an access token. [MCP Authorization](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization) · [RFC 8693 §2](https://www.rfc-editor.org/rfc/rfc8693.html#section-2)

| Parameter | Example value |
| --- | --- |
| `grant_type` | `urn:ietf:params:oauth:grant-type:token-exchange` |
| `subject_token` | The website-issued credential returned to the runtime |
| `subject_token_type` | `urn:ietf:params:oauth:token-type:jwt` |
| `resource` | `https://mcp.example/mcp` |
| `requested_token_type` | `urn:ietf:params:oauth:token-type:access_token` |
| `scope` | `orders:read` |

A successful exchange for this example could return the following response. Here `expires_in` is the lifetime of the **output access token**. A bearer access token is presented to the MCP resource using the HTTP Authorization header. [RFC 8693 §2.2.1](https://www.rfc-editor.org/rfc/rfc8693.html#section-2.2.1)

```json
{
  "access_token": "<mcp-resource-access-token>",
  "issued_token_type": "urn:ietf:params:oauth:token-type:access_token",
  "token_type": "Bearer",
  "expires_in": 300,
  "scope": "orders:read"
}
```

An absent session, an unapproved combination or a user denial yields no subject token. An invalid subject token is an `invalid_request` at the exchange endpoint. A client authentication failure follows OAuth client authentication error handling. RFC 8693 recommends `invalid_target` when the requested target cannot be served. If the negotiated profile is unavailable, the normal interactive MCP authorization flow can still be used with the user's approval. A denial ends the attempted grant. [RFC 8693 §2.2.2](https://www.rfc-editor.org/rfc/rfc8693.html#section-2.2.2) · [RFC 6749 §5.2](https://www.rfc-editor.org/rfc/rfc6749.html#section-5.2)

## Questions for interoperability

- What public tool name and validation profile would independent implementations share? Which hosts can route the result internally before constructing model input or telemetry?
- How should clients recover if a one-time grant was consumed but the response was lost? The demo requests a fresh, authorized subject token. A production profile needs a defined retry policy.
- What issuer onboarding, tenant binding, key rollover, authorization expiry and revocation rules apply across operators? RFC 8693 creates no automatic lifecycle link between input and output tokens. [RFC 8693 §2.1](https://www.rfc-editor.org/rfc/rfc8693.html#section-2.1)
- Discovery of the initial MCP endpoint, transfer of application state such as a cart, proof that issuance came through WebMCP, and identifying the initiating agent at issuance are outside this proposal. Authenticating the redeeming MCP client is part of the worked example.

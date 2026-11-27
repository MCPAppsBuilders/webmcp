# Can a signed-in website authorize an agent’s MCP client to keep working after the tab closes?

[Discussion in this fork](https://github.com/MCPAppsBuilders/webmcp/issues/1) · [Protocol and trust](protocol.md) · [WebMCP issue review](research.md) · [Demo scenario](demo.md)

## Use case

A customer is looking at an order and asks their agent to check its shipping status again later. The customer is signed in to the merchant’s website. The agent already knows the merchant’s remote MCP endpoint. Shipment status lives on the server, so the later check can run after the customer closes the tab.

The page can read the order using the customer’s web session. The agent’s MCP client needs authorization that the remote service accepts. If the resource’s OAuth authorization server can reuse the existing sign-in, the usual authorization code flow with PKCE may already meet this need. The case I’d like to discuss is a site with its own login and a resource authorization server that trusts the site to identify the customer and convey their approval.

## Where this comes up today

- A storefront implementer reports that its WebMCP tools use the visitor’s session while its HTTP MCP endpoint requires a separate bearer credential. [WebMCP #266](https://github.com/webmachinelearning/webmcp/issues/266)
- The author of #322 argues that an agent should call a remote service directly when the operation only needs server-side data. The difference between a browser worker inheriting a session and a remote MCP client managing its own credentials also came up in the original design discussion. [WebMCP #322](https://github.com/webmachinelearning/webmcp/issues/322#issuecomment-6037998393) · [PR #19](https://github.com/webmachinelearning/webmcp/pull/19#issuecomment-3259219318)
- In the discussion about authentication context for tools, an editor suggested raising the authentication needs of a remote MCP bridge in a separate proposal. [WebMCP #87](https://github.com/webmachinelearning/webmcp/issues/87#issuecomment-5842006818)

## One possible approach

While the tab is open, the agent asks a website tool for a short-lived *subject token* for one MCP resource. The website identifies the customer from its session and checks an existing grant or asks for approval for the client, resource and permissions. The session cookie stays with the site.

Once the website has issued a subject token, the agent passes it to its MCP client. The MCP project discusses how that client can exchange a token it already holds on the user’s behalf for access to a remote MCP server. [modelcontextprotocol/ext-auth#20](https://github.com/modelcontextprotocol/ext-auth/issues/20)

In this example, the agent runtime keeps the subject token out of the model input. The MCP client authenticates with its own credentials at the resource’s authorization server and exchanges the subject token there. The server checks its trust in the website’s issuer and verifies the user, intended client, resource, permissions and expiry. It issues an *access token* that the client can use directly at the MCP server while the grant and token remain valid. [RFC 8693 §2](https://www.rfc-editor.org/rfc/rfc8693.html#section-2)

<details>
<summary>Example tool contract and call sequence</summary>

A provisional tool name is `oauth_prepare_token_exchange`. Its inputs are `resource` (the canonical MCP resource URI), `authorization_server` (the issuer chosen from verified resource metadata), `client_id` (the intended redeemer) and optional `scope`. Its result contains `subject_token`, `subject_token_type` and optionally `expires_in` in seconds. The client resolves the token endpoint from the selected issuer’s metadata. Supplying a client ID at issuance identifies the intended client. The client proves its identity during exchange. Token format, binding and lifetime are design choices for discussion. [RFC 8693 §2.1](https://www.rfc-editor.org/rfc/rfc8693.html#section-2.1) · [RFC 9728](https://www.rfc-editor.org/rfc/rfc9728.html)

```mermaid
sequenceDiagram
    participant W as Website and issuer
    participant H as Agent runtime
    participant C as Agent's MCP client
    participant A as Authorization server
    participant R as Remote MCP server
    H->>W: Request credential for resource and permissions
    W->>W: Check web session and user authorization
    W-->>H: Subject token and type
    H->>C: Pass credential internally
    C->>A: Authenticate client and exchange subject token
    A-->>C: Access token for the MCP resource
    Note over C,R: The tab can now close
    C->>R: Read shipment status with access token
```

</details>

The example starts after discovery and concerns new requests to a protected service. Resuming an outstanding tool invocation across a navigation is a separate use case covered by the [Continuation Tokens explainer](https://github.com/webmachinelearning/webmcp/blob/47e2b993ea9fd0599ffca3f58588eb3fd5f474f2/continuations-explainer.md#future-extensions-out-of-scope-for-initial-proposal). Identifying which agent originally invoked the website tool or proving that it used WebMCP is outside this discussion.

## Questions for implementers

Has anyone deployed this exact handoff, or met the same need with the regular OAuth flow when the site and authorization server have separate sessions?

Could an ordinary registered WebMCP tool plus host-side credential handling support this across implementations? If something is missing, which behavior would need to be specified by WebMCP, and which belongs in the MCP authorization discussion?

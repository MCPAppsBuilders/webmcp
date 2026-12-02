# WebMCP prior-art review

We reviewed the public issue tracker of `webmachinelearning/webmcp` on 27 November 2026. The question was whether a signed-in website was already proposed as the issuer of a credential for a particular MCP resource, with the agent's own authenticated MCP client exchanging it and then calling that resource independently of the browser.

Ten threads have substantial overlap. The use case of direct access and the difference between web-session credentials and remote MCP credentials are already explicit in the repository. We found **no issue describing the entire sequence** among the 248 reviewed. The conclusion is limited to this public snapshot. [Upstream repository at the reviewed revision](https://github.com/webmachinelearning/webmcp/tree/47e2b993ea9fd0599ffca3f58588eb3fd5f474f2) · [Issue-by-issue index](issues.csv)

## Where the overlap is closest

| WebMCP discussion | What was already raised | What this proposal asks |
| --- | --- | --- |
| [#322, direct remote access](https://github.com/webmachinelearning/webmcp/issues/322#issuecomment-6037998393) | Operations backed entirely by a service should be callable after the browser is gone. The author also points to OAuth with PKCE. | Can a site with a separate login authorize the first remote call from its existing session? |
| [#266, storefront implementation](https://github.com/webmachinelearning/webmcp/issues/266) | A merchant reports reusing the page session for WebMCP and requiring a separate bearer key for HTTP MCP. | Can the merchant issue a short-lived, per-user input to the remote client's exchange? |
| [#87, authentication context](https://github.com/webmachinelearning/webmcp/issues/87#issuecomment-5842006818) | An editor suggests a separate proposal about the authentication needs of a remote MCP bridge. The issue was closed as a duplicate of #257. | What, specifically, must the site and host agree on when the agent will call the service directly? |
| [#83, connecting remote tools](https://github.com/webmachinelearning/webmcp/issues/83#issuecomment-7122772427) | Remote tools are brought into the page, which can relay calls. | Here the page's involvement ends after preparing a credential. |
| [#102, per-tool scopes](https://github.com/webmachinelearning/webmcp/issues/102#issuecomment-3987969343) | Permissions could be conveyed in a token. | Who issues a credential restricted to one client, resource and set of permissions? |
| [#110, sensitive outputs](https://github.com/webmachinelearning/webmcp/issues/110) | A signed-in user can receive a key through a reference handled with the browser session. | In the proposed flow, the host's credential-handling code receives the input to a later exchange. |
| [#135, continuation tokens](https://github.com/webmachinelearning/webmcp/issues/135) | The explainer resumes the result of an outstanding invocation and lists document-to-server handoff as future work. [Explainer](https://github.com/webmachinelearning/webmcp/blob/47e2b993ea9fd0599ffca3f58588eb3fd5f474f2/continuations-explainer.md#future-extensions-out-of-scope-for-initial-proposal) | How can the client authorize *new* remote calls after the initial tool has returned? |
| [#180, execution context](https://github.com/webmachinelearning/webmcp/issues/180#issuecomment-4810620304) | An editor distinguishes persistent browser tools, independent servers and service discovery. | The example starts with a known service URI and addresses authorization. |
| [#212, persistent workers](https://github.com/webmachinelearning/webmcp/issues/212) | A worker can keep website tools available beyond a document's lifetime. | The client should be able to perform the later call without a browser worker. |
| [#236, server-provided tools](https://github.com/webmachinelearning/webmcp/issues/236#issuecomment-6398569732) | Participants consider operations hosted on a server with the browser brokering the call and its authentication. | How does the agent acquire a credential accepted for its own direct calls? |

A September 2025 comment records the underlying tradeoff early in WebMCP's design. A browser worker can use the existing login, whereas a remote MCP integration has to manage credentials. Later conversations explore hybrid discovery, agent-scoped web sessions and remote inference with tools still running in the tab. These give context for starting with a known remote resource and ending browser involvement after exchange. [PR #19](https://github.com/webmachinelearning/webmcp/pull/19#issuecomment-3259219318) · [#22](https://github.com/webmachinelearning/webmcp/issues/22#issuecomment-3309493853) · [#257](https://github.com/webmachinelearning/webmcp/issues/257) · [#343](https://github.com/webmachinelearning/webmcp/issues/343)

## After the handoff, on the MCP side

The [original fork issue](https://github.com/MCPAppsBuilders/webmcp/issues/1) considered handing a site-issued subject token to the agent. The [current proposal](protocol.md) asks how an agent on an already authenticated website invokes a WebMCP primitive to initiate obtaining an ID-JAG. The website developer implements the handler and chooses how to integrate its existing login. The November audit below addresses the original proposal and its WebMCP context.

MCP's stable [Enterprise-Managed Authorization extension](https://github.com/modelcontextprotocol/ext-auth/blob/main/specification/stable/enterprise-managed-authorization/2026-07-28/enterprise-managed-authorization.mdx) is the protocol precedent for obtaining and redeeming an ID-JAG. The extension starts from enterprise SSO to the MCP client. Our scenario starts from the website's authenticated session and reuses the extension's MCP-side mechanism. [IETF ID-JAG draft](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-identity-assertion-authz-grant-06)

Once the host holds an appropriate credential for the MCP leg, **modelcontextprotocol/ext-auth#20** is useful downstream context. Its author starts with a host that has already received a token on behalf of a person and asks how the MCP client can exchange it for access to a target server. The thread was transferred to ext-auth and was open at the review date. Later comments distinguish service identity from a call authorized upstream by a person. [Original request](https://github.com/modelcontextprotocol/ext-auth/issues/20) · [Transfer to ext-auth](https://github.com/modelcontextprotocol/ext-auth/issues/20#issuecomment-4001231651) · [Human and service identities](https://github.com/modelcontextprotocol/ext-auth/issues/20#issuecomment-4773672218)

An expired individual Internet-Draft also studies establishing a browser session from an OAuth exchange, which is the reverse direction. [Browser session handoff draft](https://datatracker.ietf.org/doc/draft-moros-oauth-browser-session-handoff/)

## Coverage and how to check it

| Coverage on 27 November 2026 | Count |
| --- | ---: |
| WebMCP issues | 248 (133 open, 115 closed) |
| Comments on those issues | 1,205 |
| Complete sequence / close precedent / related / other | 0 / 10 / 64 / 174 |
| Pull requests screened as supplementary evidence | 143 |
| PR conversation comments / inline review comments screened | 244 / 884 |
| Tracked files retrieved at the reviewed revision | 18 |

Every issue's original description and full public comment thread were read. A close precedent shares the user problem or a substantial mechanism. A related issue concerns an adjacent capability or constraint. Each row of the CSV records the classification, rationale, issue URL, comment count and available evidence links.

GitHub's repository issues endpoint includes pull requests. We filtered those out, reconciled the issue IDs with nine non-overlapping search windows, then compared the issue bodies, state, individual comment IDs and full comment text across the independent reads. The review also screened pull requests and repository files for relevant discussions. Searches for terms including `8693`, `subject_token` and *token exchange* supplemented the issue-by-issue reading. The same inventory commands run later will reflect subsequent activity.

```sh
gh api --paginate 'repos/webmachinelearning/webmcp/issues?state=all&per_page=100' \
  --jq '.[] | select(.pull_request == null) | [.number, .state, .comments] | @tsv'

gh api --paginate 'repos/webmachinelearning/webmcp/issues/322/comments?per_page=100' \
  --jq '.[] | [.id, .html_url] | @tsv'
```

The CSV can be reviewed directly on GitHub. The dated workbook also includes the PR and repository-file inventories, the design checklist and a separate sheet for the external MCP discussion. [Issue index](issues.csv) · [Full review workbook](webmcp-issues-review.xlsx)

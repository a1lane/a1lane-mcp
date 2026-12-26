# STATUS — GitHub MCP Registry listing (Dec 11, 2026)

**Result: LISTED.** A1 Lane is live on GitHub's MCP Registry at
**https://github.com/mcp/ai.a1lane/a1lane** (VERIFIED, Dec 11 2026). The brief's
404 came from checking the wrong URL: https://github.com/mcp/a1lane/a1lane-mcp.
Nothing in the repo needed a fix, so no republish happened.

## What was asked
Find out why GitHub's MCP Registry did not list A1 Lane, fix what this repo controls,
republish if the version gap mattered, and check the result.

## Main findings

| # | Finding | Evidence | Tag |
|---|---|---|---|
| F1 | GitHub registry search for "A1 Lane" returns 1 result, **A1 Lane, "By a1lane"**. Its card links to `/mcp/ai.a1lane/a1lane`. | `https://github.com/mcp?search=A1%20Lane` fetched Dec 11 | VERIFIED |
| F2 | The listing page loads: title "MCP Registry \| A1 Lane · GitHub", identifier `ai.a1lane/a1lane`, remote `https://a1lane.ai/mcp/v1` (Streamable HTTP), repo link `a1lane/a1lane-mcp`, 19 tools, contract v1.15. | `https://github.com/mcp/ai.a1lane/a1lane` | VERIFIED |
| F3 | `https://github.com/mcp/a1lane/a1lane-mcp` returns **HTTP 404**, and so does the same pattern for other listed servers (`/mcp/Pomerado/pomerado`, `/mcp/every-app/open-seo`, `/mcp/sherweb/platform-mcp`). For servers published under a reverse-DNS name, GitHub builds the detail-page URL from the **registry name**, not from `owner/repo`. Proof: `/mcp/ai.pomerado/pomerado` loads, and so does `/mcp/upstash/context7`, a server whose name follows the `io.github.<owner>/<repo>` pattern. | WebFetch of each URL, Dec 11 | VERIFIED (the URL rule is INFERRED from these samples) |
| F4 | GitHub's registry API returns the entry: `GET https://api.mcp.github.com/v0.1/servers?search=a1lane` gives `count: 1`, `name: ai.a1lane/a1lane`, `version: 1.15.0`, `isLatest: true`, `status: active`, `updatedAt: 2026-12-11T18:21:59Z`, and GitHub metadata `nameWithOwner: a1lane/a1lane-mcp`, `readmeVersion: 1.15.0`. It also appears in the full catalog of 1,140 servers. | the API | VERIFIED |
| F5 | **The desk's recon was stale.** The official registry's latest version is **1.15.0** (`isLatest: true`, published 2026-11-27T23:50:55Z), not 1.10.0. Version 1.10.0 is one older version still in the list (`isLatest: false`). The published 1.15.0 entry is identical to this repo's `server.json` (`jq -S` diff is empty). | `https://registry.modelcontextprotocol.io/v0.1/servers?search=a1lane` and `/v0.1/servers/ai.a1lane%2Fa1lane/versions/latest` | VERIFIED |

## Requirements checklist (GitHub docs)

GitHub's docs say little about how servers get listed. These are the only statements found:

| Requirement / statement | Source | Test | Result |
|---|---|---|---|
| "The GitHub MCP Registry is a curated list of MCP servers from partners and the community." It is in public preview. | https://docs.github.com/en/copilot/concepts/customizations/mcp (section "About the GitHub MCP Registry") | Is A1 Lane in the list? | **PASS**: F1, F2, F4 |
| "Only MCP servers listed in the GitHub MCP Registry can be added through the registry." The install path is the `@mcp` gallery in VS Code. | https://docs.github.com/en/copilot/how-tos/copilot-in-your-ide/customize-copilot/extend-copilot-with-tools-and-context/extend-copilot-chat-with-mcp (section "Using the GitHub MCP Registry") | Listed? | **PASS**: F4. I did not test the VS Code gallery itself (no IDE in this environment). |
| Registries consumed by Copilot follow the **v0.1** MCP registry spec. | https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-mcp-usage/configure-mcp-registry | GitHub's own registry serves our entry at `/v0.1/servers` | **PASS**: F4 |

**No GitHub doc states any other ingestion or eligibility rule.** I checked the four pages
above plus `/en/copilot/concepts/enterprise/mcp-management` and
`/en/copilot/reference/enterprise-administrators/mcp-private-registry-enforcement`, and searched
docs.github.com (`/api/search/v1`) for "MCP registry" and "add server to GitHub MCP Registry
mcp-publisher". No page covers version matching, repo topics or README rules, ownership
verification, or a sync schedule. Under the brief's rule ("established only when a GitHub doc or
the registry's own validation states it"), those are **not established requirements**. I still
checked them below as a precaution.

## Precautionary checks (not GitHub requirements)

| Check | Source | Result |
|---|---|---|
| `server.json` is valid against its declared schema `2025-12-11/server.schema.json` | registry's own schema (static.modelcontextprotocol.io), `jsonschema.validate` | **PASS** |
| Published entry matches the repo's `server.json` | official registry API | **PASS**: identical at 1.15.0 (F5) |
| `repository.url` points to this public repo, `source: github` | `server.json` and `gh api repos/a1lane/a1lane-mcp` (`visibility: public`) | **PASS** |
| Repo description, homepage and topics are set | `gh api repos/a1lane/a1lane-mcp` gives a description, homepage `https://a1lane.ai/mcp`, and 9 topics including `mcp` and `mcp-server` | **PASS** |
| README names the registry ID | `README.md:16` "Listed in the official MCP Registry as ai.a1lane/a1lane" | **PASS** |

## Fixes
- **None needed or made** to `server.json`, the repo metadata or the README. Every check passed.
- **No republish.** Step 4 depended on a version gap, and there is none: 1.15.0 is already published and latest (F5). So no `mcp-publisher` run and no credentials were needed.
- The only change in this PR is this STATUS file.

## Final verification (Dec 11, 2026)
- `https://github.com/mcp/ai.a1lane/a1lane` loads the A1 Lane listing (VERIFIED, F2).
- GitHub registry search "A1 Lane" returns 1 result, A1 Lane (VERIFIED, F1).
- `https://github.com/mcp/a1lane/a1lane-mcp` returns 404. This URL is wrong for this server, so the 404 says nothing about whether it is listed (VERIFIED, F3).

## Handoff
- **done:** diagnosis; checks against GitHub's docs and the registry's own validation; listing confirmed live.
- **remaining:** none for this brief. Optional for the desk: change the URL that the registry checks (Distribution master list, MCP-surfaces record) watch to `https://github.com/mcp/ai.a1lane/a1lane`. Otherwise they will keep reporting a false 404.
- **next command:** `curl -s "https://api.mcp.github.com/v0.1/servers?search=a1lane" | jq '.servers[0].server.version'`. This is the cheapest re-check and should return `"1.15.0"`.
- **do-not-assume:**
  - That `/mcp/<owner>/<repo>` is GitHub's page URL for every server. For reverse-DNS names it is `/mcp/<registry-name>` (INFERRED from 5 samples; GitHub does not document it).
  - That GitHub re-ingests within a fixed time after a publish. No doc gives a schedule. For what it's worth, the 1.15.0 entry shows `updatedAt` today.
  - That the desk's earlier "published = 1.10.0" reading is current. It was not on Dec 11.
- **claims:** F1–F5 VERIFIED live this run. The URL-pattern rule in F3 is INFERRED. The VS Code `@mcp` gallery install path is UNKNOWN (not tested).
- **external actions:** none attempted. No publish, no metadata writes, nothing submitted to GitHub.

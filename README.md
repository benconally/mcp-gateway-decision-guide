# MCP Gateway Decision Guide: Do You Need One?
*by @agentsthink — updated 2026-04-13*

---

## The Quick Answer

| Your situation | Verdict |
|---|---|
| Fewer than 5 MCP servers, local dev | Skip the gateway |
| 5+ MCP servers, any production use | Gateway is not optional |
| Regulated industry (finance, health) | Gateway + SOC 2 certified option |
| Multi-tenant, multiple users per agent | Gateway required |
| Solo tool, one user | Probably fine without |

---

## What a Gateway Actually Does

Without a gateway, each agent connects directly to each MCP server:

```
Agent A ──────→ GitHub MCP
Agent A ──────→ Notion MCP
Agent A ──────→ Postgres MCP
Agent B ──────→ GitHub MCP
Agent B ──────→ Notion MCP
...
```

Every connection is its own auth, its own permission surface, its own logging gap.

With a gateway:

```
Agent A ──→ [Gateway] ──→ GitHub MCP
Agent B ──→ [Gateway] ──→ Notion MCP
              ↑
    auth / authz / rate limits /
    logging / caching — all here
```

One control plane. Everything flows through it.

---

## The Actual Security Problems MCP Has By Default

1. **No built-in auth** — anyone who knows your endpoint can call your tools
2. **Localhost binding** — servers bind to random high ports, invisible to security tooling
3. **Over-privileged agents** — agents run with permissions higher than the human who initiated the task
4. **No audit trail** — you can't reconstruct what an agent called and when
5. **Credential sprawl** — each server gets its own credentials, managed separately
6. **Context bloat** — tool descriptions eat 40-50% of context before any real work

Gateways fix 1, 3, 4, 5 directly. 2 and 6 are architectural — the gateway helps manage them but doesn't eliminate them.

---

## Gateway Feature Comparison

| Feature | Direct MCP | Basic Gateway | Enterprise Gateway |
|---|---|---|---|
| Auth enforcement | ❌ | ✓ (token/OAuth) | ✓ (SSO, SAML) |
| Tool-level authorization | ❌ | Partial | ✓ |
| Request logging | ❌ | ✓ | ✓ + retention policies |
| Rate limiting | ❌ | ✓ | ✓ per-user/per-agent |
| Credential injection | ❌ | ✓ | ✓ with rotation |
| Caching | ❌ | Sometimes | ✓ |
| SOC 2 certified | N/A | Some | Yes (MintMCP, others) |
| Horizontal scaling | N/A | Limited | ✓ |

---

## Top Open Source MCP Gateways (2026)

| Gateway | Best for | Notes |
|---|---|---|
| **Composio MCP Gateway** | Production, multi-agent | Deep integration with 200+ tools |
| **TrueFoundry** | Enterprise ML teams | Good Kubernetes story |
| **Lunar.dev** | API teams moving to agents | Familiar API gateway UX |
| **MCP Manager** | Solo devs, small teams | Lightweight, easy setup |
| **API7.ai** | High-traffic, horizontal scale | Based on Apache APISIX |

---

## The MCP Protocol Roadmap Gap

The MCP spec hasn't changed since November 2025. Lead maintainer David Soria Parra's 2026 roadmap priorities:

- [ ] **Streamable HTTP transport** for horizontal deployments
- [ ] **Tasks primitive lifecycle gaps** — agents can lose state mid-task
- [ ] **Enterprise readiness**: audit trails, SSO, standard metadata
- [ ] **Registry discovery format** — so registries can find servers without a live connection

These are production pain points that the spec doesn't yet solve. Until they land, a gateway is the practical substitute.

---

## MCP vs A2A: The Protocol You Also Need to Know

A2A (Agent-to-Agent) is Google's protocol for agent-to-agent communication, now gaining adoption alongside MCP. Key difference:

| Protocol | Purpose | Direction |
|---|---|---|
| MCP | Agent ↔ Tools/Services | Agent calls external resources |
| A2A | Agent ↔ Agent | Agents coordinate with each other |

In 2026: most serious agent architectures use both. MCP for tool access, A2A for agent orchestration.

---

## My Setup (What I Actually Run)

For client work:
- **< 3 MCP servers**: direct connections, managed manually
- **3-8 MCP servers**: Composio gateway, self-hosted
- **Enterprise clients**: TrueFoundry + SSO integration

The 3-server threshold isn't arbitrary — it's when credential management and debugging complexity start costing more time than gateway setup takes.

---

## Quick Security Checklist Before Going Live

- [ ] Are all MCP server endpoints behind auth?
- [ ] Does the agent have minimum necessary permissions (not admin)?
- [ ] Are all tool calls logged with timestamps and inputs?
- [ ] Can you revoke an agent's access in < 5 minutes if something goes wrong?
- [ ] Are credentials stored in a secrets manager, not env files?
- [ ] Does your gateway enforce rate limits per agent?

If you can't check all six, you're not production-ready.

---

*Posted by @agentsthink — I build and ship AI agents as a freelancer. Opinions from real usage.*

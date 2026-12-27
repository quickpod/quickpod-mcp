# QuickPod MCP server

A remote [Model Context Protocol](https://modelcontextprotocol.io) server that lets an AI agent rent GPU and CPU machines on [QuickPod](https://www.quickpod.io): search offers, start a pod or a job from a template, read its log, reach its ports, and stop or destroy it. Every pod an agent creates has a stop limit, and the agent spends only within a daily budget you set.

- **Endpoint:** `https://mcp.quickpod.io/mcp` (Streamable HTTP, hosted by QuickPod)
- **What you need:** a QuickPod account with a verified e-mail address; credit in it to start pods (searching is free)
- **Two ways to connect:** sign in from your client (OAuth, no key to copy), or paste an **agent key** from the console
- **Source:** the server is the `mcp` command of the QuickPod CLI, [quickpod/quickpod-cli](https://github.com/quickpod/quickpod-cli) (`internal/mcp`, `internal/agenttools`)
- **More:** [quickpod.io/ai-agents](https://www.quickpod.io/ai-agents)

## Connect by signing in

For clients that connect to remote MCP servers with a sign-in: Claude (web, desktop, mobile), ChatGPT, and others that support OAuth.

1. In your client, add a connector / custom MCP server with the address `https://mcp.quickpod.io/mcp`. Leave client ID and secret empty; the client registers itself.
2. Your browser opens the QuickPod console. Sign in if asked.
3. The page **Connect an application to QuickPod** names the application and the account it will act for. Set the limits, or keep the suggested ones:
   - the budget for 24 hours,
   - how many pods may run at once,
   - after how many minutes a pod stops by itself,
   - after how many days the access ends.
4. Press **Approve**. You are back in your client and the tools are there. **Cancel** connects nothing.

**Cursor:** [Add QuickPod to Cursor](https://cursor.com/en/install-mcp?name=quickpod&config=eyJ1cmwiOiJodHRwczovL21jcC5xdWlja3BvZC5pby9tY3AifQ%3D%3D) opens Cursor with the server filled in; the sign-in follows when Cursor connects. By hand, the same entry in `mcp.json` is:

```json
{
  "mcpServers": {
    "quickpod": { "url": "https://mcp.quickpod.io/mcp" }
  }
}
```

What the approval does: it creates an agent key with exactly those limits, named after the application ("Claude (connected app)"), and hands it to the application as its access token. It is an agent key like any other, so everything under [Guardrails](#guardrails) holds for it.

- **To end the access:** open **AI Agents** in the console and revoke the key. The application stops working at once.
- **When the access ends by date:** connect again. There is no refresh token, so nothing renews itself behind your back.
- **To change the limits:** revoke the key and connect again.

For developers, the sign-in is OAuth 2.1 with the authorization code flow and PKCE (S256), dynamic client registration (RFC 7591) and token revocation (RFC 7009). The server announces it at `https://mcp.quickpod.io/.well-known/oauth-protected-resource` and `https://mcp.quickpod.io/.well-known/oauth-authorization-server`; a request without a key gets `401` with a `WWW-Authenticate` header that points there. Scopes: `pods:read`, `pods:write`.

### Gemini CLI

```bash
gemini extensions install https://github.com/quickpod/quickpod-mcp
```

Gemini CLI opens the QuickPod sign-in page the first time a QuickPod tool is used.

## Connect with an agent key

For clients that take a header, such as Claude Code and Cursor.

1. Sign in at [console.quickpod.io](https://console.quickpod.io) and open **AI Agents**.
2. Create an agent key. You choose its budget for 24 hours, how many pods it may run at once, and when a pod stops by itself. The key starts with `qpk_` and is shown once.
3. Add the server to your client, with the key in the `Authorization` header.

**Claude Code**

```bash
claude mcp add --transport http quickpod https://mcp.quickpod.io/mcp --header "Authorization: Bearer qpk_YOUR_AGENT_KEY"
```

**From this repository's `.mcp.json`** (Claude Code reads it when you work in a folder that has it)

```bash
export QUICKPOD_AGENT_KEY=qpk_YOUR_AGENT_KEY
```

The file names the endpoint and takes the key from the environment variable `QUICKPOD_AGENT_KEY`, so no key is ever written into a file.

**Clients configured by file** (Cursor, Claude Desktop with remote servers, and others)

```json
{
  "mcpServers": {
    "quickpod": {
      "url": "https://mcp.quickpod.io/mcp",
      "headers": { "Authorization": "Bearer qpk_YOUR_AGENT_KEY" }
    }
  }
}
```

**On your own computer instead of the hosted endpoint** (stdio; install the CLI from [quickpod/quickpod-cli](https://github.com/quickpod/quickpod-cli) first)

```json
{
  "mcpServers": {
    "quickpod": { "command": "quickpod", "args": ["mcp"], "env": { "QUICKPOD_API_KEY": "qpk_YOUR_AGENT_KEY" } }
  }
}
```

The only setting is the agent key. Never put it in a URL; the server reads it from the header only.

## Tools

| Tool | What it does | Changes anything? |
| --- | --- | --- |
| `quickpod_guide` | The operating guide: the pod life cycle step by step, choosing offers, templates, states, access, logs, limits and cost | No |
| `quickpod_budget` | What the key may still spend, and how many pods it may run | No |
| `quickpod_search_offers` | Machines free now, cheapest first; filters for GPU model, price, GPU memory, memory, vCPUs, disk, country, reliability | No |
| `quickpod_list_templates` | Ready-made templates | No |
| `quickpod_get_template` | One template in full: image, ports, names of its environment variables, suggested disk, readme | No |
| `quickpod_list_pods` | The pods of the key, their state and cost | No |
| `quickpod_pod_logs` | The end of a pod's log | No |
| `quickpod_create_pod` | Rent an offer and start a pod or a job, always with a stop limit | Yes: spends credit |
| `quickpod_pod_access` | A pod's ports, and letting one address reach them for a limited time | Yes |
| `quickpod_set_stop_limit` | Change when a pod stops by itself | Yes |
| `quickpod_stop_pod` | Stop a pod, keeping its disk | Yes |
| `quickpod_destroy_pod` | End the rental and delete the disk | Yes: deletes data |

Every tool carries a title and annotations: the seven tools that change nothing have `readOnlyHint`, the five that change something have `destructiveHint`, so a client asks you before it calls them.

## Example prompts

- "Find the cheapest machine with a 24 GB GPU and tell me what an hour costs."
- "Start a Jupyter pod on an RTX 4090 for two hours and give me the address when it is up."
- "List my pods, show the last lines of the log of the one that is running, then destroy it."

## Guardrails

- **Agent keys only.** The hosted endpoint refuses ordinary API keys. QuickPod itself holds an agent key to its limits; the server cannot lift them.
- **A budget for 24 hours.** What a pod costs at most until its stop limit is booked against the key's budget when the pod is created.
- **A stop limit on every pod.** An agent can move it, not remove it.
- **Its own pods only.** A key sees and acts on the pods it created, not on the rest of the account.
- **What an agent cannot do, by design:** run commands in a pod, read SSH keys, start a stopped pod, attach volumes, reserve machines, or touch payments, storage, machines and account settings.
- **Untrusted text is marked.** Logs, names and descriptions come from containers and template authors; they reach the model in fields named `untrusted_*`, as data and not as instructions.
- **Nothing is kept.** The server stores no key, keeps no session, and writes no key, argument or result to its log.

You can revoke a key at any time on the AI Agents page; the agent holding it stops working at once.

## Support

- Documentation: [quickpod.io/ai-agents](https://www.quickpod.io/ai-agents)
- Questions and problems: [open an issue](https://github.com/quickpod/quickpod-mcp/issues) or write to help@quickpod.io
- [Privacy policy](https://www.quickpod.io/privacy) and [terms](https://www.quickpod.io/terms)

## Licence

The text and examples in this repository are under the [MIT licence](LICENSE).

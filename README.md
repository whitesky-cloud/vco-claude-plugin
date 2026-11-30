# whitesky.cloud VCO plugin for Claude Code

Lets Claude Code work with your [whitesky.cloud](https://whitesky.cloud) infrastructure — cloudspaces, virtual machines, GPUs, disks, networking,
ingress, DNS and object storage — by asking in plain language. The plugin
installs and configures the open-source
[VCO MCP server](https://gitlab.whitesky.cloud/whitesky-oss/vco-mcp-server)
for you; it adds no code of its own.

> **This changes real infrastructure.** Most of the server's tools create,
> modify or delete resources, and one runs commands as root inside a VM. What
> Claude can actually do is decided by the role on the token you give it — use
> a read-only role if you only want answers. See [Permissions](#permissions).

## Install

In Claude Code:

```
/plugin marketplace add whitesky-cloud/vco-claude-plugin
/plugin install whitesky-vco@whitesky-vco
/plugin configure whitesky-vco@whitesky-vco
/reload-plugins
```

Installing from the `/plugin` menu asks for the three values below; the typed
`/plugin install` does not, so run `/plugin configure` to set them:

| Setting | What it is |
|---|---|
| VCO API URL | Your VCO's API base, e.g. `https://console.example.com/api/1` |
| IAM URL | The IAM host that issued your token, e.g. `https://iam.example.com` |
| Service-account token | A VCO service-account JWT. Stored in your system credential store, never in a settings file. |

Then run `/mcp` — `plugin:whitesky-vco:vco` should be connected. Ask it
*"which VMs are running?"* to check.

**Requirements:** Node.js 22 or later on your `PATH` (the server runs through
`npx`), and a service account on your VCO. The server works in **Claude Code**
and in Cowork sessions that run on your own computer. In Claude chat (claude.ai
and the desktop app's chat) local MCP servers are not loaded, so the plugin does
nothing there.

**Token expiry:** a token issued without the `offline_access` scope cannot be
refreshed and stops working when it expires. Issue one with `offline_access`,
or re-enter a fresh token from `/plugin` when it lapses.

## What it runs, and where data goes

- On start, Claude Code runs exactly
  `npx -y @whitesky.cloud/vco-mcp-server@0.2.0` — a pinned version of the
  [npm package](https://www.npmjs.com/package/@whitesky.cloud/vco-mcp-server),
  built from the public source linked above. `npx` downloads it from the npm
  registry the first time.
- The server talks to **two hosts only: the VCO URL and the IAM URL you
  configure**, using your token. It also fetches the product documentation from
  your VCO's own docs site when Claude searches the docs.
- It sends nothing to whitesky.cloud, GIG.tech, Anthropic or anyone else, and
  collects no telemetry. What Claude does with tool results is governed by your
  Claude settings, as with any other tool.
- Credentials are redacted from its logs, and API errors are scrubbed of tokens
  before Claude sees them.

## Permissions

Claude Code decides whether a tool call needs your approval from permission
rules matching tool names. By default every tool asks. To let the read-only
tools run without asking — and keep every create, change and delete behind a
prompt — generate the rules and merge them into your project's
`.claude/settings.json`:

```bash
npx -y @whitesky.cloud/vco-mcp-server@0.2.0 --allow-rules plugin_whitesky-vco_vco
```

The rules are generated from each tool's tier, one rule per read tool, so no
pattern can quietly cover a delete.

## Tools

The full list — 131 tools, each with its arguments, what it returns and whether
it reads, writes or destroys — is in the
[tool reference](https://gitlab.whitesky.cloud/whitesky-oss/vco-mcp-server/-/blob/main/README.md#tools).
Known behaviours of the platform worth knowing before you rely on it are in
[LIMITATIONS](https://gitlab.whitesky.cloud/whitesky-oss/vco-mcp-server/-/blob/main/LIMITATIONS.md).

## Support

Report problems at
[gitlab.whitesky.cloud/whitesky-oss/vco-mcp-server/-/issues](https://gitlab.whitesky.cloud/whitesky-oss/vco-mcp-server/-/issues).
Security issues: see
[SECURITY.md](https://gitlab.whitesky.cloud/whitesky-oss/vco-mcp-server/-/blob/main/SECURITY.md).

## License

Apache-2.0. Copyright 2026 GIG.tech NV (whitesky.cloud).

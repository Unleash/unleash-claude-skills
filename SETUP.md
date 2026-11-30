# Setup

This plugin drives the **Unleash MCP server** — connect that once and every skill works. Follow these steps after installing.

## 1. Prerequisites

- An **Unleash instance** (Cloud or self-hosted) with API access.
- For the local (stdio) transport: **Node.js 24+** and a **personal access token (PAT)** with permission to create and manage flags. The remote transport needs neither: you log in through your browser instead.

## 2. Connect the MCP server

- **Plugin install (Claude Code):** the bundled `.mcp.json` registers the server automatically — you only need to set the environment variables in step 3.
- **Plugin install (Devin):** `.devin-plugin/plugin.json` registers the server as `unleash`. In Devin Cloud, enter the two values from step 3 when you connect it in Customize → MCPs; in the Devin CLI, set them as in step 3. See [Use with Devin](README.md#use-with-devin).
- **Plugin install (Antigravity):** `mcp_config.json` registers the server as `unleash_mcp`. The plugin installs turned off; when you turn it on, Antigravity asks for the two values from step 3. See [Use with Antigravity](README.md#use-with-antigravity).
- **Standalone / other agents:** register the server yourself under the key `unleash`:

  ```bash
  claude mcp add unleash -- npx -y '@unleash/mcp@^0.6.0'
  ```

  (or your agent's MCP-config equivalent). For the remote HTTP transport, see [`examples/mcp.remote.json`](examples/mcp.remote.json).

## 3. Set credentials

```bash
export UNLEASH_BASE_URL=https://your-instance.getunleash.io   # the instance root, without /api
export UNLEASH_PAT=your-personal-access-token
```

For a reusable setup, keep these in `~/.unleash/mcp.env` and source it from your shell profile — see the [README](README.md#connect-the-local-server).

## 4. Verify

Restart your agent, then ask: *"list my Unleash projects."* If it returns your projects, setup is complete. If the Unleash tools aren't available, re-check the environment variables and that the MCP server is connected (in Claude Code, run `/mcp`; in the Devin CLI, run `devin mcp list`; in Antigravity, run `agy plugin list`).

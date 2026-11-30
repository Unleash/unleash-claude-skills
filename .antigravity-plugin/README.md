# Unleash for Antigravity

Put risky changes behind [Unleash](https://www.getunleash.io) feature flags, roll them out gradually, and take the flags out of your code once they've done their job. The plugin brings [FeatureOps](https://featureops.io) practices into Antigravity through the [Unleash MCP server](https://github.com/Unleash/unleash-mcp).

## What's included

| Skill | Invoke | What it does |
|---|---|---|
| `featureops` | `/unleash:featureops` | Decides whether a change needs a flag, finds an existing flag before creating one, wraps code behind it, plans progressive rollouts, removes flags from the code, and audits stale flags. Starts on its own when you talk about feature flags, rollouts or kill switches. |
| `migrate-gitlab-flags` | `/unleash:migrate-gitlab-flags <app-dir>` | Migrates a codebase from GitLab Feature Flags to Unleash: inventory, provisioning, SDK rewrite and behavior-parity checks. Runs only when you invoke it. |

The plugin also registers the local Unleash MCP server as `unleash_mcp`.

## Before you start

- An Unleash instance, Cloud or self-hosted, including open source.
- A [personal access token](https://docs.getunleash.io/concepts/api-tokens-and-client-keys#personal-access-tokens) that can create and manage flags.
- Node.js 24 or later: the server runs through `npx` on your machine.

## Set up

1. Install the plugin. It starts turned off, because its server needs your credentials.
2. Turn it on: in the app, open **Customizations → Installed**; in the CLI, run `/plugin`, open **Installed** and press Space on **Unleash**. Enter:
   - **Unleash URL**: your instance's root URL, without `/api`.
   - **Unleash personal access token**.
3. Ask: *"list my Unleash projects"*.

## Tool approvals

Antigravity asks before each MCP tool call, and a plugin can't pre-approve tools. To stop the prompts for the read-only Unleash tools, add these allow rules: in the app under **Settings → Global Permissions**, or in the CLI with `/permissions` or in `~/.gemini/antigravity-cli/settings.json`:

```json
{
  "permissions": {
    "allow": [
      "mcp(unleash_mcp/search)",
      "mcp(unleash_mcp/inspect)",
      "mcp(unleash_mcp/evaluate)",
      "mcp(unleash_mcp/audit)",
      "mcp(unleash_mcp/docs)"
    ]
  }
}
```

Don't allow the write tools (`release`, `kill_switch`, `experiment`, `manage_flag`, `configure`). The skills present a plan and wait for your confirmation before any write to Unleash.

## Team policy

Flag naming, flag types and lifetimes, rollout steps and staleness windows come from a policy you can override per project in `.unleash/featureops.md` or per user in `~/.unleash/featureops.md`. Set only the values you change; the [shipped defaults](https://github.com/Unleash/unleash-claude-skills/blob/main/skills/featureops/references/policy-defaults.md) list every value.

## More

- Full documentation, including Claude Code and Devin: <https://github.com/Unleash/unleash-claude-skills>
- Support: <support@getunleash.io>, or [GitHub issues](https://github.com/Unleash/unleash-claude-skills/issues)
- License: Apache-2.0

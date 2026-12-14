![Airtasker](./images/airtasker-logo.svg)

# Airtasker MCP Server

Let AI agents do things on Airtasker — browse and post tasks, make and review offers, hire a Tasker — all through an MCP server.

## What you can do

### Tools

The hosted server is version 1.1.0. The hint columns show the MCP tool annotations each tool declares.

| Tool | What it does | Read-only | Destructive | Open world |
|------|---|---|---|---|
| `browse_tasks` | Search the Airtasker marketplace | Yes | No | No |
| `get_task` | Pull full task details | Yes | No | No |
| `post_task` | Post a new task | No | No | Yes |
| `get_my_tasks` | See your tasks | Yes | No | No |
| `get_offers` | Check offers on your tasks | Yes | No | No |
| `get_offer_replies` | Read the conversation under an offer on your task | Yes | No | No |
| `accept_offer` | Hire a Tasker and escrow payment | No | Yes | No |
| `make_offer` | Make an offer on a task as a Tasker | No | No | Yes |
| `get_profile` | Look up a public user profile | Yes | No | No |

### Skills

| Skill | What it does |
|-------|---|
| `post-task` | Guided conversation that collects job details, location, timing, and budget — then posts via `post_task`. |

## What you need

**To get started:**
- An Airtasker account

**To post a task:**
- Airtasker credits to cover the task, or
- A payment method set up, or
- An Airtasker membership

**To make an offer:**
- A bank account and billing address on your Airtasker account
- A mobile number, for in-person tasks

## Security

Your data is protected:
- HTTPS with TLS 1.2 or later keeps everything encrypted
- OAuth 2.0 and API tokens control what the server can access
- The MCP token has limited permissions — it only does what you'd expect it to

### What the token can do

The MCP server can browse public content and access your private info (your tasks, offers on your tasks, profile details). It can't touch anything else.

Specifically:
- Browse tasks
- View public task info
- Access your tasks and their private details
- View offers on your tasks and the replies under them
- Accept an offer (this charges the connection fee for non-members)
- Make an offer on someone else's task (the offer is publicly visible on the task)

## Set it up

1. Point your agent here: `https://mcp.airtasker.com/mcp`
2. Authenticate through OAuth first
3. You're ready to go — the server streams data and sends responses in real time

### For Claude Code

Install as a plugin (recommended):

```
/plugin marketplace add airtasker/airtasker-mcp-server
/plugin install airtasker@airtasker
```

Then run `/mcp` to complete the OAuth login.

Or add the MCP server manually:

```
claude mcp add --transport http airtasker https://mcp.airtasker.com/mcp
```

### For Cursor

Install the Airtasker plugin from the Cursor Marketplace, or add the MCP server manually in `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "airtasker": {
      "url": "https://mcp.airtasker.com/mcp"
    }
  }
}
```

Cursor opens the OAuth login the first time the server connects.

### For ChatGPT

Find **Airtasker** in the ChatGPT apps directory and connect your Airtasker account.

## How to use Airtasker Skills

### `/airtasker:post-task`
Guides you through posting a task on Airtasker — capturing job details, location, timing, and budget, then submitting via the Airtasker MCP server.

```
/airtasker:post-task
/airtasker:post-task help moving a 2-bedroom apartment
```

## Plugin packages

Each client reads its own manifest:

| Client | Manifest |
|--------|---|
| Claude Code | `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` |
| Cursor | `.cursor-plugin/plugin.json` |
| ChatGPT and Codex | `.codex-plugin/plugin.json` |

### Releasing a ChatGPT plugin update

Tool changes go live without a new plugin version. Deploy the MCP server, then in the OpenAI Platform open the plugin, select **MCPs** and **Rescan**. OpenAI also scans the server daily. A new tool stays unavailable until it passes OpenAI's checks.

Metadata changes (description, links, category) need a new package version:

1. Edit `.codex-plugin/plugin.json` and bump `version` (for example, `1.0.0` to `1.1.0`).
2. Zip the package, including the `.codex-plugin` folder.
3. In the OpenAI Platform, open the plugin and select **Create draft from ZIP**.
4. Resolve any blocking findings, submit for review, then publish.
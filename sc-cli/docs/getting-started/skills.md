---
sidebar_position: 4
---

# Agent Skills

The Solace Cloud CLI has a companion set of **Agent Skills**: instruction packages that teach AI coding assistants (such as Claude Code) how to drive `sc` correctly. With the skills installed, you can ask your assistant things like *"create a Developer broker service on AWS in us-east-1"* or *"give my order service publish access to `acme/orders/>`"*. It then picks the right commands, flags, and values instead of guessing.

The skills call the local `sc` CLI directly. No MCP server is required.

Source code and issues: [dishantlangayan/solace-cloud-cli-skills](https://github.com/dishantlangayan/solace-cloud-cli-skills).

## Prerequisites

- The `sc` CLI [installed](./installation.md) and on your `PATH` (check with `sc --version`).
- A Solace Cloud API token. The `getting-started` skill can walk you through `sc account login`, or see [Authenticating with Solace Cloud](./sc-authentication.md).

## Available skills

| Skill | Use it when you want to… |
|---|---|
| `getting-started` | Sign in, manage orgs and aliases, connect to a broker, or fix an authentication error |
| `choose-service-type` | Pick a service class, cloud provider, and region before creating a service |
| `create-service-and-environments` | Create an event broker service, or create and use environments |
| `naming-conventions` | Name topics, queues, client usernames, client profiles, or ACL profiles |
| `client-access-setup` | Give an application credentials and permissions on a broker |

## Install in Claude Code

From a terminal:

```bash
claude plugin marketplace add dishantlangayan/solace-cloud-cli-skills
claude plugin install solace-cloud-cli@solace-cloud-cli-skills
```

Or from inside a Claude Code session:

```
/plugin marketplace add dishantlangayan/solace-cloud-cli-skills
/plugin install solace-cloud-cli@solace-cloud-cli-skills
```

Auto-update is off by default for third-party marketplaces. Enable it from `/plugin` → Marketplaces, or pull updates manually:

```bash
claude plugin update solace-cloud-cli@solace-cloud-cli-skills
```

## Install in other tools

The skills follow the open [Agent Skills](https://agentskills.io) specification. For VS Code with GitHub Copilot and OpenAI Codex, which read `.agents/skills/`, clone the skills repository and export a copy into your project:

```bash
git clone https://github.com/dishantlangayan/solace-cloud-cli-skills.git
cd solace-cloud-cli-skills
node scripts/export-portable.mjs /path/to/your/project
```

This writes `.agents/skills/solace-<skill-name>/` for each skill. Cursor and Kiro use different file formats, so the skill text carries over but its frontmatter needs rewriting. There is no automated conversion yet.

## Getting started

1. **Install the CLI and the skills** using the steps above.
2. **Start your assistant** in any project directory.
3. **Ask in plain language.** Skills activate automatically when a request matches, for example:
   - *"Sign me in to Solace Cloud and set my default org."* → `getting-started`
   - *"Which service class do I need for 500 connections?"* → `choose-service-type`
   - *"Create a dev and a prod environment, then a broker in dev."* → `create-service-and-environments`
   - *"Is `acme/orders/created/v1/{orderId}` a good topic?"* → `naming-conventions`
   - *"Let my service connect and subscribe only to `acme/orders/>`."* → `client-access-setup`
4. **Or invoke a skill directly** in Claude Code by name, for example `/solace-cloud-cli:getting-started`.

:::tip
If you are brand new, start with `getting-started`. Most other skills assume an organization is already configured.
:::

:::note
Some skills use `sc missionctrl service-class list`, `sc missionctrl datacenter list`, and `sc missionctrl broker-version list`. If your installed CLI predates those commands, the skills fall back to documented values and say so. Update the CLI with `npm install -g @dishantlangayan/solace-cloud-cli` for the best results.
:::

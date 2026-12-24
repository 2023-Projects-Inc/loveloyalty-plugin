# Love Loyalty plugin for AI tools

This plugin connects an AI coding tool to the Love Loyalty app of a Shopify store, so that the
merchant can ask the tool about their loyalty program and let it make changes. It works with Claude
Code, Codex, Cursor (Grok Build) and Antigravity.

It holds two things:

- **The server entry.** The address of the Love Loyalty MCP server, `https://api.loveloyalty.app/mcp`.
  The tool signs in through the browser; the plugin holds no key.
- **The skill `loveloyalty`.** Working guides for the AI tool: setting up the program, helping a
  customer, reporting, storefront texts and reading the help centre.

The server works without the plugin too. The plugin adds the guides.

## What the AI tool can do

- Read the program settings, customers, their history and the loyalty analytics.
- With full access: change rules, rewards, VIP tiers, memberships and referral settings; adjust a
  customer's points, rewards, tier and membership; change storefront texts, translations and style;
  change integration settings; start a customer export.

Not possible through the server: changing the plan, entering API keys, connecting an integration,
and steps in Shopify's theme editor. The tool gives the merchant the admin page for these.

## Before you install

- The store needs an active Love Loyalty plan.
- A staff member who can open the Love Loyalty app in the Shopify admin approves the connection.

## Install

**Claude Code**

```
/plugin marketplace add 2023-Projects-Inc/loveloyalty-plugin
/plugin install loveloyalty@loveloyalty
```

Without the plugin:
`claude mcp add --transport http --scope user loveloyalty https://api.loveloyalty.app/mcp`

**Codex**

```
codex plugin marketplace add https://github.com/2023-Projects-Inc/loveloyalty-plugin.git
codex plugin add loveloyalty@loveloyalty
```

Without the plugin: `codex mcp add loveloyalty --url https://api.loveloyalty.app/mcp`

**Antigravity**

```
agy plugin install https://github.com/2023-Projects-Inc/loveloyalty-plugin
```

Without the plugin: `agy mcp add -t http loveloyalty https://api.loveloyalty.app/mcp`

**Cursor (Grok Build)**

Add the server to `.cursor/mcp.json` in the project, or to `~/.cursor/mcp.json` for all projects:

```json
{ "mcpServers": { "loveloyalty": { "url": "https://api.loveloyalty.app/mcp" } } }
```

Then copy the folder `skills/loveloyalty` of this repository into `.cursor/skills/`.

The "AI connections" page of the Love Loyalty app shows the same steps.

## Sign in

1. Start the sign-in in the AI tool. Claude Code and Antigravity: `/mcp`, then choose `loveloyalty`.
   Codex: `codex mcp login loveloyalty`. Cursor opens the browser at the first use.
2. The browser shows the Love Loyalty sign-in page. Choose one of two ways:
   - **Approve in Shopify.** The approval page opens inside the Shopify admin and shows the name of
     the AI tool and the store.
   - **Paste a sign-in code.** Create the code on the "AI connections" page of the Love Loyalty app
     and paste it on the sign-in page. A code works once, for 10 minutes. Anyone who has it can
     connect an AI tool to the store, so do not send it to anyone. Use this way to choose the store
     when your Shopify account has several.
3. Choose the access level:
   - **Read-only:** the tool can read settings, customers and analytics.
   - **Full access:** the tool can also change settings and customers.

   An AI tool that asks for read access only gets a read-only connection, whichever level you choose.

The "AI connections" page lists every connected tool with the staff member who approved it, and has
a Disconnect button. A connection ends on its own when the AI tool has not renewed its sign-in for
30 days (a tool in regular use renews it by itself), and after one year at the latest.

## Good to know

- What the AI tool reads, including customer data, is sent to the provider of that AI tool.
- Changes are live at once: a points adjustment, a discount code or a new storefront text reaches
  customers immediately. The tool is instructed to tell you what it will do and to ask first; keep
  your AI tool's own approval prompts on for the write tools.
- The customer export contains personal data. The tool may download the file for you, and it is
  instructed not to read it.
- Help for the app itself: https://help.loveloyalty.app/en/

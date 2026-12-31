# contentgrove for AI assistants

contentgrove shows which YouTube videos bring clicks, booked calls, leads and revenue. This plugin teaches your assistant to set it up and work with it, in the chat.

## What you can ask

| Skill | What it does | Try |
|---|---|---|
| `contentgrove-setup` | Guides you from an empty workspace to a confirmed test event | "Set up contentgrove for my channel." |
| `contentgrove-install` | Puts the tracking code on your website and checks that it works | "Is contentgrove tracking working on my thank-you page?" |
| `contentgrove-links` | Finds links that aren't tracked yet and creates tracking links for your videos | "Which links in my video descriptions aren't tracked?" |
| `contentgrove-reports` | Reports on videos, links, leads and revenue | "Which videos brought the most revenue last month?" |

## Install

You need a contentgrove account. The plugin brings the skills and the connection to contentgrove, and your assistant asks you to sign in the first time.

If your assistant has no plugins, install the skills alone:

```
npx skills add contentgroveHQ/skills
```

Then connect the MCP server `https://app.contentgrove.io/api/mcp`. The steps for each assistant are in the [help center](https://help.contentgrove.io/ai-mcp/connect).

## What the plugin runs, sends and fetches

- **Runs:** nothing on your computer. The plugin is text for your assistant and the address of one server. It has no scripts and no hooks. If your assistant can edit your website's code, it adds the tracking code there when you ask.
- **Sends:** your assistant's requests go to contentgrove at `https://app.contentgrove.io/api/mcp`, with the access you gave when you signed in. That includes the names, links and events you ask it to create.
- **Fetches:** your contentgrove data, such as videos, links, events and reports. When you ask to check a web page, contentgrove's server opens that page.

The assistant can only change what your role and your connection allow, and you can disconnect it at any time under **Settings → AI assistants** in contentgrove.

## Help

[Help center](https://help.contentgrove.io) · [support@contentgrove.io](mailto:support@contentgrove.io) · [Privacy](https://contentgrove.io/privacy) · [Terms](https://contentgrove.io/terms)

Licence: MIT

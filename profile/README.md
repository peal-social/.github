<p align="center">
  <a href="https://peal.social"><img src="https://raw.githubusercontent.com/peal-social/peal/main/.github/logo/peal-mark.svg" alt="Peal" width="72" height="72" /></a>
</p>

<h1 align="center">Turn agents into marketers</h1>

<p align="center">
  Peal is the modern marketing infrastructure for teams and agents.
</p>

<p align="center">
  <a href="https://app.peal.social/onboarding/welcome">Start for free</a> ·
  <a href="https://peal.social/docs/">Docs</a> ·
  <a href="https://peal.social/pricing/">Pricing</a> ·
  <a href="https://discord.gg/VBZ5pPT9ss">Discord</a>
</p>

<p align="center">
  <a href="https://peal.social">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/peal-social/peal/main/packages/site/public/docs/screenshots/calendar-dark.webp" />
      <img src="https://raw.githubusercontent.com/peal-social/peal/main/packages/site/public/docs/screenshots/calendar-light.webp" alt="A week of posts in Peal's calendar" width="860" />
    </picture>
  </a>
</p>

Peal is open source. You can use it in the browser, through an AI agent, or from your own code:

- Write a post once and schedule it to LinkedIn, X, Instagram, Facebook, TikTok, YouTube, Threads, and Bluesky.
- Follow Meta Ads and Google Ads results. Editors and agents can propose changes, and nothing runs until an owner approves it.
- Send clients a review link. They can approve posts without an account.

## Get started

### In the browser

[Create a workspace](https://app.peal.social/onboarding/welcome) on Peal Cloud, connect an account, and [schedule your first post](https://peal.social/docs/quickstart/). The Free plan connects three accounts. If you'd rather run Peal on your own server, [install it with Docker Compose](https://peal.social/docs/self-hosting/).

### With an AI agent

Add Peal's MCP server to Claude, Cursor, Codex, VS Code, or any other app that supports MCP:

```text
https://api.peal.social/api/mcp
```

In Claude Code, that's one command:

```sh
claude mcp add --transport http peal https://api.peal.social/api/mcp
```

A browser window opens so a workspace owner can sign in and choose the workspace. Agents can draft and schedule posts, but [some actions always need a person](https://peal.social/docs/agents/permissions/#what-always-needs-a-person). Here is the [setup for each app](https://peal.social/docs/mcp/).

### From your code

Create an API key in **Settings > API Keys**, set it as `PEAL_API_KEY`, and install the TypeScript SDK. The `alpha` tag is the version that works with the current API.

```sh
npm install @peal-social/sdk@alpha
```

This saves a draft for a connected LinkedIn account:

```ts
import { PealClient } from "@peal-social/sdk";

const peal = new PealClient(); // reads PEAL_API_KEY

await peal.posts.create({
  input: {
    workspaceId: "ws_northstar",
    postId: "post_winter_menu",
    idempotencyKey: "winter_menu",
    parts: [{ text: "Our winter blend is back.", mediaIds: [] }],
    targets: [
      {
        targetId: "tgt_linkedin",
        platform: "linkedin",
        socialAccountId: "conn_li_northstar",
      },
    ],
  },
});
```

The [API quickstart](https://peal.social/docs/api-quickstart/) shows where to find your IDs and how to schedule the draft, in TypeScript, Python, and cURL.

## Repositories

| Repository | What it's for | Licence |
| --- | --- | --- |
| [peal](https://github.com/peal-social/peal) | The server, web app, MCP server, command line, and docs | AGPL-3.0 |
| [peal-typescript-sdk](https://github.com/peal-social/peal-typescript-sdk) | Use the API from TypeScript and JavaScript | Apache-2.0 |
| [peal-python-sdk](https://github.com/peal-social/peal-python-sdk) | Use the API from Python, sync or async | Apache-2.0 |
| [peal-n8n](https://github.com/peal-social/peal-n8n) | Peal nodes for n8n workflows | MIT |
| [peal-make](https://github.com/peal-social/peal-make) | Peal modules for Make scenarios | Apache-2.0 |
| [peal-zapier](https://github.com/peal-social/peal-zapier) | Peal triggers and actions for Zaps | Apache-2.0 |
| [homebrew-tap](https://github.com/peal-social/homebrew-tap) | Homebrew and Scoop files for the command line | Apache-2.0 |

Each README has the install steps.

## Links

- [API and SDKs](https://peal.social/docs/sdk-and-api/) and [OpenAPI file](https://api.peal.social/openapi.json)
- [Changelog](https://peal.social/changelog/), [roadmap](https://github.com/orgs/peal-social/projects/1), and [service status](https://status.peal.social)
- [Ask a question or suggest something](https://github.com/peal-social/peal/discussions), or [read how to contribute](https://github.com/peal-social/peal/blob/main/.github/CONTRIBUTING.md)
- Report a security problem to [security@peal.social](mailto:security@peal.social), never in a public issue. See the [security policy](https://github.com/peal-social/peal/blob/main/SECURITY.md).

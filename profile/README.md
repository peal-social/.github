<!-- prettier-ignore -->
<div align="center">

<a href="https://peal.social">
  <img src="https://raw.githubusercontent.com/peal-social/peal/main/.github/logo/peal-cube.svg" alt="Peal" width="112" height="112" />
</a>

# Peal

_Open-source social media scheduling platform and unified API for teams, developers, and AI agents._

[![@peal-social/sdk on npm](https://img.shields.io/npm/v/@peal-social/sdk?style=flat-square&label=%40peal-social%2Fsdk&color=ffca00)](https://www.npmjs.com/package/@peal-social/sdk)
[![@peal-social/cli on npm](https://img.shields.io/npm/v/@peal-social/cli?style=flat-square&label=%40peal-social%2Fcli&color=b9a6ff)](https://www.npmjs.com/package/@peal-social/cli)
[![@peal-social/n8n-nodes-peal on npm](https://img.shields.io/npm/v/@peal-social/n8n-nodes-peal?style=flat-square&label=n8n&color=7c84f7)](https://www.npmjs.com/package/@peal-social/n8n-nodes-peal)
<br />
[![OpenAPI 3.1](https://img.shields.io/badge/OpenAPI-3.1-415eee?style=flat-square)](https://docs.peal.social/reference)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue?style=flat-square)](https://github.com/peal-social/peal/blob/main/LICENSE.md)
[![Discord](https://img.shields.io/badge/Discord-Join-5865f2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/VBZ5pPT9ss)

[Quick start](#quick-start) • [Platforms](#platforms) • [Agents & CLI](#agents-and-cli) • [Self-hosting](#self-hosting) • [Repositories](#repositories) • [Resources](#resources)

</div>

Peal is an open-source (Apache-2.0) platform for scheduling social posts, publishing blog articles, answering inbox comments and messages, and tracking organic and paid performance across channels. Use the web app with your team, or automate workspaces through the OpenAPI 3.1 HTTP API, TypeScript SDK, CLI, remote MCP server, and n8n nodes.

> [!NOTE]
> Peal is built in the open and has not reached its first stable release yet. [Peal Cloud](https://app.peal.social) is available in early preview (your first 2 connected accounts are free with no credit card required), or you can [self-host](#self-hosting) from source today. See the [roadmap](https://github.com/orgs/peal-social/projects/1) for what comes next.

## Quick start

Install the official zero-dependency TypeScript SDK:

```sh
npm install @peal-social/sdk
```

List your connected social accounts and schedule a post with idempotency protection:

```ts
import { createPeal, postsCreate, socialAccountsList } from "@peal-social/sdk";

const client = createPeal({ apiKey: process.env.PEAL_API_KEY ?? "" });

const { data: accounts } = await socialAccountsList({
  client,
  throwOnError: true,
});
const active = accounts.items.find(({ status }) => status === "active");

if (active) {
  const { data: post } = await postsCreate({
    client,
    throwOnError: true,
    headers: { "idempotency-key": crypto.randomUUID() },
    body: {
      content: { parts: [{ text: "Hello from Peal!" }] },
      targets: [{ socialAccountId: active.id }],
      schedule: {
        type: "wallClock",
        date: "2027-01-15",
        time: "09:30",
        timeZone: "Europe/Paris",
      },
    },
  });

  console.log(post.id, post.status);
}
```

<details>
<summary><strong>Use plain HTTP with curl (any language)</strong></summary>

Every endpoint is documented in the [OpenAPI 3.1 specification](https://peal.social/openapi.json) and works with a bearer token and JSON:

```sh
# List connected social accounts in the key's workspace
curl https://app.peal.social/api/v1/social-accounts \
  -H "Authorization: Bearer $PEAL_API_KEY"

# Publish now with an Idempotency-Key so retries never create duplicates
curl https://app.peal.social/api/v1/posts \
  -H "Authorization: Bearer $PEAL_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{
    "content": { "parts": [{ "text": "Hello from Peal!" }] },
    "targets": [{ "socialAccountId": "SOCIAL_ACCOUNT_ID" }],
    "schedule": { "type": "now" }
  }'
```

</details>

## Platforms

Peal posts to 12 social networks and 3 chat platforms, publishes articles to 4 blog platforms, and connects 2 ad networks. Every character counting engine, media constraint, and post format rule is generated from code in the [2026 Platform Specs & Limits Reference](https://peal.social/platform-specs/) and [Platforms docs](https://docs.peal.social/platforms).

### Social networks

| Network                     | `platform`       | Publish |    Analytics    | Inbox                                               |
| --------------------------- | ---------------- | :-----: | :-------------: | --------------------------------------------------- |
| Mastodon                    | `mastodon`       |    ✓    |        ✓        | Comments, direct messages                           |
| Bluesky                     | `bluesky`        |    ✓    |        ✓        | Comments, direct messages                           |
| LinkedIn (profiles & pages) | `linkedin`       |    ✓    |  Company pages  | Page comments (awaiting LinkedIn)                   |
| X                           | `x`              |    ✓    | Operator opt-in | -                                                   |
| Threads                     | `threads`        |    ✓    |        ✓        | -                                                   |
| Instagram                   | `instagram`      |    ✓    |        ✓        | Comments, messages, private replies (awaiting Meta) |
| Facebook Pages              | `facebook`       |    ✓    |        ✓        | Comments, messages, private replies (awaiting Meta) |
| TikTok                      | `tiktok`         |    ✓    |        ✓        | -                                                   |
| YouTube                     | `youtube`        |    ✓    |        ✓        | Comments (awaiting Google)                          |
| Pinterest                   | `pinterest`      |    ✓    |        ✓        | -                                                   |
| Snapchat                    | `snapchat`       |    ✓    |        -        | -                                                   |
| Google Business Profile     | `googleBusiness` |    ✓    |        -        | Reviews (awaiting Google)                           |

> [!NOTE]
> "Awaiting" marks features already built in Peal that stay disabled until the platform approves the server's app. Direct messages stay off by default, are enabled per channel by an owner or admin, and expire after 30 days ([Inbox](https://docs.peal.social/guides/engage/inbox)).

### Chats, websites, and ads

| Category     | Platforms                                                                                                     | Capabilities                                                                                                                       |
| ------------ | ------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| **Chats**    | Discord (`discord`), Telegram (`telegram`), Slack (`slack`)                                                   | Publish posts, threads, and media; edit and delete (no analytics or inbox)                                                         |
| **Websites** | Self-hosted WordPress (`wordpress`), WordPress.com (`wordpressCom`), DEV (`devto`), Hashnode Pro (`hashnode`) | Publish, schedule, draft, and unpublish formatted articles with tags, categories, and featured images                              |
| **Ads**      | Meta (awaiting Meta), Google Ads                                                                              | Sync campaigns and daily metrics beside organic posts; boost Facebook Page and Instagram posts within an owner-set monthly ceiling |

## Agents and CLI

| Interface                | Setup                                                                           | What it covers                                                                                                                                                                                                                             |
| ------------------------ | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Remote MCP server**    | `https://app.peal.social/api/mcp` (Streamable HTTP, OAuth 2.1)                  | Curated per-provider tool catalog: 35 core tools for Claude, ChatGPT, Codex, and Cursor; 129 safe tools on `full`, Hermes, and OpenClaw ([MCP docs](https://docs.peal.social/developers/mcp))                                              |
| **Agent plugin & skill** | `/plugin marketplace add peal-social/peal` or `npx skills add peal-social/peal` | Official plugin manifests and [Agent Skill](https://github.com/peal-social/peal/blob/main/packages/peal-skills/skills/peal/SKILL.md) for Claude Code, Cursor, Codex, Hermes, and OpenClaw ([AI agents guide](https://peal.social/agents/)) |
| **`peal` CLI**           | `brew install peal-social/tap/peal` or `npm install -g @peal-social/cli`        | Drafts, scheduling, media uploads, analytics, inbox, and workspace management from terminals or CI/CD; also ships via `cli.peal.social`, Scoop, and `ghcr.io/peal-social/peal-cli` ([CLI docs](https://docs.peal.social/developers/cli))   |
| **n8n community nodes**  | `@peal-social/n8n-nodes-peal` (MIT license)                                     | Action node for posts, media, accounts, and analytics, plus a verified webhook trigger node ([n8n docs](https://docs.peal.social/developers/n8n))                                                                                          |

> [!TIP]
> Grant `workspace:write` without `workspace:publish` when connecting an AI agent so it can prepare drafts and media alt text while humans review and publish. Destructive actions, billing settings, and ad spend stay human-only.

## Self-hosting

Self-hosting Peal is free under the Apache License 2.0 with no account or feature limits. Peal deploys via the [Alchemy](https://alchemy.run) App stack onto a single-node Docker swarm over SSH. You bring an S3-compatible object store and SMTP or Resend for email; the stack deploys Postgres, the API, Effect Cluster runners, the web app, optional OpenTelemetry collection, and Caddy with automatic Let's Encrypt HTTPS.

```sh
git clone https://github.com/peal-social/peal.git
cd peal
bun install --frozen-lockfile

# Export stage settings (PEAL_STAGE_KIND=self-host, PUBLIC_URL, MAIL_FROM,
# PEAL_DOCKER_HOST, S3 and email credentials), then plan and deploy:
cd packages/peal-stacks/app
alchemy plan --stage <stage>
alchemy deploy --stage <stage>
```

Billing, captcha, AI writing assistant, ads, and telemetry stay off until configured. See the [self-hosting guide](https://docs.peal.social/self-hosting) and [environment variables reference](https://docs.peal.social/self-hosting/environment-variables).

## Repositories

| Repository                                                                  | Description                                                                                                                                                                                                 |
| --------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **[peal-social/peal](https://github.com/peal-social/peal)**                 | The main monorepo: server, web app, API contract, TypeScript SDK, CLI, MCP server, agent plugins and skills, n8n nodes, docs, marketing site, blog, and Alchemy stacks. Open issues and pull requests here. |
| **[peal-social/homebrew-tap](https://github.com/peal-social/homebrew-tap)** | Homebrew formula and Scoop bucket for the `peal` CLI, updated automatically on each release.                                                                                                                |

## Resources

- **Product & pricing:** [peal.social](https://peal.social) • [Pricing](https://peal.social/pricing/) (first 2 connected accounts free; $4/$2/$1 graduated monthly bands; unlimited members, workspaces, and posts) • [Status](https://status.peal.social)
- **Documentation & specs:** [Docs](https://docs.peal.social) • [API reference](https://docs.peal.social/reference) • [2026 Platform Specs & Limits](https://peal.social/platform-specs/) • [`llms.txt`](https://peal.social/llms.txt) • [`openapi.json`](https://peal.social/openapi.json)
- **Community & security:** [Discord](https://discord.gg/VBZ5pPT9ss) • [Feedback](https://github.com/peal-social/peal/discussions/categories/feedback) • [Roadmap](https://github.com/orgs/peal-social/projects/1) • [Security policy](https://github.com/peal-social/peal/blob/main/SECURITY.md) (`security@peal.social`)

<!-- prettier-ignore -->
<div align="center">

<br />

<a href="https://peal.social"><img src="https://img.shields.io/badge/-Visit_peal.social-ffca00?style=for-the-badge" alt="Visit peal.social" height="36" /></a>
&nbsp;
<a href="https://docs.peal.social"><img src="https://img.shields.io/badge/-Read_the_docs-b9a6ff?style=for-the-badge" alt="Read the docs" height="36" /></a>
&nbsp;
<a href="https://github.com/peal-social/peal"><img src="https://img.shields.io/badge/-Star_on_GitHub-415eee?style=for-the-badge&logo=github&logoColor=white" alt="Star on GitHub" height="36" /></a>

<sub><a href="https://peal.social">peal.social</a></sub>

</div>

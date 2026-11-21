# Discord Developers Agent Skill

![Discord Developers agent skill: Bots + Commands, Gateway + REST API, Activities + Social SDK](.github/readme-banner.png)

Gives Claude Code, Codex and other coding agents the Discord developer documentation as 2,724 reference pages, so they can check endpoints, Gateway events and intents, interaction responses, permissions and rate limits before they write bot or app code. It also covers Activities, the Embedded App SDK and the Social SDK for C++, Unity and Unreal.

**Status: early draft.** The reference pages are in place; scripts, assets and evaluations will be added over time.

## Install

```sh
npx skills add LevyBytes/AI-SKILL-discord-developers -g
```

This installs the skill as `discord-developers` for each coding agent it finds on your computer; without `-g` it goes into the current project only. The command needs Node.js 22.20 or later.

<details>
<summary>Install without Node.js</summary>

Clone the repository into your agent's skills folder:

| Agent | Command |
| --- | --- |
| Claude Code | `git clone https://github.com/LevyBytes/AI-SKILL-discord-developers ~/.claude/skills/discord-developers` |
| Codex | `git clone https://github.com/LevyBytes/AI-SKILL-discord-developers ~/.agents/skills/discord-developers` |

</details>

## Use

Ask your agent about a Discord bot or app as usual; it loads the skill when a task matches. You can also call it by name with `/discord-developers` in Claude Code or `$discord-developers` in Codex.

- "Why does my bot get a DisallowedIntents error, and how are privileged intents enabled?"
- "My command takes longer than 3 seconds. How do I defer the response and send a follow-up?"
- "How do I show a modal in response to a button click?"
- "How do I set Rich Presence from a C++ game with the Social SDK?"

## What's inside

| Area | Pages | Covers |
| --- | ---: | --- |
| [Commands and interaction responses](references/interactions-index.md) | 81 | Application commands and options, receiving and validating interactions, responses, deferrals and follow-ups |
| [Message and modal components](references/topics-components.json) | 68 | Buttons, select menus, layout and content components, checkboxes and radio groups, modals |
| [Gateway and event delivery](references/gateway-index.md) | 259 | Connection lifecycle, intents and privileged intents, dispatch events, webhook events, the voice Gateway |
| [API conventions, authorization and transport](references/topics-http-auth.json) | 136 | API versions and conventions, OAuth2, permissions, rate limits, opcodes and error codes, RPC, teams |
| [Guilds, moderation and scheduled events](references/topics-guilds.json) | 120 | Guilds, members, roles, audit logs, auto moderation, scheduled events |
| [Channels, messages and webhooks](references/topics-messaging.json) | 128 | Channels, threads and forums, messages, attachments, reactions, webhooks |
| [Applications, users, invites and other resources](references/topics-resources.json) | 147 | Applications, invites, polls, SKUs, soundboard, users, connections, linked roles |
| [Apps, onboarding and discovery](references/topics-applications.json) | 244 | Choosing an app type, first bots, libraries, verification and discovery, user-installable apps, hosting |
| [Monetization and game presence](references/topics-commerce.json) | 138 | Premium features and subscriptions, Activity storefronts and in-app purchases, Rich Presence assets, emoji and stickers |
| [Activities and Embedded App SDK](references/activities-index.md) | 393 | Creating Activities, local development, multiplayer instances, launching, the Embedded App SDK |
| [Social SDK concepts and design](references/topics-social-core.json) | 278 | Social SDK features, branding, settings, debugging, marketing, moderation and voice muting |
| [Social SDK identity and friends](references/topics-social-identity.json) | 241 | Account linking, provisional accounts, display names, relationships, unified friends lists |
| [Social SDK game communication](references/topics-social-play.json) | 151 | Lobbies and linked text channels, game invites, voice, direct messages, Rich Presence |
| [Native and engine SDK integration](references/native-sdk-index.md) | 127 | C++, Unity and Unreal project setup and complete integration examples |
| [Dated developer changelog](references/topics-changelog.json) | 212 | Dated changes to the API and SDKs |

The [API contract checks](references/api/reading-contracts.md) explain what to confirm (authorization, delivery mode, API version) before relying on a page. Bundled pages are a snapshot; they do not establish current service behavior.

## When agents load this skill

Use when building Discord apps or bots: HTTP/REST endpoints and objects, Gateway events/intents/opcodes, commands, interactions, message/modal components, OAuth2, permissions, rate limits, webhooks, guilds, channels, users, messages, monetization, Activities/Embedded App SDK, Rich Presence or C++/Unity/Unreal Social SDK integration. Not for ordinary end-user Discord use or unrelated services.

## The work behind the references

The documentation is interpreted into subject catalogs with explicit API fields, setup links and version conditions. Dated changes have their own chronological catalog, while current-task routes lead to the corresponding API or SDK subject.

## Contributing

Pull requests are accepted from approved contributors only. To propose a fix or a feature, first open an issue that describes the change your pull request would make, such as an endpoint page that is wrong or out of date and the Discord documentation it should match. The maintainer reviews the issue and your GitHub account, then approves or declines. New maintainers are approved the same way. See [CONTRIBUTING](.github/CONTRIBUTING.md).

## Sources and license

Skill reference documentation is interpreted content for use in open source projects. Check against [official documentation sources](https://docs.discord.com/developers/intro) when dealing with defects or issues that may come up from interpreting this skill's references.

Licensed under **Apache-2.0**; see [LICENSE](LICENSE). Part of the [Agent Kaizen](https://github.com/LevyBytes/agent-kaizen) skill library.

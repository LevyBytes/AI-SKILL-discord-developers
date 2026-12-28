# Discord Developers Agent Skill

![Discord Developers agent skill: Bots + Commands, Gateway + REST API, Activities + Social SDK](.github/readme-banner.svg)

Discord developer documentation, structured as 2,726 reference pages for AI coding agents. Scripts will be added as they are developed or contributed.

## Scope

This skill covers Discord bots and apps: the REST API, Gateway events and intents, commands, interactions, components, OAuth2, permissions, rate limits, webhooks and monetization. It also covers Activities, the Embedded App SDK, Rich Presence and the Social SDK for C++, Unity and Unreal.

## Skill Contents

| Area | Pages | Covers |
| --- | ---: | --- |
| [Commands and interaction responses](references/interactions-index.md) | 81 | Application commands and options, receiving and validating interactions, responses, deferrals and follow-ups |
| Message and modal components | 68 | [Choosing components](references/components/overview/message-and-modal-components-index.md), [sending messages and showing modals](references/components/guides/components-index.md), [buttons, text inputs and string selects](references/components/component-reference/buttons-and-select-menus-index.md), [role, mentionable and channel selects](references/components/component-reference/user-role-and-mentionable-selects-index.md), [layout and content](references/components/component-reference/channel-selects-and-layout-components-index.md), [radio groups and checkboxes](references/components/component-reference/radio-checkbox-and-label-components-index.md) |
| [Gateway and event delivery](references/gateway-index.md) | 259 | Connection lifecycle, intents and privileged intents, dispatch events, webhook events, the voice Gateway |
| API conventions, authorization and transport | 137 | [Versions, authentication and formatting](references/api/conventions/http-versions-authentication-and-formatting-index.md), [locales](references/api/conventions/locales-index.md), [OAuth2](references/api/oauth2/scopes-grants-and-installation-index.md), [authorization information](references/api/oauth2/authorization-information-index.md), [permissions](references/api/permissions/permissions-index.md), [rate limits](references/api/rate-limits/rate-limits-index.md), [opcodes and status codes](references/api/status-codes/gateway-http-and-api-status-index.md), [RPC](references/api/rpc/connection-and-command-contracts-index.md), [teams](references/applications/teams/teams-index.md), [certified devices](references/api/certified-devices/certified-devices-index.md) |
| Guilds, moderation and scheduled events | 120 | [Guild objects](references/guilds/guild-resource/guild-objects-and-configuration-index.md), [members and bans](references/guilds/guild-resource/guild-members-and-ban-endpoints-index.md), [roles and settings](references/guilds/guild-resource/roles-pruning-and-guild-settings-index.md), [audit logs](references/guilds/audit-log/audit-log-index.md), [auto moderation](references/guilds/auto-moderation/auto-moderation-index.md), [scheduled events and templates](references/resources/scheduled-events-and-templates-index.md) |
| Channels, messages and webhooks | 128 | [Channels](references/messaging/channels/channel-objects-and-settings-index.md), [channel invites](references/messaging/channels/invites-permissions-and-threads-index.md), [threads and forums](references/messaging/threads/threads-index.md), [message objects and embeds](references/messaging/messages/message-objects-and-embeds-index.md), [creating messages and attachments](references/messaging/messages/attachments-and-message-creation-index.md), [reactions, edits and pins](references/messaging/messages/reactions-edits-and-pins-index.md), [webhooks](references/messaging/webhooks/webhook-index.md) |
| Applications, users, invites and other resources | 147 | [Applications](references/resources/applications/application-objects-and-endpoints-index.md), [users and voice](references/resources/users-and-voice-index.md), [invites and lobbies](references/resources/invites-and-lobbies-index.md), [polls, stages, SKUs and soundboard](references/resources/polls-stage-instances-and-skus-index.md), [linked roles](references/applications/linked-roles/configuring-app-metadata-for-linked-roles-index.md), [community invites](references/applications/community-invites/using-community-invites-index.md) |
| Apps, onboarding and discovery | 244 | [Choosing an app type](references/applications/overview/intro-index.md), [app overview](references/applications/overview/overview-of-apps-index.md), [guides](references/applications/guides/guides-index.md), [a first app](references/applications/first-app/app-registration-and-commands-index.md), [bots](references/applications/bots/bot-development-index.md), [user-installable apps](references/applications/user-installable-app/developing-a-user-installable-app-index.md), [libraries and tools](references/applications/community/community-resources-index.md), [verification and discovery](references/applications/discovery/discovery-index.md), [Cloudflare Workers](references/applications/cloudflare-workers/hosting-on-cloudflare-workers-index.md), [growing a game](references/applications/game-growth/how-to-grow-your-game-index.md) |
| Monetization and game presence | 138 | [Subscriptions and entitlements](references/monetization/apps/eligibility-subscriptions-and-entitlements-index.md), [SKUs and pricing](references/monetization/apps/sku-management-and-pricing-index.md), [storefronts and in-app purchases](references/monetization/apps/purchases-and-premium-responses-index.md), [Rich Presence assets](references/activities/rich-presence/developers-index.md), [emoji and entitlement endpoints](references/resources/emoji-and-entitlements-index.md), [stickers and subscription objects](references/resources/stickers-and-subscriptions-index.md) |
| [Activities and Embedded App SDK](references/activities-index.md) | 393 | Creating Activities, local development, multiplayer instances, launching, the Embedded App SDK |
| Social SDK concepts and design | 278 | [Features](references/social-sdk/overview/social-sdk-features-index.md), [authentication and lobbies](references/social-sdk/concepts/features-authentication-and-lobbies-index.md), [permissions and support](references/social-sdk/concepts/linking-permissions-and-support-index.md), [choosing a platform](references/social-sdk/setup/sdk-platform-selection-index.md), [branding](references/social-sdk/design/branding-and-account-linking-index.md), [settings and friends list design](references/social-sdk/design/entrypoint-content-design-index.md), [debugging](references/social-sdk/debugging/logging-api-and-unicode-index.md), [moderation](references/social-sdk/integrate-moderation/integrate-moderation-index.md), [voice muting](references/social-sdk/voice-muting-for-blocked-players/voice-muting-for-blocked-players-index.md), [marketing](references/social-sdk/marketing/integration-marketing-index.md) |
| Social SDK identity and friends | 241 | [Account linking](references/social-sdk/account-linking-with-discord/account-linking-with-discord-index.md), [linking on mobile](references/social-sdk/account-linking-on-mobile/account-linking-on-mobile-index.md), [linking from Discord and consoles](references/social-sdk/entry-points/entry-points-and-linking-index.md), [publisher accounts](references/social-sdk/publisher-level-account-linking/publisher-level-account-linking-index.md), [provisional accounts](references/social-sdk/using-provisional-accounts/authentication-and-merging-index.md), [merging accounts](references/social-sdk/using-provisional-accounts/merge-lifecycle-and-clients-index.md), [relationships](references/social-sdk/managing-relationships/managing-relationships-index.md), [unified friends lists](references/social-sdk/creating-a-unified-friends-list/creating-a-unified-friends-list-index.md) |
| Social SDK game communication | 151 | [Lobbies](references/social-sdk/managing-lobbies/managing-lobbies-index.md), [linked text channels](references/social-sdk/linked-channels/linked-channels-index.md), [game invites](references/social-sdk/managing-game-invites/managing-game-invites-index.md), [voice](references/social-sdk/managing-voice-chat/managing-voice-chat-index.md), [direct messages](references/social-sdk/sending-direct-messages/sending-direct-messages-index.md), [Rich Presence](references/social-sdk/setting-rich-presence/setting-rich-presence-index.md) |
| [Native and engine SDK integration](references/native-sdk-index.md) | 127 | C++, Unity and Unreal project setup and complete integration examples |
| Dated developer changelog | 214 | [2026](references/changelog/2026/INDEX.md), [2025](references/changelog/2025/INDEX.md), [2024](references/changelog/2024/INDEX.md), [2023](references/changelog/2023/INDEX.md), [2022](references/changelog/2022/INDEX.md), [2021](references/changelog/2021/INDEX.md), [2020](references/changelog/2020/INDEX.md), [2019](references/changelog/2019/INDEX.md), [2018](references/changelog/2018/INDEX.md), [2017](references/changelog/2017/INDEX.md) |

The [API contract checks](references/api/reading-contracts.md) explain what to confirm before relying on a page: authorization, delivery mode and API version.

## Example Queries

- "Why does my bot get a DisallowedIntents error, and how are privileged intents enabled?"
- "My command takes longer than 3 seconds. How do I defer the response and send a follow-up?"
- "How do I show a modal in response to a button click?"
- "How do I set Rich Presence from a C++ game with the Social SDK?"

The skill loads automatically when a request matches its scope. It can also be called by name: `/discord-developers` in Claude Code, `$discord-developers` in Codex.

## Installation

### Installation with npx

**Requirements:** [Node.js](https://nodejs.org/en/download) 22.20 or later, and [Git](https://git-scm.com/downloads).

```sh
npx skills add LevyBytes/AI-SKILL-discord-developers
```

The [skills CLI](https://github.com/vercel-labs/skills) prompts for the agents and for project or account installation. It sends anonymous usage data to [skills.sh](https://www.skills.sh/). Set `DISABLE_TELEMETRY=1` to disable this.

### Shared Installation

One copy of the skill is stored in a central folder and linked into each agent's skills folder, so all agents and projects use the same copy.

Links also enable and disable skills on demand, so context is optimized for each task. Agents load the name and description of every linked skill into context; linking the skills a task needs keeps that context focused.

- **Enable:** link the skill into an agent's skills folder. In Claude Code and Codex, a link in a project's `.claude/skills` or `.agents/skills` folder enables it for that project.
- **Disable:** remove the link. The skill stays in the central folder, ready to be linked again.

The examples use `D:\SKILLS` on Windows and `~/SKILLS` on Linux, stored in the environment variable `$env:SKILLS` (`$SKILLS` on Linux). Any folder and variable name can be used.

A scripted installation is available from my [skill-drafting](https://github.com/LevyBytes/AI-skill-drafting) skill, which holds agent skills to a higher standard than the [Agent Skills specification](https://agentskills.io/specification) and links one copy to all your agents to save storage space and share improvements. One command saves the variable, creates the folders, clones the skill and links it into `~/.claude/skills` and `~/.agents/skills`. A second command links it for Google Antigravity. `--skills-root` sets the folder and `--variable` sets the variable name.

<details>
<summary>Windows directions - expand for commands</summary>

#### Scripted Installation

**Requirements:** Python 3.12 or later, and Git.

1. Download [`install_skill.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/install_skill.py):

   ```powershell
   Invoke-WebRequest -UseBasicParsing -Uri "https://raw.githubusercontent.com/LevyBytes/AI-skill-drafting/HEAD/scripts/install_skill.py" -OutFile install_skill.py
   ```

2. Preview the plan:

   ```powershell
   python install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-discord-developers --skills-root "D:\SKILLS" --variable SKILLS
   ```

3. Install the skill:

   ```powershell
   python install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-discord-developers --skills-root "D:\SKILLS" --variable SKILLS --apply
   ```

4. Link the skill for Google Antigravity:

   ```powershell
   python install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-discord-developers --skills-root "D:\SKILLS" --variable SKILLS --into "$HOME\.gemini\config\skills" --apply
   ```

5. Open a new terminal to load `SKILLS`.

#### Manual Installation

**Requirements:** Git.

1. Save `SKILLS` for the Windows account:

   ```powershell
   setx SKILLS "D:\SKILLS"
   ```

2. Set `SKILLS` in the current terminal:

   ```powershell
   $env:SKILLS = "D:\SKILLS"
   ```

3. Create the `SKILLS` folder:

   ```powershell
   New-Item -ItemType Directory -Force -Path $env:SKILLS
   ```

4. Clone the skill:

   ```powershell
   git clone https://github.com/LevyBytes/AI-SKILL-discord-developers "$env:SKILLS\discord-developers"
   ```

5. Create the Claude Code skills folder:

   ```powershell
   New-Item -ItemType Directory -Force -Path "$HOME\.claude\skills"
   ```

6. Link the skill for Claude Code:

   ```powershell
   New-Item -ItemType Junction -Path "$HOME\.claude\skills\discord-developers" -Target "$env:SKILLS\discord-developers"
   ```

7. Create the skills folder shared by the other agents:

   ```powershell
   New-Item -ItemType Directory -Force -Path "$HOME\.agents\skills"
   ```

8. Link the skill for the other agents:

   ```powershell
   New-Item -ItemType Junction -Path "$HOME\.agents\skills\discord-developers" -Target "$env:SKILLS\discord-developers"
   ```

9. Create the Google Antigravity skills folder:

   ```powershell
   New-Item -ItemType Directory -Force -Path "$HOME\.gemini\config\skills"
   ```

10. Link the skill for Google Antigravity:

    ```powershell
    New-Item -ItemType Junction -Path "$HOME\.gemini\config\skills\discord-developers" -Target "$env:SKILLS\discord-developers"
    ```

#### Enabling and Disabling the Skill

- Disable the skill in Claude Code:

  ```powershell
  (Get-Item "$HOME\.claude\skills\discord-developers").Delete()
  ```

- Disable the skill in the other agents:

  ```powershell
  (Get-Item "$HOME\.agents\skills\discord-developers").Delete()
  ```

- Disable the skill in Google Antigravity:

  ```powershell
  (Get-Item "$HOME\.gemini\config\skills\discord-developers").Delete()
  ```

- Enable the skill again with the link commands in steps 6, 8 and 10 of Manual Installation.

</details>

<details>
<summary>Linux directions - expand for commands</summary>

#### Scripted Installation

**Requirements:** Python 3.12 or later, and Git.

1. Download [`install_skill.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/install_skill.py):

   ```sh
   curl -fsSLO https://raw.githubusercontent.com/LevyBytes/AI-skill-drafting/HEAD/scripts/install_skill.py
   ```

2. Preview the plan:

   ```sh
   python3 install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-discord-developers --skills-root ~/SKILLS --variable SKILLS
   ```

3. Install the skill:

   ```sh
   python3 install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-discord-developers --skills-root ~/SKILLS --variable SKILLS --apply
   ```

4. Link the skill for Google Antigravity:

   ```sh
   python3 install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-discord-developers --skills-root ~/SKILLS --variable SKILLS --into ~/.gemini/config/skills --apply
   ```

5. Open a new terminal to load `SKILLS`.

#### Manual Installation

**Requirements:** Git.

1. Save `SKILLS` in `~/.bashrc`:

   ```sh
   echo 'export SKILLS="$HOME/SKILLS"' >> ~/.bashrc
   ```

2. Set `SKILLS` in the current terminal:

   ```sh
   export SKILLS="$HOME/SKILLS"
   ```

3. Create the `SKILLS` folder:

   ```sh
   mkdir -p "$SKILLS"
   ```

4. Clone the skill:

   ```sh
   git clone https://github.com/LevyBytes/AI-SKILL-discord-developers "$SKILLS/discord-developers"
   ```

5. Create the Claude Code skills folder:

   ```sh
   mkdir -p ~/.claude/skills
   ```

6. Link the skill for Claude Code:

   ```sh
   ln -s "$SKILLS/discord-developers" ~/.claude/skills/discord-developers
   ```

7. Create the skills folder shared by the other agents:

   ```sh
   mkdir -p ~/.agents/skills
   ```

8. Link the skill for the other agents:

   ```sh
   ln -s "$SKILLS/discord-developers" ~/.agents/skills/discord-developers
   ```

9. Create the Google Antigravity skills folder:

   ```sh
   mkdir -p ~/.gemini/config/skills
   ```

10. Link the skill for Google Antigravity:

    ```sh
    ln -s "$SKILLS/discord-developers" ~/.gemini/config/skills/discord-developers
    ```

#### Enabling and Disabling the Skill

- Disable the skill in Claude Code:

  ```sh
  rm ~/.claude/skills/discord-developers
  ```

- Disable the skill in the other agents:

  ```sh
  rm ~/.agents/skills/discord-developers
  ```

- Disable the skill in Google Antigravity:

  ```sh
  rm ~/.gemini/config/skills/discord-developers
  ```

- Enable the skill again with the link commands in steps 6, 8 and 10 of Manual Installation.

</details>

## Supported Agents

| Agent | Skills folder |
| --- | --- |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills` |
| [Codex](https://developers.openai.com/codex/skills) | `~/.agents/skills` |
| [Google Antigravity](https://antigravity.google/docs/skills) | `~/.gemini/config/skills` |
| [GitHub Copilot](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills) | `~/.agents/skills` |
| [Grok Build](https://docs.grok.com/build/agents-window/skills) (formerly Cursor) | `~/.agents/skills` |
| [Pi](https://pi.dev/docs/latest/skills) | `~/.agents/skills` |
| [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness/blob/HEAD/packages/skill/skill-filesystem/README.md) | `~/.agents/skills` |

## Skill Conformance

This skill meets the [Agent Skills specification](https://agentskills.io/specification), the open standard originally developed by Anthropic, and exceeds its format requirements.

## Contributing

Pull requests are accepted from approved contributors. Open an issue that describes the proposed change; the maintainer reviews the issue and the GitHub account before approval. See [CONTRIBUTING](.github/CONTRIBUTING.md). This is to deal with the unsolicited advertisements and bot spam that now permeate the GitHub community.

## Sources and License

The reference pages are interpreted from the [official documentation](https://docs.discord.com/developers/intro). Report errors by opening an issue.

Discord Developers Agent Skill is dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option.
Copyright (c) 2026 David Levy (LevyBytes) and the Discord Developers Agent Skill contributors. Required notices are in [NOTICE](NOTICE).

This skill is part of my [Agent Kaizen](https://github.com/LevyBytes/agent-kaizen) skill library, which supports my [SAVMI](https://github.com/LevyBytes/agent-kaizen/blob/HEAD/docs/KAIZEN_SYSTEM.md) framework.

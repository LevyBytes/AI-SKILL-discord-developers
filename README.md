# Discord Developers Agent Skill

![Discord Developers agent skill: Bots + Commands, Gateway + REST API, Activities + Social SDK](.github/readme-banner.svg)

Discord developer documentation, structured as 2,734 reference pages for AI coding agents. Scripts will be added as they are developed or contributed.

## Scope

This skill covers Discord bots and apps: the REST API, Gateway events and intents, commands, interactions, components, OAuth2, permissions, rate limits, webhooks and monetization. It also covers Activities, the Embedded App SDK, Rich Presence and the Social SDK for C++, Unity and Unreal.

## Skill Contents

| Area | Pages | Covers |
| --- | ---: | --- |
| [Commands and interaction responses](references/interactions-index.md) | 81 | Application commands and options, receiving and validating interactions, responses, deferrals and follow-ups |
| [Message and modal components](references/topics-components.json) | 68 | Buttons, select menus, layout and content components, checkboxes and radio groups, modals |
| [Gateway and event delivery](references/gateway-index.md) | 259 | Connection lifecycle, intents and privileged intents, dispatch events, webhook events, the voice Gateway |
| [API conventions, authorization and transport](references/topics-http-auth.json) | 138 | API versions and conventions, OAuth2, permissions, rate limits, opcodes and error codes, RPC, teams |
| [Guilds, moderation and scheduled events](references/topics-guilds.json) | 120 | Guilds, members, roles, audit logs, auto moderation, scheduled events |
| [Channels, messages and webhooks](references/topics-messaging.json) | 128 | Channels, threads and forums, messages, attachments, reactions, webhooks |
| [Applications, users, invites and other resources](references/topics-resources.json) | 147 | Applications, invites, polls, SKUs, soundboard, users, connections, linked roles |
| [Apps, onboarding and discovery](references/topics-applications.json) | 244 | Choosing an app type, first bots, libraries, verification and discovery, user-installable apps, hosting |
| [Monetization and game presence](references/topics-commerce.json) | 138 | Premium features and subscriptions, Activity storefronts and in-app purchases, Rich Presence assets, emoji and stickers |
| [Activities and Embedded App SDK](references/activities-index.md) | 399 | Creating Activities, local development, multiplayer instances, launching, the Embedded App SDK |
| [Social SDK concepts and design](references/topics-social-core.json) | 278 | Social SDK features, branding, settings, debugging, marketing, moderation and voice muting |
| [Social SDK identity and friends](references/topics-social-identity.json) | 241 | Account linking, provisional accounts, display names, relationships, unified friends lists |
| [Social SDK game communication](references/topics-social-play.json) | 151 | Lobbies and linked text channels, game invites, voice, direct messages, Rich Presence |
| [Native and engine SDK integration](references/native-sdk-index.md) | 127 | C++, Unity and Unreal project setup and complete integration examples |
| [Dated developer changelog](references/topics-changelog.json) | 214 | Dated changes to the API and SDKs |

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
| [Cursor](https://cursor.com/docs/skills) | `~/.agents/skills` |
| [Pi](https://pi.dev/docs/latest/skills) | `~/.agents/skills` |
| [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness/blob/HEAD/packages/skill/skill-filesystem/README.md) | `~/.agents/skills` |

## Skill Conformance

This skill meets the [Agent Skills specification](https://agentskills.io/specification), the open standard originally developed by Anthropic, and exceeds its format requirements.

## Contributing

Pull requests are accepted from approved contributors. Open an issue that describes the proposed change; the maintainer reviews the issue and the GitHub account before approval. See [CONTRIBUTING](.github/CONTRIBUTING.md). This is to deal with the unsolicited advertisements and bot spam that now permeate the GitHub community.

## Sources and License

The reference pages are interpreted from the [official documentation](https://docs.discord.com/developers/intro). Report errors by opening an issue.

Licensed under **Apache-2.0**; see [LICENSE](LICENSE). This skill is part of my [Agent Kaizen](https://github.com/LevyBytes/agent-kaizen) skill library, which supports my [SAVMI](https://github.com/LevyBytes/agent-kaizen/blob/HEAD/docs/KAIZEN_SYSTEM.md) framework.

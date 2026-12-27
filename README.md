# Discord Developers Agent Skill

![Discord Developers agent skill: Bots + Commands, Gateway + REST API, Activities + Social SDK](.github/readme-banner.svg)

Gives Claude Code, Codex and other coding agents the Discord developer documentation as 2,724 reference pages, so they can check endpoints, Gateway events and intents, interaction responses, permissions and rate limits before they write bot or app code. It also covers Activities, the Embedded App SDK and the Social SDK for C++, Unity and Unreal.

**Status: early draft.** The reference pages are in place; scripts, assets and evaluations will be added over time.

## Install

### Quick install

This needs [Node.js](https://nodejs.org/en/download) 22.20 or newer and [Git](https://git-scm.com/downloads), and uses the open source [skills CLI](https://github.com/vercel-labs/skills):

```sh
npx skills add LevyBytes/AI-SKILL-discord-developers
```

It asks which of your agents should get the skill, and whether to install it for the current project or your whole account. The CLI sends anonymous usage data to [skills.sh](https://www.skills.sh/), such as the repository, the skill and the agents you chose, and asks it for the skill's security audit results. Setting `DISABLE_TELEMETRY=1` turns off both.

### One copy for every agent

These commands make a skills folder, copy this skill into it, and link it into the folders Claude Code and Codex load skills from. Linking saves storage space: every agent and project uses the one copy in the skills folder instead of keeping a duplicate of its own, and an update to that copy reaches all of them. The example keeps the skills folder at `D:\dev\SKILLS` on Windows and `~/dev/SKILLS` on Linux, and names it with an environment variable, `DEVSKILLS`; any folder works. Copying the repository needs [Git](https://git-scm.com/downloads).

<details>
<summary>Windows directions - expand for commands</summary>

These commands run in PowerShell.

[`install_skill.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/install_skill.py), from the skill-drafting skill, does every step in this section in one run. It needs Python 3.12 or newer and Git. It prints each step as it goes; without `--apply` it prints the plan and changes nothing.

This downloads `install_skill.py` into the current folder:

```powershell
Invoke-WebRequest -UseBasicParsing -Uri "https://raw.githubusercontent.com/LevyBytes/AI-skill-drafting/HEAD/scripts/install_skill.py" -OutFile install_skill.py
```

This installs the skill: it saves `DEVSKILLS` as `D:\dev\SKILLS` for your Windows account when it is not saved yet, makes the folders, copies the repository into `SKILLS\discord-developers` and links it into `~/.claude/skills` and `~/.agents/skills`. Open a new terminal afterwards so it has `DEVSKILLS`:

```powershell
python install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-discord-developers --skills-root "D:\dev\SKILLS" --apply
```

To run each step yourself instead:

This saves `DEVSKILLS` for your Windows account, so every terminal opened from now on has it:

```powershell
setx DEVSKILLS "D:\dev\SKILLS"
```

This sets `DEVSKILLS` in the current terminal too, since `setx` reaches only terminals opened afterwards:

```powershell
$env:DEVSKILLS = "D:\dev\SKILLS"
```

This makes the `dev` folder on drive D:, and changes nothing if it already exists:

```powershell
New-Item -ItemType Directory -Force -Path "D:\dev"
```

This makes the `SKILLS` folder inside `dev`, at the path `DEVSKILLS` holds:

```powershell
New-Item -ItemType Directory -Force -Path $env:DEVSKILLS
```

This copies the skill's repository into a folder of the skill's own name, `discord-developers`, without the repository's `AI-SKILL-` prefix:

```powershell
git clone https://github.com/LevyBytes/AI-SKILL-discord-developers "$env:DEVSKILLS\discord-developers"
```

Linking takes four commands, which make the agents' skills folders and link the skill into them. [`link_skills.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/link_skills.py), from the skill-drafting skill, does all four in one run, and these two commands use it instead.

This copies the skill-drafting skill, which holds the script, into `SKILLS` the same way:

```powershell
git clone https://github.com/LevyBytes/AI-skill-drafting "$env:DEVSKILLS\skill-drafting"
```

This links the skill into `~/.claude/skills` and `~/.agents/skills`, making either folder when it is missing. The script reads the skills folder from `DEVSKILLS`, needs Python 3.12 or newer, and links every skill in `SKILLS` when `--skill` is left out:

```powershell
python "$env:DEVSKILLS\skill-drafting\scripts\link_skills.py" --skill discord-developers --apply
```

Without the script, these four commands do the same by hand:

This makes Claude Code's personal skills folder, `~/.claude/skills`, and changes nothing if it already exists:

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\.claude\skills"
```

This links the skill into it as a directory junction, a Windows folder link that needs no administrator rights, so Claude Code loads the copy in `SKILLS`:

```powershell
New-Item -ItemType Junction -Path "$HOME\.claude\skills\discord-developers" -Target "$env:DEVSKILLS\discord-developers"
```

This makes Codex's personal skills folder, `~/.agents/skills`, and changes nothing if it already exists:

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\.agents\skills"
```

This links the skill into it the same way, so Codex loads the same copy:

```powershell
New-Item -ItemType Junction -Path "$HOME\.agents\skills\discord-developers" -Target "$env:DEVSKILLS\discord-developers"
```

</details>

<details>
<summary>Linux directions - expand for commands</summary>

These commands run in bash.

[`install_skill.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/install_skill.py), from the skill-drafting skill, does every step in this section in one run. It needs Python 3.12 or newer and Git. It prints each step as it goes; without `--apply` it prints the plan and changes nothing.

This downloads `install_skill.py` into the current folder:

```sh
curl -fsSLO https://raw.githubusercontent.com/LevyBytes/AI-skill-drafting/HEAD/scripts/install_skill.py
```

This installs the skill: it saves `DEVSKILLS` as `~/dev/SKILLS` in your shell's startup file when it is not saved yet, makes the folders, copies the repository into `SKILLS/discord-developers` and links it into `~/.claude/skills` and `~/.agents/skills`. Open a new terminal afterwards so it has `DEVSKILLS`:

```sh
python3 install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-discord-developers --skills-root ~/dev/SKILLS --apply
```

To run each step yourself instead:

This saves `DEVSKILLS` in `~/.bashrc`, so every terminal opened from now on has it:

```sh
echo 'export DEVSKILLS="$HOME/dev/SKILLS"' >> ~/.bashrc
```

This sets `DEVSKILLS` in the current terminal too, since bash reads `~/.bashrc` only when a terminal starts:

```sh
export DEVSKILLS="$HOME/dev/SKILLS"
```

This makes the `dev` folder in your home folder, and changes nothing if it already exists:

```sh
mkdir -p ~/dev
```

This makes the `SKILLS` folder inside `dev`, at the path `DEVSKILLS` holds:

```sh
mkdir -p "$DEVSKILLS"
```

This copies the skill's repository into a folder of the skill's own name, `discord-developers`, without the repository's `AI-SKILL-` prefix:

```sh
git clone https://github.com/LevyBytes/AI-SKILL-discord-developers "$DEVSKILLS/discord-developers"
```

Linking takes four commands, which make the agents' skills folders and link the skill into them. [`link_skills.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/link_skills.py), from the skill-drafting skill, does all four in one run, and these two commands use it instead.

This copies the skill-drafting skill, which holds the script, into `SKILLS` the same way:

```sh
git clone https://github.com/LevyBytes/AI-skill-drafting "$DEVSKILLS/skill-drafting"
```

This links the skill into `~/.claude/skills` and `~/.agents/skills`, making either folder when it is missing. The script reads the skills folder from `DEVSKILLS`, needs Python 3.12 or newer, and links every skill in `SKILLS` when `--skill` is left out:

```sh
python3 "$DEVSKILLS/skill-drafting/scripts/link_skills.py" --skill discord-developers --apply
```

Without the script, these four commands do the same by hand:

This makes Claude Code's personal skills folder, `~/.claude/skills`, and changes nothing if it already exists:

```sh
mkdir -p ~/.claude/skills
```

This links the skill into it as a symbolic link, so Claude Code loads the copy in `SKILLS`:

```sh
ln -s "$DEVSKILLS/discord-developers" ~/.claude/skills/discord-developers
```

This makes Codex's personal skills folder, `~/.agents/skills`, and changes nothing if it already exists:

```sh
mkdir -p ~/.agents/skills
```

This links the skill into it the same way, so Codex loads the same copy:

```sh
ln -s "$DEVSKILLS/discord-developers" ~/.agents/skills/discord-developers
```

</details>

## Supported agents

This is a standard [Agent Skills](https://agentskills.io/) folder. The shared copy above is linked into both folders in this table, so every agent listed can find it.

| Agent | Loads the skill from | Name for `npx skills add --agent` |
| --- | --- | --- |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills` | `claude-code` |
| [Codex](https://developers.openai.com/codex/skills) | `~/.agents/skills` | `codex` |
| [Google Antigravity](https://antigravity.google/docs/skills) app and CLI | `~/.agents/skills` | `antigravity-cli` |
| [GitHub Copilot](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills) | `~/.agents/skills` | `github-copilot` |
| [Cursor](https://cursor.com/docs/skills) | `~/.agents/skills` | `cursor` |
| [Pi](https://pi.dev/docs/latest/skills) | `~/.agents/skills` | `pi` |
| [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness/blob/HEAD/packages/skill/skill-filesystem/README.md) | `~/.agents/skills` | none of its own; installing for `codex` fills the folder it reads |

The standalone Antigravity IDE is not in the table, because the shared copy does not reach it: it loads skills for your whole account from `~/.gemini/config/skills`. To install it there, add `--agent antigravity --global` to the quick install command.

The skill is used with Claude Code and Codex. For the other agents, the folder comes from each agent's own documentation, and the skill has not been tried in them yet.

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

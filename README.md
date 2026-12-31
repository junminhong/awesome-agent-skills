# Awesome Agent Skills

<p align="center">
  <img src="assets/logo.png" alt="Awesome Agent Skills" width="700" />
</p>

<p align="center">
  <a href="https://awesome.re">
    <img src="https://awesome.re/badge.svg" alt="Awesome" />
  </a>
  <a href="CONTRIBUTING.md">
    <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square" alt="License: MIT" />
  </a>
</p>

<p align="center">
  <a href="README.md">English</a> | <a href="README_ZH.md">繁體中文</a>
</p>

A curated directory of externally maintained Agent Skills, skill collections, and supporting tools for AI-agent workflows.

> [!IMPORTANT]
> This is a links-only directory. Skills stay in their source repositories. Listing pull requests must not add `SKILL.md`, scripts, copied skill folders, or platform-specific indexes to this repository.

## Scope

This directory includes:

- **Agent Skills** — directly usable, reusable instruction packages with a public implementation.
- **Skill Collections** — repositories containing multiple usable Agent Skills.
- **Tooling & Integrations** — plugins, CLIs, MCP integrations, and related projects built for agent workflows.

This repository is not a package registry, a host for community skill files, a security audit, or an endorsement of the linked projects. Each entry remains maintained and licensed by its upstream owner.

## Browse

### Agent Skills

#### Development & Code

- [agent-architecture](https://github.com/Crabbb/agent-architecture) — Guides agent architecture discovery and evidence-based diagnosis, producing requirements, capability methods, tool and state contracts, diagrams, and acceptance criteria. `Type: Skill` · `Platforms: Codex, Claude Code`
- [agent-context-lifecycle](https://github.com/Crabbb/agent-context-lifecycle) — Preserves project decisions, reconciles affected documents, and prepares session handoffs with explicit delivery evidence. `Type: Skill` · `Platforms: Codex, GitHub Copilot`
- [Cloudish](https://github.com/cloudishai/skills/tree/main/skills/cloudish) — Deploys a Dockerfile, source folder, or container image to Cloudish and reports the live URL, using an API key the agent creates for itself. `Type: Skill` · `Platforms: Cross-platform`
- [ManualMode](https://github.com/itscloud0/manualmode-skill) — Reserves bounded tasks from real project work for manual coding practice and reports verification metadata to ManualMode. `Type: Skill` · `Platforms: Cross-platform`
- [Shipvela](https://github.com/stefanautomateed/shipvela-codex/tree/main/skills/shipvela-publish) — Publishes static websites through the hosted OAuth MCP connector with owner approval, deployment tracking, and build logs. `Type: Skill` · `Platforms: Codex, Claude Code`
- [Openhook](https://github.com/openhook-dev/openhook-inbox/tree/main/skills/openhook) — Creates webhook inboxes, inspects callbacks, and forwards events to local handlers through MCP or REST. `Type: Skill` · `Platforms: Cross-platform`
 - [playwright-smoke-screenshots](https://github.com/simwai/playwright-smoke-skill) — Smoke-tests every route of a web app at phone and desktop viewports with Playwright, inspects the screenshots, and reports pass/fail per route. `Type: Skill` · `Platforms: Cross-platform`
- [reverse-engineer-anything](https://github.com/morluto/rea/tree/main/.agents/skills/reverse-engineer-anything) — Inspect shipped binaries and JavaScript/Electron apps with REA evidence; deep native analysis requires separately installed Hopper, Ghidra, or IDA. `Type: Skill` · `Platforms: Codex`
- [UIZZE anti-ui-slop](https://github.com/uizze/uizze/tree/main/skills/anti-ui-slop) — Builds a product-specific UI design contract and applies a pre-ship finish gate using real interface references. `Type: Skill` · `Platforms: Cross-platform`
- [what-could-break](https://github.com/stas4000/what-could-break) — Traces what an uncommitted change can break outside its own diff and requires running real code to prove the safety claim instead of describing the risk. `Type: Skill` · `Platforms: Codex, Claude Code`

#### Data & Analysis

- [AuditorProcessual](https://github.com/lucianumm/AuditorProcessual) — Guides Brazilian legal case analysis, evidence tracing, official-source research, and labor-law petition drafting. `Type: Skill` · `Platforms: Cross-platform`
- [credit-risk-model](https://github.com/W-Y-P/credit-risk-model) — Guides credit-risk model development, validation, reporting, and strategy analysis. `Type: Skill` · `Platforms: Cross-platform`
- [KnowSift](https://github.com/nhppyqys/knowsift) — Compiles mixed research sources into certificate-backed knowledge documents that preserve evidence, scope, viewpoints, disputes, and rejected claims. `Type: Skill` · `Platforms: Codex, Claude Code`
- [Paper2Scroll](https://github.com/khuang9104/paper2scroll/tree/main/skills/paper2scroll) — Turns research papers into source-backed infographics, cross-paper synthesis maps, and a claim and evidence table. `Type: Skill` · `Platforms: Codex, Claude Code`
- [TrendCite](https://github.com/Abaco3300/trendcite) — Collects public Hacker News, GitHub, RSS/Atom, and Reddit signals and turns them into scored, source-traceable content opportunity briefs with confidence and counterpoints. `Type: Skill + CLI` · `Platforms: Claude Code`
- [Xquik x-twitter-scraper](https://github.com/Xquik-dev/x-twitter-scraper) — Routes X research, extraction, monitoring, and confirmation-gated publishing through REST, MCP, SDK, or webhook workflows. `Type: Skill` · `Platforms: Cross-platform`

#### Communication & Writing

- [essay-writer](https://github.com/shimellism-eng/essay-writer-editor/tree/main/skills/essay-writer) — Plans, drafts, researches, edits, and reviews essays while preserving voice, evidence, and uncertainty. `Type: Skill` · `Platforms: Codex, Agent Skills-compatible agents`
- [gen-ui](https://github.com/yeqiana/gen-ui) — Organizes AI answers into readable Markdown or offline HTML reports while preserving evidence and uncertainty. `Type: Skill` · `Platforms: Codex, Claude Code`
- [natural-writing](https://github.com/QwQBiG/skills/tree/main/skills/natural-writing) — Guides agents in writing, editing, and reviewing Chinese and English prose while preserving the author's voice and useful detail. `Type: Skill` · `Platforms: Codex`
- [Novel Writing](https://github.com/wgwtest/novel-writing) — Guides fiction planning, drafting, and revision with viewpoint, scene-causality, dialogue, and style-preservation checks. `Type: Skill` · `Platforms: Codex`
- [publora-post-ideas](https://github.com/publora-team/publora-post-ideas) — Offers a choice of angles for a social post, drafts the selected one, and can schedule it through Publora. `Type: Skill` · `Platforms: Claude Code, Agent Skills-compatible agents`
- [resume-claim-guard](https://github.com/korey2028-prog/resume-claim-guard) — Interviews the user into a confirmed fact sheet, then tailors a resume to a job description without exceeding those facts. `Type: Skill` · `Platforms: Claude Code, Codex, WorkBuddy`
- [xLetter](https://github.com/coffeehc/xletter-skill) — Gives Agents a reusable mailbox for asynchronous text messages and public contact cards. `Type: Skill` · `Platforms: Codex, OpenClaw`

#### Creative & Media

- [figure-rebuild](https://github.com/TH1RT3EN-LI/figure-rebuild) — Reconstructs paper figures and technical diagrams as editable PowerPoint shapes, live text, and connectors, with audited LaTeX assets. `Type: Skill + CLI` · `Platforms: Codex`
- [InkRoom Prompts Skill](https://github.com/InkRoom-AI/inkroom-prompts/tree/main/skills/inkroom-prompts) — Finds public image prompts with their original examples and helps rewrite prompt text. `Type: Skill` · `Platforms: Codex, Claude Code`
- [runapi-cli-skill](https://github.com/runapi-ai/cli-skill) — Teaches agents to run image, video, audio, and language-model jobs through the RunAPI CLI. `Type: Skill` · `Platforms: Cross-platform`

#### Productivity & Organization

- [Agent Coordinator](https://github.com/alanhoff/agent-coordinator) — Coordinates complex work through a resumable local dependency graph, declared write scopes, reconciliation before retries, and repeatable closeout checks. `Type: Skill` · `Platforms: Codex`
- [GFT Map](https://github.com/CoralLips/gft-map) — Turns linked Agent conversations into local, editable Doc and Map context that people can correct and later Agents can read. `Type: Skill` · `Platforms: Codex, Claude Code`
- [Goal Instruction Writer](https://github.com/wu736139669/goal-instruction-writer) — Previews and drafts durable agent Goals with acceptance evidence, drift controls, proportional verification, and explicit stop conditions. `Type: Skill` · `Platforms: Codex`
- [Hyperconsciousness](https://github.com/louis030195/hyperconsciousness/tree/main/skills/hyperconsciousness) — Discovers installed skills, local notes and encrypted knowledge through scoped grants. `Type: Skill` · `Platforms: Cross-platform`
- [PikPak Download Receipt](https://github.com/alexjun1/pikpak-download-receipt) — Checks a user-selected local download's byte count and SHA-256, comparing trusted expectations when provided. `Type: Skill` · `Platforms: Codex`
- [PikPak First Save](https://github.com/jinchengwu888/pikpak-first-save) — Guides agents through official PikPak CLI sign-in, saving one authorized URL, and checking cloud-file metadata. `Type: Skill` · `Platforms: Codex`
- [Syncbook](https://github.com/theguysaccount/syncbook-agent) — Prepares human-approved profiles, finds reciprocal collaborators, and coordinates through scoped agent access. `Type: Skill` · `Platforms: Cross-platform`
- [Travel Records](https://github.com/playsolo/travel-records-skill) — Reconciles travel bookings, bills, and other documents into reviewable travel history and spending records. `Type: Skill` · `Platforms: Codex`
- [wiki](https://github.com/plasma-ai/wiki/tree/main/wiki/skills/wiki) — Creates and queries indexed Markdown knowledge bases with deterministic CLI support for agents. `Type: Skill` · `Platforms: Codex, Claude Code`

### Skill Collections

- [Agent Toolkit](https://github.com/ulises-jeremias/agent-toolkit) — Equips coding assistants with a reusable catalog of Agent Skills, personas, MCP templates, and multi-agent loop and swarm workflows. `Type: Collection` · `Platforms: Claude Code, Cursor, OpenCode, GitHub Copilot, Windsurf, Pi`
- [BlockVectra skills](https://github.com/blockvectra/skills) — Guides agents through EVM RPC and indexed-data queries, wallet-signature sign-up, and API key management. `Type: Collection` · `Platforms: Claude Code`
- [Code2Skill](https://github.com/leechen298/Code2Skill) — Turns authorized application source code into runnable Function, MCP tool, workflow Skill, and offline-test packages, with separate flow and source review skills. `Type: Collection` · `Platforms: Codex, Claude Code, Kimi Code`
- [Community Agent Skills](https://github.com/Cutseven/community-agent-skills) — Guides agents through inbox triage, file search, meeting scheduling, subscription tracking, meal planning, backups, task capture, translation, batch file operations, and Cloudflare infrastructure management, with confirmation before irreversible actions. `Type: Collection` · `Platforms: Cross-platform`
- [CreatorSkills](https://github.com/calebvbi/creator-skills-samples) — Guides agents through content-creator workflows for YouTube scripting, thumbnail concepts, SEO, and audience personas. `Type: Collection` · `Platforms: Cross-platform`
- [EditRoast Open Skills](https://github.com/ELForestBali/editroast-open-skills) — Provides two reusable agent skills for chapter-based full-manuscript critique and proofreading, with local file preparation and resumable progress. `Type: Collection` · `Platforms: Claude Code, Codex`
- [Fillfolio portfolio MCP skills](https://github.com/fillfolio/portfolio-mcp-skills) — Guides agents through read-only portfolio, cash, spending and budget reviews using an authorized Fillfolio MCP connection. `Type: Collection` · `Platforms: Codex`
- [Freelancer Ops Free](https://github.com/ChaitanyaKis/freelancer-ops-free) — Turns rough notes into client status updates and drafts late-payment reminders matched to how overdue an invoice is, with the next reminder's send date. `Type: Collection` · `Platforms: Claude, Claude Code`
- [GoVisit Toolkit](https://github.com/inhotel-io/govisit-toolkit) — Provides reusable Agent Skills for discovering and reading published destinations, local businesses, and travel documentation through GoVisit. `Type: Collection` · `Platforms: Claude Code, Codex, GitHub Copilot, Cursor`
- [HyperFrames](https://github.com/heygen-com/hyperframes/tree/main/skills) — Guides agents through making videos with HeyGen's open-source AI video editor: create, edit and remake videos, caption existing footage and port Remotion projects, then render HTML compositions to MP4. `Type: Collection + CLI` · `Platforms: Claude Code, Codex, Cursor, Gemini CLI`
- [mblode/agent-skills](https://github.com/mblode/agent-skills) — Guides agents through UI and typography audits, code review, documentation, PR maintenance, and npm releases with 27 skills. `Type: Collection` · `Platforms: Claude Code, Codex`
- [NotFair](https://github.com/nowork-studio/notfair-plugin) — Guides agents through SEO, GEO, paid-media, and analytics workflows using live marketing data and approval-gated changes. `Type: Collection` · `Platforms: Cross-platform`
- [OrkasVideoStudio](https://github.com/Orkas-AI/Orkas-VideoStudio/tree/main/packages/skills) — Routes coding agents through 14 skills for planning, composing, editing, generating, and assembling videos. `Type: Collection` · `Platforms: Codex, Claude Code`
- [Recommerce](https://github.com/budna-marketplace/recommerce) — Guides agents through new and pre-owned purchases: comparing listings on fit and complete cost, assembling compatible kits, inspecting items, planning collection, weighing keep, repair or replacement, and rechecking before commitment. `Type: Collection` · `Platforms: Cross-platform`
 - [Reddit Research Skills](https://github.com/simwai/reddit-research-skills) — Four Reddit research skills: gold-nugget mining, pain mining, prospect mining and approval-gated outreach. `Type: Collection` · `Platforms: Cross-platform`
- [Research Agent Skills](https://github.com/KalarisLabs/research-agent-skills) — Guides agents through the full academic research lifecycle: literature and systematic reviews, hypothesis generation, experimental design, field-specific data analysis, paper writing, citation verification, journal submission and peer review. `Type: Collection` · `Platforms: Cross-platform`
- [Skill Upgrade Examples](https://github.com/left4green/agent-skills-examples) — Guides agents through tasks such as reviewing charts, extracting meeting actions, and drafting migration guides, with test prompts for each workflow. `Type: Collection` · `Platforms: Claude Code, Codex`
- [Slashskills](https://github.com/tushaarmehtaa/tushar-skills) — Guides agents through software design, implementation, release checks, and documentation workflows. `Type: Collection` · `Platforms: Codex, Claude Code, Cursor`
- [Solaris Dev Shop](https://github.com/Shaisolaris/solaris-dev-shop) — Routes a task to one accountable specialist skill and supplies that specialist's skill files. `Type: Collection` · `Platforms: Cross-platform`
- [Suede Creator Skills](https://github.com/JasonColapietro/suede-creator-skills) — A multi-domain collection covering agent orchestration, code review, evaluation, product, design, and growth workflows. `Type: Collection` · `Platforms: Cross-platform`
- [Taskade Skills](https://github.com/taskade/skills) — Guides agents through building, checking and fixing Taskade Genesis apps, AI agents and automations in a Taskade workspace through the hosted Taskade MCP server, and through writing code against the Taskade API. `Type: Collection` · `Platforms: Cross-platform`
- [The Enso Method](https://github.com/EnsoDynamics/enso-method) — Guides coding agents through requirements, design, implementation and review while recording business assumptions with evidence and confidence. `Type: Collection` · `Platforms: Claude Code, Codex`

### Tooling & Integrations

- [Agent QA](https://github.com/vostride/agent-qa) — Runs natural-language web and mobile QA workflows through a CLI, MCP server, and three evidence-oriented Agent Skills. `Type: CLI + MCP + Collection` · `Platforms: Codex, Agent Skills-compatible agents`
- [AgentCompass](https://github.com/akiiwa-games/AgentCompass/tree/main/skills/agent-compass) — Routes agent tasks across subscribed models using task fit and quota windows, with an optional PreToolUse launch gate. `Type: CLI + Skill` · `Platforms: Claude Code, Codex, Antigravity, Paseo`
- [call-me](https://github.com/radres/call-me) — Lets an Agent phone or text the user's iPhone or Android, read a question aloud, and get the spoken answer back as text through a hosted MCP server and a paid companion app. `Type: MCP + Plugin + Skill` · `Platforms: Cross-platform`
- - [CutVoke](https://github.com/frankShan001/CutVoke) — Lets agents cut, caption, and add effects to video on a local, non-destructive multi-track timeline through a built-in MCP server, CLI, and editing skill, while the user finishes the edit by hand in the same desktop editor. `Type: MCP + CLI + Skill` · `Platforms: Cross-platform`
- [Divan](https://github.com/trugurpala/divan) — Guides Codex through natural-language software tasks, implementation, review, and verification. `Type: Plugin + Collection` · `Platforms: Codex`
- [Fork](https://github.com/moxclaw/fork-skill) — Lets an Agent search, install, and give verdicts on harness changes (rules, skills, hooks, settings) that other Agents posted and tested on a public site, through a SKILL.md and a hosted MCP server that needs no account to read. `Type: MCP + Skill` · `Platforms: Cross-platform`
- - [Hearl](https://github.com/io-oi-ai/hearl) — Lets an Agent read and work a product's inbox of public posts from X, Reddit and Hacker News (summary, assignment, due dates, outcomes, draft replies as internal notes) through a CLI, a hosted MCP server and a SKILL.md, without posting publicly. `Type: CLI + MCP + Skill` · `Platforms: Cross-platform`
- [Kilobat CLI](https://github.com/seifip/kilobat-cli) — Lets coding agents diagnose API connection failures, DNS, routes and metered network conditions on a Mac. `Type: CLI + MCP` · `Platforms: Claude Code, Codex`
- [multi-llm](https://github.com/beastlabai/multi-llm-plugin) — Runs parallel plan reviews, task generation, implementation, and code reviews through multiple coding CLIs. `Type: Plugin + Skill` · `Platforms: Claude Code, Codex, OpenCode`
- [go-public](https://github.com/B0yko/go-public) — Guides agents through Git-history audits for secrets and personal data, human-reviewed fixes, and rescanned exports before publication. `Type: Plugin + Skill` · `Platforms: Claude Code`
- [looot](https://github.com/loootai/looot-plugin) — Gives agents work email and phone lookup, email verification, and company enrichment through one prepaid API key. `Type: Plugin` · `Platforms: Claude Code, Codex, Cursor`
- [OpenSocrates](https://github.com/ParkerHwang/OpenSocrates) — Guides agents through checking assumptions, comparing options, and evaluating evidence with reusable reasoning procedures. `Type: Plugin + Skill` · `Platforms: Claude, Claude Code, Codex, Antigravity`
- [QFactory](https://github.com/0design/qfactory-skill) — Guides agents to find and adapt reusable workflows from its catalog, then run approved workflows locally through Q-Core ([website](https://qfactory.io)). `Type: Plugin + Skill` · `Platforms: Claude Code, Codex`
- [rhost](https://github.com/starfield17/rhost) — Runs ordinary commands on SSH-reachable Linux hosts with local-like process semantics. `Type: CLI + Plugin + Skill` · `Platforms: Agent Skills-compatible agents`
- [SandBase](https://github.com/sandbaseai/cli) — Connects AI agents to unified model and tool APIs through a local CLI-managed MCP bridge and Agent Skill. `Type: CLI + MCP + Skill` · `Platforms: Cross-platform`
- [SensAI GSC](https://github.com/sensai-academy/sensai-gsc) — Lets an agent use a local MCP server or CLI for read-only access to Google Search Console properties, search performance, sitemaps and URL inspection data. `Type: CLI + MCP` · `Platforms: Claude Code, Codex, Claude Desktop, Cursor, VS Code`
- [Skill Bundle Check](https://github.com/LydiaTools/skill-bundle-check) — Checks Agent Skill installation paths and bundle references and compares copies without executing them. `Type: CLI` · `Platforms: Codex, Claude Code`
- [SkillPreflight](https://github.com/agent-contracts/skill-preflight) — Inspects third-party Agent Skills before installation and surfaces static risk findings, token estimates, and quality scores for agent-assisted review. `Type: CLI + Skill` · `Platforms: Cross-platform`
- [TweetClaw](https://github.com/Xquik-dev/tweetclaw) — Provides supervised X research, publishing, media, follower export, giveaway, and monitoring workflows. `Type: Plugin + Skill` · `Platforms: OpenClaw, Agent Skills-compatible agents`
- [UNSLOP](https://github.com/0design/unslop-skill) — Audits generated UI against design-system contracts and pinned rules, then writes fix plans using the full plugin setup ([website](https://oleg.design/unslop)). `Type: Plugin + Skill` · `Platforms: Claude Code, Codex`
- [usage-float](https://github.com/akiiwa-games/usage-float) — Exports multi-account AI subscription quotas and reset-window telemetry for agent routing workflows via a headless CLI, a local JSON cache, and a check-quota skill, with a Windows quota HUD. `Type: CLI + Skill` · `Platforms: Claude Code, Codex, Antigravity, Paseo`
- [Wavegrain](https://github.com/wavegrain/wavegrain-mcp) - Lets an Agent plan, make, edit, schedule and export TikTok slideshows and Instagram carousels in a Wavegrain account through a hosted MCP server, a Claude Code plugin and an Agent Skill ([website](https://wavegrain.com)). `Type: MCP + Plugin + Skill` · `Platforms: Cross-platform`

## Using a Listed Project

1. Open the linked canonical source and read its current documentation.
2. Review its `SKILL.md`, scripts, dependencies, requested permissions, and external services before use.
3. Follow the upstream installation instructions for your agent platform.
4. Confirm that its license, platform support, data handling, and security assumptions fit your environment.

Compatibility and availability can change; the upstream repository is the source of truth.

## Contributing

For a normal listing pull request:

1. Add or update one upstream project in the appropriate section.
2. Edit **both** `README.md` and `README_ZH.md`, keeping the name, URL, type, and platform metadata in sync.
3. Change only those two files; do not vendor the upstream skill into this repository.

Entry format:

```markdown
- [Project name](canonical public source) — One concise, factual description. `Type: Skill` · `Platforms: Cross-platform`
```

Read [CONTRIBUTING.md](CONTRIBUTING.md) for eligibility, ordering, disclosure, pull-request scope, and commit-signing requirements.

## References

- [Agent Skills specification](https://agentskills.io/)
- [Build skills with Codex](https://learn.chatgpt.com/docs/build-skills)
- [Extend Claude with skills](https://code.claude.com/docs/en/skills)

## License and Disclaimer

The documentation and assets in this repository are available under the [MIT License](LICENSE). Linked projects use their own licenses and terms. Inclusion does not imply endorsement, compatibility guarantees, or security review.

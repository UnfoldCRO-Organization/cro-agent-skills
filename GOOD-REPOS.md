# Good Repos — a tracked library

A curated list of Claude Code skill, plugin, and tooling repos worth knowing about, with our verdict on each. Reviewed monthly (see the log at the bottom); entries move between sections as upstreams change.

Verdicts: **Adopted** (in use) · **Subset** (we took part of it) · **Watching** (promising, not yet in use) · **Parked** (deferred, has a blocker) · **Skipped** (evaluated, not worth it for us).

## Skills & skill packs

| Repo | What it offers | Verdict | Notes |
|---|---|---|---|
| [garrytan/gstack](https://github.com/garrytan/gstack) | QA/browser, ship, review, debug, planning workflow toolkit | Adopted | Self-updating via its own upgrade skill |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | CRO, ads, analytics, attribution, social, copy, popups | Adopted | 12 skills |
| [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | ~25 technical/content/local SEO skills + site audit | Adopted | Full pack |
| [WordPress/agent-skills](https://github.com/WordPress/agent-skills) | Official WordPress dev skills (plugins, REST, WP-CLI, perf) | Adopted | 6 skills |
| [emilkowalski/skills](https://github.com/emilkowalski/skills) | Web motion + Apple-style fluid UI design engineering | Adopted | 9 skills (native/Swift/Sonner-only ones skipped) |
| [zubair-trabzada/geo-seo-claude](https://github.com/zubair-trabzada/geo-seo-claude) | GEO / AI-search (citability, crawlers, llms.txt, platforms) | Subset | 5-skill subset, pinned commit; ships an unused webapp/white-label dir |
| [Shopify/liquid-skills](https://github.com/Shopify/liquid-skills) | Official Shopify Liquid theme skills | Subset | a11y skill only |
| [mattpocock/skills](https://github.com/mattpocock/skills) | TypeScript / testing skills | Subset | TDD skill only |
| [trailofbits/skills](https://github.com/trailofbits/skills) | Security tooling skills | Subset | supply-chain dependency auditor only; needs `uv` |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | Fresh Reddit/X/YouTube/HN research over last 30 days | Adopted | Keep its `assets/` dir |
| [obra / superpowers (official marketplace)](https://github.com/obra/superpowers) | Methodology plugin: plans, parallel agents, review, TDD, debugging | Skipped | 15 skills, all overlap our dev / review / plan / tdd / investigate skills; pure context cost |
| [zubair-trabzada/ai-marketing-claude](https://github.com/zubair-trabzada/ai-marketing-claude) | Marketing skill pack | Skipped | Overlaps marketingskills; no unique capability |
| [kepano/kepano-obsidian](https://github.com/kepano/kepano-obsidian) | Obsidian setup/config | Skipped | Not Claude skills; personal note-taking |
| [dietrichgebert/ponytail](https://github.com/dietrichgebert/ponytail) | "Lazy senior dev" mode: smallest change that solves the task, plus a `shortcut:` debt ledger | Adapted | 2 skills (`ponytail`, `ponytail-debt`) hand-copied at ebd8654 (v5.3.3); plugin hooks, statusline and cost ledger skipped |

## Plugins

| Repo / marketplace | What it offers | Verdict | Notes |
|---|---|---|---|
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | Always-on terse output mode | Adopted | v4.0.1, active |
| cloudflare (official plugin) | Cloudflare Workers/DNS/security skills + MCP | Adopted | |
| higgsfield (official plugin) | Media generation (image/video/audio) MCP + skills | Adopted | |
| shopify-ai-toolkit (official plugin) | Shopify dev surface skill | Adopted | |
| liquid-lsp (official plugin) | Liquid language server | Adopted | |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | Auto-captures every tool call and prompt into a searchable memory with AI summaries | Skipped | Redaction off and auto-update from `main` on by default; telemetry opt-out; overlaps file-based memory |

## Tools & agents (non-skill)

| Repo | What it offers | Verdict | Notes |
|---|---|---|---|
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | Multi-platform outreach / social automation | Parked | Core only; needs social-account cookies we won't wire |
| [vxcontrol/pentagi](https://github.com/vxcontrol/pentagi) | Autonomous pentest agent | Skipped | Heavy infra; out of scope for day-to-day work |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | Local audio→text (Whisper) + TTS desktop app | Skipped | Trialed and removed; standalone app, not a skill |
| [Gathin23/cleanyourtv](https://github.com/Gathin23/cleanyourtv) | Debloat any Android/Google TV over Wi-Fi via ADB; Apple-TV-style launcher | Noted | Standalone app (Java, ~33k★), not a Claude skill; useful utility |
| [flyingrobots/graft](https://github.com/flyingrobots/graft) | Repo context layer: persistent Markdown knowledge-graph of a codebase for coding agents (MCP) | Watching | v0.x, single maintainer, ~353 dl/wk, no install scripts; writes gitignored `.graft/` + a CLAUDE.md snippet. Per-repo opt-in trial, not a global install |
| [calesthio/OpenMontage](https://github.com/calesthio/OpenMontage) | Agentic video production inside a coding assistant (Remotion/FFmpeg/HyperFrames) | Watching | AGPL, ~72k★ but **700+ skill files** — far too heavy to auto-load; evaluate as a separate on-demand repo; overlaps Higgsfield cloud video |
| [VRSEN/agency-swarm](https://github.com/VRSEN/agency-swarm) | Python multi-agent framework on the OpenAI Agents SDK | Skipped | Different stack (standalone OpenAI app), not Claude Code skills/agents; orchestration already covered by dev-agents + subagents |
| claude-memory-mcp & similar per-repo memory MCPs | Persist AI memory as a file committed to the repo | Skipped | Committing AI memory to git conflicts with our "no AI md on GitHub" rule; file-based memory already covers it. For codebase memory prefer Graft (gitignored) |
| [github/spec-kit](https://github.com/github/spec-kit) | Spec-Driven Development CLI (`specify`): constitution, spec, plan, tasks, implement as per-project agent skills | Watching | MIT, GitHub-official, offline init works; per-project only. Writes `.claude/skills/speckit-*` + `.specify/` into the repo; overlaps novibe, dev-kickoff and dev-agents |

## Reference & asset links (non-repo)

External resources (not repos or skills) kept here for quick recall during design/content work.

| Resource | What it offers | Notes |
|---|---|---|
| [carlogos.org](https://www.carlogos.org/) | Car-manufacturer logos, emblems and brand history; HD PNG/SVG downloads | Asset reference for automotive design work. ⚠ Brand logos are trademarks — use within trademark / fair-use limits, never as our own marks |

## Terse-output comparison (why caveman)

Several repos offer a compressed / low-token output style. We compared them and chose **caveman**:

| Option | Approach | Verdict |
|---|---|---|
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | Terse "caveman" voice; keeps all technical payload; persistent toggle; packaged plugin | Adopted |
| Karpathy-style terse prompts | Prompt-only, no packaging, no mode persistence | Skipped — no toggle/persistence |
| Other "ultrafast/minimal" prompt gists | Drop detail to save tokens | Skipped — lose technical substance |

caveman won on: keeps every fact/command/path exact, has an on/off toggle that persists across a session, and ships as a maintained plugin with a marketplace update path.

## CRO Agent Skills vs other skill libraries

How this repo compares to other public Claude Code skill collections. Most are either single-domain packs or raw dumps; this one is a curated, opinionated, security-gated set across several domains, with verdicts and a monthly-maintained repo index.

| Repo | Scope | Curated / opinionated | Security-scrubbed | Maintained cadence | Comparison / verdicts |
|---|---|---|---|---|---|
| **CRO Agent Skills** (this repo) | Multi-domain: dev, planning, SEO, security, data, legal | Yes — verdicts + skip reasons | Yes — leak gate on every publish | Monthly review + third-party drift | Yes — this file |
| anthropics/skills (official) | General/reference examples | Reference, not opinionated | n/a | Per release | No |
| obra/superpowers | Dev methodology | Yes | n/a | Active | No |
| coreyhaines31/marketingskills | Marketing only | Yes | n/a | Active | No |
| AgriciDaniel/claude-seo | SEO only | Yes | n/a | Active | No |
| emilkowalski/skills | Motion/UI only | Yes | n/a | Active | No |
| awesome-claude-* lists | Link lists | Links, no verdicts | n/a | Varies | Link-only, no verdicts |

What makes this one worth a star:
- **One opinionated set, many domains** — not a single-topic pack, not a raw link dump.
- **Honest verdicts** — every tracked repo is marked Adopted / Subset / Parked / Skipped with a reason (this file).
- **Safe to copy** — a leak gate runs before anything is published; no secrets, no client data.
- **Kept fresh** — monthly review + automated drift checks on the upstreams it depends on.

## How this list is maintained

- Reviewed on the **1st of each month** (a scheduled workflow opens a reminder issue).
- Each review: re-check adopted upstreams for drift (`scripts/update-third-party.sh --check`), reconsider Parked/Watching entries, add newly-found repos, and record the pass in the log below.
- Adopted entries also appear in [`third-party-sources.json`](third-party-sources.json) with pinned versions.

## Review log

### Reviewed 2026-10
- Initial library. Adopted set matches `third-party-sources.json`. Skipped: superpowers (full overlap), ai-marketing-claude (overlap), pentagi (scope), kepano-obsidian (not skills), VoiceStudio (standalone app). Parked: Agent-Reach (needs social cookies).

### Reviewed 2026-10-27
- Evaluated graft, OpenMontage, codebase-memory MCPs, agency-swarm. **Watching:** graft (repo context-graph MCP — best fit, per-repo opt-in, pre-1.0 so not auto-installed), OpenMontage (huge but 700+ skill files, too heavy to auto-load). **Skipped:** agency-swarm (OpenAI-SDK stack, not Claude skills), git-committed memory MCPs (conflict with no-AI-md-on-GitHub). None auto-installed.

### Reviewed 2026-10-31
- Evaluated [Jakeschincariol/duel-skill](https://github.com/Jakeschincariol/duel-skill) — cross-model adversarial review (Claude defends its answer against an OpenAI critic over 1–3 rounds, returns a retained/revised/dropped/unresolved claim ledger). MIT, stdlib-only, security-careful (flags as data, `store:false`, run folder git-ignored). **Skipped:** capability already covered — single-provider adversarial pass by codex-challenge, and the stronger multi-model version by llm-council. Clean reference, nothing new to adopt.

### Reviewed 2026-11-04
- Added [carlogos.org](https://www.carlogos.org/) to **Reference & asset links** — car-brand logo library (emblems, HD PNG/SVG, brand history) for automotive design work; non-repo resource, trademark-use caveat noted.

### Reviewed 2026-11-07
- Evaluated [elayadesign/ai-design-skills](https://github.com/elayadesign/ai-design-skills) — two pure-markdown skills, `figma-designer` (opinionated Figma-MCP token/state rules) and `landing-page-design` (intake → structure → conversion copy → SEO/AEO → visual tokens). MIT, 14.7k★, validator script clean (no eval/exec/subprocess/network), zero code execution. **Watching:** quality anti-slop reference but heavy overlap — landing-page-design duplicates cro + copywriting + website-design + refero-design + responsive-polish; figma-designer overlaps the official Figma skills and our Astryx approach. Not adopted.

### Reviewed 2026-11-19
- Evaluated [Alishahryar1/free-claude-code](https://github.com/Alishahryar1/free-claude-code) — local proxy that points Claude Code (and Codex, Antigravity, etc.) at 61 providers, including free NVIDIA NIM / OpenRouter tiers, local Ollama/LM Studio, and ChatGPT / Copilot subscriptions via OAuth; admin UI plus Discord/Telegram remote control. AGPL-3.0, ~71k★, actively maintained, `curl | sh` installer. **Skipped:** every prompt and file read routes through third-party free tiers (confidentiality), subscription-OAuth reuse risks provider ToS, Claude-tuned skills degrade on translated open models, and one process holding all keys plus a chat-controlled shell is a large attack surface.
- Evaluated [caldoai/skills `untangle-codebase`](https://github.com/caldoai/skills/tree/d5b68dace378219890d821adb3685538e2c69b04/skills/untangle-codebase) — whole-codebase refactor skill with a strong "should these pieces change together?" taxonomy (hidden coupling, needless coupling, surplus, special cases as design signal) and a worked decision-log example. MIT, ~1.5k★. **Adapted:** the heuristics are good but it has no guardrails ("do not stop until nothing is left", no baseline tests, no isolated branch, deletes tests on judgment), so we rebuilt it as a review-first skill — read-only decision log by default, edits only after approval, isolated worktree, one commit per fix, test deletions listed first — with the MIT notice kept.
- Evaluated [NeuraCerebra-AI/detangle-codebase-skill](https://github.com/NeuraCerebra-AI/detangle-codebase-skill) — review-first architecture cleanup with a solid execution contract (explicit `execute` gate, isolated worktree, never push/merge/rewrite history). **Skipped:** no license, 0★, single-day repo since abandoned, generic heuristics and a heavy five-plans process; its safety ideas were reimplemented independently in our own wording.
- Evaluated [NeuraCerebra-AI/github-launch-kit](https://github.com/NeuraCerebra-AI/github-launch-kit) — builds a repo's README, llms.txt, topics, About line and animated SVG visuals from the actual code, with parallel research lanes (GEO, attention, keywords, competitors, citations), a retain-first name gate, a fixed no-hype voice and an adversarial critique loop; hard bans on invented stats and em dashes. MIT, markdown only, 0★ but well built. **Adapted:** references kept unchanged; added rules for no AI attribution, no agency branding on client repos, PR-only landing and account-scoped `gh repo edit` on request only.

### Reviewed 2026-11-20
- Evaluated [0sec-labs/foxguard](https://github.com/0sec-labs/foxguard) — fast local scanner for code flaws, secrets, dependencies and crypto risk (Rust, MIT, 200+ rules, taint tracking, 14 languages, SARIF / Semgrep-compatible JSON). Source check: the hosted GitHub App that uploads code is a separate build, off by default; the CLI's only network call is the OSV dependency lookup (package names and versions only), which `sca_offline` disables. **Adopted (optional CLI):** pinned 0.14.2 in its own venv; a trial with all network denied ran in under a second, but 3 of 3 "high" findings on a real app were false positives or informational, so triage every result.
- Evaluated [0sec-labs/0security](https://github.com/0sec-labs/0security) — harness for persistent AI security agents ("sentinels"), Apache-2.0, ~1.5k★, `curl | bash` install, offensive-capable ("only point it at systems you own or are authorized to test"). **Skipped:** same scope reasons as PentAGI; heavy autonomous platform, not a skill, and our security skills already cover day-to-day review.

### Reviewed 2026-12-06
- Evaluated [dietrichgebert/ponytail](https://github.com/dietrichgebert/ponytail) — "lazy senior dev" plugin: a ladder of cheaper options before writing code (does it need to exist, already in the codebase, stdlib, installed dependency, one line), a `shortcut: <limit>, <when to upgrade>` comment convention, and a "never cut" list (validation at trust boundaries, data-loss handling, security, accessibility). MIT, v5.3.3. **Adapted:** only the `ponytail` and `ponytail-debt` skills, hand-copied at ebd8654 with LICENSE and a NOTICE. Skipped the plugin's SessionStart / SubagentStart / UserPromptSubmit injection hooks, the per-turn cost ledger and statusline, and the `ponytail-review` / `ponytail-audit` skills, which overlap code-review, security-audit and untangle-codebase.
- Evaluated [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) — persistent memory plugin: hooks on every tool call and prompt, a local worker, and AI summaries stored for later search. Apache-2.0, v17.2.4. **Skipped:** captures all tool input/output with redaction off by default (`CLAUDE_MEM_REDACT_ENABLED: 'false'`), so secrets and client data would land in its store and in summary calls; auto-update pulls an unpinned manifest from GitHub `main` by default; PostHog telemetry is opt-out; per-tool-call summary calls cost plan usage; the README promotes a crypto token and the installer pushes a paid trial. The file-based memory system already covers the need.

### Reviewed 2026-12-07
- Evaluated [github/spec-kit](https://github.com/github/spec-kit) — GitHub's Spec-Driven Development toolkit: a Python CLI (`specify`, v1.4.8) that installs `/speckit-*` skills for constitution → specify → clarify → plan → tasks → analyze → implement, plus shell scripts and templates under `.specify/`. MIT, ~154k★, released several times a week. Source check: no telemetry; core assets ship inside the wheel. A trial `specify init --integration claude` with all network denied succeeded and wrote 9 project skills plus `.specify/` only, with no hooks, no settings change and no git operations (branching is an optional extension). Catalog fetches (presets, integrations, 209 community extensions) hit `raw.githubusercontent.com`, and URL installs need `--trust-extension-urls`. **Watching:** solid and safe, but per-project rather than global, its skills and spec files would need excluding from client repos, and the flow overlaps novibe (Gherkin → C4 → BDD), dev-kickoff and dev-agents. Candidate for a greenfield project where a written spec is the deliverable.

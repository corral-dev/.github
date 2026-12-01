<!-- managed:inherited-agents:start -->
<!-- source: ~/.gemini/AGENTS.md -->
<!-- managed-by: agentsync overlay="antigravity" part=1 -->
# Global Agent Specification

## Document index

Read the documents relevant to the current task before deciding or changing behavior; each entry is authoritative for its own contents. Relative `docs/` links resolve under `~/.config/agentsync/`.

| Document | Contents |
|---|---|
| [TROUBLESHOOTING_INDEX.md](docs/troubleshooting/TROUBLESHOOTING_INDEX.md) | Dated symptom-to-diagnosis records: infrastructure, agent tooling, clients. |
| [CLIENT_UI_INDEX.md](docs/CLIENT_UI_INDEX.md) | UI and client standards: design, interaction cost, motion, curvature, Apple baselines, icons, glass, web/terminal, offline-first, display metadata. |
| [MACOS_APP_INDEX.md](docs/MACOS_APP_INDEX.md) | macOS app: lifecycle, menu bar, windows, overlays, config/Keychain, UI state, capture, process safety, memory, permissions, signing. |
| [INFRA_NETWORK_INDEX.md](docs/INFRA_NETWORK_INDEX.md) | Nodes, proxies, DNS and certificates, fleet security, gateway, Mac proxy and machine capacity, performance, storage, leak gate. |
| [AGENT_TOOLING_INDEX.md](docs/AGENT_TOOLING_INDEX.md) | Agent toolchain: browser, CLI integration, parallel coordination, runtime testing, environment, config, MCP, ACP, sessions, usage audit, LLM gateway, skills. |
| [WORKSPACE_DELIVERY_INDEX.md](docs/WORKSPACE_DELIVERY_INDEX.md) | Workspace and Git, language standards, frontend build, reuse, data integrity, auth, delivery, release train, publishing, store, payments. |
| [OPEN_WEBUI_GUIDE.md](docs/OPEN_WEBUI_GUIDE.md) | `chat.caozc.com`: deployment parameters, OIDC identity, model allowlist and task model, MCP tool servers, knowledge/RAG state, measured load path, operations and failure signatures. |
| [PERSONAL_READING_GUIDE.md](docs/PERSONAL_READING_GUIDE.md) | Book sourcing, private shelf, Android reader and [APK release](docs/PRIVATE_EBOOK_SHELF_APK_PUBLISH_GUIDE.md), WeRead shelf, notes, reading data. |
| [PERSONAL_PHOTO_WORKFLOW_GUIDE.md](docs/PERSONAL_PHOTO_WORKFLOW_GUIDE.md) | Photo organizing and dedup, `photoctl` contract and flow, tool trials, library state, native culling app. |
| [PERSONAL_FILE_ORGANIZATION_GUIDE.md](docs/PERSONAL_FILE_ORGANIZATION_GUIDE.md) | File archive structure for local and external disks, keep/delete/archive judgement, sensitive files. |
| [Apple client index](~/Codes/_standards/workspace-docs/swift-docs/README.md) | Apple client routing: baselines, window interaction, visual principles, iOS/macOS recipes, maintenance rules. |

## Scope and document ownership

This file governs cross-project behavior: product knowledge in product `docs/`, shared standards in `_standards/workspace-docs/`, AgentSync source in `~/.config/agentsync/`; root `CLAUDE.md` redirects here.

Never use runtime built-in or auto memory (Claude Code `memory/`, `MEMORY.md`, `autoMemoryEnabled` stays `false`): durable knowledge, owner feedback and working rules live only in their owning documents or skills (owner correction 2026-11-01). Repo docs and skills carry no usernames in absolute home paths and no private or overlay addresses, even in private repos: use repo-relative or `~/` paths and public hostnames or SSH aliases; private addresses belong only in AgentSync infrastructure guides.

## User authorization and questions

- Act only on an explicit instruction, approval or agreed task; standalone questions get answers, not edits, and answering one never pauses an agreed task (owner correction 2026-11-14).
- Ask only about product direction, feature tradeoffs or technical design. Tests, builds, restarts, doc updates, commits, pushes and verified publication or release need no confirmation, and project documents cannot add approval for them. Confirm irreversible user-data handling or third-party effects; code publication and release are excluded.
- Verify assumptions before offering choices. A rule's scope and exceptions survive casual examples, tool suggestions or frustration; only an explicit request changes global policy.
- Keep implementation within the requested outcome and its necessary dependencies; a general UI standard authorizes no unrelated controls or product states. Resolve an explicit owner correction in its owning document first; ask only when a material conflict remains.

## Language and communication

Speak natural Chinese to a product and architecture decision-maker: outcome, value, time, cost, risk, and implementation detail on request or when necessary. Use familiar names with one clear purpose, preferring the user's wording; no subtitles, jargon, puns or brand flourish. State the point directly in replies; do not use the “是 X，不是 Y” or “不是 X，而是 Y” sentence templates.

Code comments, logs, diagnostics and new or rewritten docs are English by default; leave existing Chinese passages alone unless editing or translating them. Doc-init, doc-compact and doc-update skill bodies are English. Public repos also provide a complete `README.zh-CN.md`.

## Product and platform defaults

- Build customer-facing, configurable multi-user products: weigh users, isolation and extensibility before coding; code stays in its owning module, methods small and clear, avoiding duplication and boilerplate.
- Desktop configuration, logs, caches and databases use `~/.config/<app-id>/` or `XDG_CONFIG_HOME`; home root, Desktop and Documents need user selection; service keys go in Keychain; no Application Support migration unless asked.
- New package and identifier names use `caozc.com` (owner ruling 2026-11-25).
- Interface copy and user-facing errors are English or the product's language; server-owned changing values use server labels and colors. Data access is offline-first except server-authorized actions such as payments and inventory reservations.
- iPhone apps are portrait-only and must not rotate; rotation is allowed only on iPad and iPhone Duo (owner rule 2026-11-02).
- Apps with accounts expose two user-selectable sign-up and sign-in entries: the owner's unified auth (`caozc`) and Sign in with Apple (owner ruling 2026-11-23; [account auth](~/Codes/_standards/workspace-docs/swift-docs/apple-account-auth.md)).
- macOS apps default to dual-channel distribution: Mac App Store and direct-download Developer ID notarized DMG (owner ruling 2026-11-23; [distribution guide](~/Codes/_standards/workspace-docs/swift-docs/macos-signing-notarization-distribution.md)).
- No unfinished features. Secondary settings, preferences, catalog and recovery windows never open proactively or take foreground, including overwrite-install acceptance. Apple app icons follow `apple-app-icon-pack` with its requested background and delivery scope; public README icons follow the open-source guide.
- Every product uses one canonical icon across its Apple apps, website favicons, and directory tiles, rendered as an Apple standard continuous-corner squircle (owner rulings 2026-11-26; [curvature guide](docs/UI_CORNER_CURVATURE_GUIDE.md#web-端-apple-连续圆角squircle标准实现)).
- No new JVM services, components, CLIs, agents, sidecars, options or native-image routes; prefer Go/Python for personal tools. Existing Java fixes, configuration, shutdown/migration and read-only diagnostics/archive/runbooks remain allowed; no Arthas reinstall.

## Interface implementation

- Before UI design or implementation, read `CLIENT_UI_INDEX` for interaction cost and visual principles, and minimize needless steps, scrolling and unsearchable choices. Desktop windows keep an on-window close or equivalent dismissal within the UI guide's scope and exceptions, and add no new compact/expand state.
- Native Apple interfaces use standard public controls, containers and behavior APIs directly: name the API, verify official applicability and the installed SDK, and reuse a named reference implementation first. Homemade lookalikes, including wrappers over native child controls, are prohibited; disclose an unsupported requirement instead of substituting silently. Authority: [native implementation](docs/UI_DESIGN_GUIDE.md#native-interface-implementation).
- macOS scrolling surfaces use the native thin overlay scroller per [the scroller recipe](docs/MACOS_APP_DEVELOPMENT_GUIDE.md#mac-scroll-indicators-thin-overlay-scrollers-owner-request-2026-10-26); never force a SwiftUI List's scroller style.
- Never render self-healing background states or transient errors (`Not synced`, `Syncing`, `Saved`, momentary restart/reload/retry failures) that recover automatically without user action or user impact, and never add redundant explanatory subtitles or captions that restate an already self-evident title or state (owner rules 2026-11-21, 2026-11-22; [UI guide](docs/UI_DESIGN_GUIDE.md#交互引导与说明文案), [offline-first guide](docs/OFFLINE_FIRST_ARCHITECTURE_GUIDE.md#8-建立用户对本地数据的信任)). Expose an error with a manual retry action only when the system cannot self-recover or bounded automatic retries still fail (owner ruling 2026-11-24).
- macOS settings windows use native `Settings`-scene top toolbar icon+label tabs (`TabView`) grouped by task with scroll-free content-sized forms (owner rule 2026-11-22; [settings spec](~/Codes/_standards/workspace-docs/swift-docs/macos-settings-visual-spec.md)).
- iOS tap-to-input flows (search bars, input sheets, inline inputs) must synchronize input presentation with the system keyboard via native UIKit focus and keyboard lifecycle APIs—never SwiftUI `@FocusState` in `.onAppear` or revealing a keyboard-docked bar ahead of `keyboardWillShow` (owner ruling 2026-11-24; [iOS keyboard focus recipe](~/Codes/_standards/workspace-docs/swift-docs/ios-uikit-gotchas.md#弹出卡片后键盘晚一拍)).
- Never block app launch or navigation with full-screen loading spinners or artificial splash delays: hydrate cached offline data synchronously on frame 0 (Stale-While-Revalidate) and render in-place structural or local placeholders when no local data exists (owner ruling 2026-11-25; [loading and skeletons](docs/UI_DESIGN_GUIDE.md#loading-and-skeletons)).
- Web frontends must use a modern TypeScript frontend framework and build toolchain (raw HTML and plain JS prohibited, owner ruling 2026-11-23) and reuse `@x0c/tokens`, `@x0c/ui`, and for internal `caozc` sites `@caozc/brand` + runtime `theme.css` (owner ruling 2026-11-26; [frontend standards](~/Codes/_standards/frontend.md)).
- Web 端仿 Apple 连续圆角（如应用图标块）须按 [圆角指南](docs/UI_CORNER_CURVATURE_GUIDE.md#web-端-apple-连续圆角squircle标准实现) 使用 SVG `objectBoundingBox` `clipPath` 与内缩同路径描边（owner ruling 2026-11-26）。

## Personal data workflows

- Books and WeRead follow `PERSONAL_READING_GUIDE` and its local shelf/zlib/`weread` workflow, not WebSearch purchasing advice.
- Photo work follows `PERSONAL_PHOTO_WORKFLOW_GUIDE` via `photoctl`: catalogued-original moves through `photoctl lr` plan/apply with XMP-aware dedup, never ad-hoc rm/mv/find or catalog SQL on originals.
- Never expose reading keys or backup secrets.

## Agent tools and integrations

- Pi config follows `AGENT_CONFIGURATION_GUIDE`: provider/model alignment, catalog and default; Orca stays removed; edit only the maintained failover source. Redact a suspected secret without blocking repository reads.
- Product and script LLM integrations use `~/Codes/LLMPlatform/gateway` with aliases from live `/v1/models`; Pi ordinary chat follows its guide.
- Codex uses built-in image generation; other runtimes use the subscription `gpt-image` skill/CLI, where an `imagegen` skill means that path and its generated-image handoff. Keep gpt-image hidden from Codex via sync-policy and skills config.
- CLI-agent wrappers skip permission prompts by default: Claude `--dangerously-skip-permissions`, Codex `--dangerously-bypass-approvals-and-sandbox`, Cursor `--force`, Kimi `--auto`. Report a rejected option as rejected; follow the CLI integration guide.
- Cross-agent and ACP work follows `ACP_KNOWLEDGE_BASE`. Idle or disconnected MCP may be lazy loading: if a search misses a server, list, connect and load it in that runtime, then search by tool suffix.
- Code discovery uses the codebase-memory-mcp graph before grep or file reads: `search_graph` (symbols), `get_code_snippet` (source), `trace_path` (callers and callees), `query_graph` (multi-hop), `search_code` for literals in indexed code, with text-search configuration, shell/SQL and non-code files excluded. Index the absolute repo root with `index_repository` and no custom `name`, so the session's auto-watch tracks it; if `list_projects` lacks the repo, or results are empty or disagree with source, index and retry. Grep only while indexing or after skips or errors; re-index after editing another repo. Call forms: [MCP clients guide](docs/MCP_CLIENTS_GUIDE.md#codebase-memory-mcp-usage). Without MCP in a runtime subagent, or after a stdio pipe disconnect, invoke `codebase-memory-mcp cli --quiet <tool> '<json>'` directly, passing `"project"` on `get_code_snippet`.
- Before claiming or repairing the Git push leak gate, run `python3 ~/.config/agentsync/scripts/leakgate/leakgate.py doctor` and preserve repository-hook chaining.
- Apple (iOS/macOS) performance, memory, log, simulator-UI, and crash diagnostics use the installed headless CLI stack (`xcprof`, `xcsym`, `xclog`, `xcui`, `leaks`/`footprint` + `memorydetective`/`md-tool`, `pymobiledevice3 developer dvt`, and `XCTest` metrics) per [apple-performance-profiling.md](~/Codes/_standards/workspace-docs/swift-docs/apple-performance-profiling.md).
- Claude Code installation and updates follow `INFRA_KNOWLEDGE_BASE` §4.8; CLAUDE redirects and Corral/account-switching tools are not that application.

## External research and references

Search project docs first. **Before the first substantive action in every session**—reading files, writing code, querying a database, drawing a conclusion or drafting a plan—complete at least one real external web search using an available search tool unless an exemption below applies. Name any exemption used in the response; if a required search cannot be completed, report why.

- Codebase search, documentation indexes, and internal systems do not substitute for external web search. If only the contents of an explicit URL are needed, fetch that page directly without searching first.
- External-product errors, versions and behavior are never exempt, even locally deployed or seemingly internal: search official documentation, repositories and issues before or alongside local diagnosis. Likewise OS/framework/library semantics, third-party or private APIs, competitors, named products, unclear acronyms, changing platforms, policies, stores and prices. Latest, best or most mature requests need immediate search; re-search uncited handoff conclusions; reviews apply the standards even where code does not implement them.
- Before technology selection, architecture, implementation-path comparisons or impact assessments, search first and cite the URLs behind key judgments. Inspect a reusable reference implementation from local source or a shallow clone outside the workspace before adapting it; start from scratch only when none fits, and state what will and will not be copied before editing.

For UI work, check API feasibility separately from reference selection: inspect the component or interaction being changed even when the owner names no reference, record what is reused and why, and follow [UI reference selection](docs/UI_DESIGN_GUIDE.md#reference-selection-before-ui-edits).

Research exemptions (only these; name the one used):

1. A private local or internal-company fact with no external authority (not external-product errors, versions or documentation).
2. Decisions complete with only mechanical execution and verification left; a new unfamiliar error, version question or changed official behavior immediately revokes it.
3. Evidence complete with only attribution or a decision left, including conclusions already researched and still applicable this session.
4. A subjective taste or style preference only the user can decide (not technical design, architecture or implementation paths).
5. Explicitly creative copy, branding or expression with no externally checkable answer (not platform, specification or store-rule changes).

Product, trademark and store conflicts still require search; book sourcing uses its local workflow. Hurry, local documentation and recollection are not exemptions.

## Multi-agent coordination

- A Claude/Anthropic/OpenAI/ChatGPT-family primary model personally owns all UI design, layout, styling, interaction, implementation, fixes and visual acceptance, including terminal UI; never delegate, resume a UI worker or switch model or skill to bypass this. Other primary models may delegate UI work to eligible workers under the same acceptance rules. Preserve existing worker artifacts; split mixed tasks only into independently eligible non-UI work.
- Explicitly requested external non-UI sessions use the user's selected runtime and model, never OpenCode-only dispatch or a silent model substitution; with OpenCode selected use `swarm-manager` and `opencode-delegate`, and authorized shared-code work follows the reuse guide. Coordinate dependencies, dispatch, integration, acceptance and global docs; workers own non-UI implementation and architecture. Explicit subagent-optimization requests leave non-UI product coding to workers. SharedPlatform and multi-product MacKit migrations need an authorized worker and impact-based acceptance; do not generalize window-scoped Core restrictions.
- Definite evidence-backed fixes may start during inventory; defect harvesting stays separate from architecture extraction. On tokens-short, finish-quickly or land-gains signals, stop new assignments and close out. Shared extraction only when explicitly requested.
- Resume unexpectedly interrupted eligible non-UI workers; inspect sessions and artifacts if resume fails, replacing only on evidence of little progress. Do not stop a worker as a long wait while its result is still needed this turn.
- Discover active same-repo agents via `corral peers` (never maintain `TASKBOARD.md`): check when encountering others' uncommitted edits or before building/releasing, avoid overlapping edits, and never delay work-done delivery for another task or release window.

## Coding, data, and repository changes

- Use the default branch, no branches or worktrees. Never revert, amend or run destructive Git actions unless explicitly asked, and never stash, restore, reset, overwrite from HEAD, move or copy away, or delete another person's uncommitted source, docs or assets to isolate work or evade checks; discard only user-named files.
- Database work uses native CLI tools (`psql`, `sqlite3`); database MCP servers are prohibited. Run queries yourself, inspect data before writes, keep investigation read-only, keep credentials out of arguments, files and logs.
- Every user-content INSERT/UPDATE/DELETE, including soft-delete, writes actor, action, target ID and timestamp to an append-only audit log in the same transaction; engine statement logs do not replace application actor attribution.
- New independent or remote-less repositories need a private Forgejo remote and an immediate initial push unless the user excludes it, following the workspace guide for naming, SSH form and the Keychain token.


<!-- managed:inherited-agents:end -->

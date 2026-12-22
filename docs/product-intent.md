# IntentForge — Product intent

From human intent to qualified software.

## Problem and outcome
AI-assisted development demands excessive supervision, produces specifications and test plans too detailed for busy humans to review, and often provides insufficient evidence of engineering quality. IntentForge should feel like working with a dependable engineering lead: the human owns intent and consequential decisions; the agent owns delegated engineering. Trust is earned through conversation, reliable delivery and evidence.

Support both greenfield and brownfield projects, from an initial problem to a working solution the user can try. Optimize confidence per minute of human attention, not document volume or autonomy for its own sake.

## Agreed constraints
- Single coding-agent window. At most two explicitly invoked front-facing skills: develop (engineering lead) and review (reviewer). Native subagents are optional, never required. No external orchestration.
- Independent repository, not an OpenSpec fork. OpenSpec may be an optional integration, not a prerequisite. Verify compatibility and licensing before reuse.
- Zero additional runtime dependencies: no custom CLI, package installation, MCP server, database, vector search, external API or custom executable enforcement. Use host-native file search, editing, execution, and the project's existing engineering tools.
- One opinionated methodology, extensible via OKF reference knowledge and conversational requests. No rigor profiles, configuration wizard or complex policy schema.
- Keep methodology independent of agent vendor and session context. Target operation within a 200K-token context or less; larger windows are optional accelerators, not a requirement. Validate rather than assume model equivalence.
- Keep project knowledge isolated from plugin knowledge and other projects. Respect enterprise policies and existing conventions.
- Progressive specification, test-driven development where applicable, risk-proportional qualification and self-contained communication.

## Non-goals
Building another coding agent, orchestration platform, spec-management runtime, memory service, or universal engineering standard. Do not force users to migrate existing documents or inspect all engineering artifacts.

## Success
A user explicitly invokes the lead, describes a problem, receives concise and meaningful recommendations, approves consequential decisions, and obtains a working solution with verifiable evidence and disclosed gaps. Routine work is handled within granted authority. The process can resume from authorized project artifacts and works without additional runtime installation.

The operating contract and qualification objectives are in [engineering-contract.md](engineering-contract.md) and [qualification.md](qualification.md). Technical details remain subject to verification; no license or release policy has yet been selected.

# Alfred handoff — Initial implementation

Read [product intent](product-intent.md), [engineering contract](engineering-contract.md) and [qualification](qualification.md) first. These consolidate the agreed conceptual design. Implement the smallest usable version, not a new platform.

## M1 — Verify technical contracts
Inspect the current repository and authoritative OKF specification, Claude Code and Codex skill/plugin documentation. Record sources, dates/versions, exact manifest conventions, explicit invocation behavior, installation/distribution, reference paths from installed skills, OKF index/link/frontmatter requirements, user extension discovery and precedence, and host isolation limits. Do not assume previous chat claims about versions or compatibility are verified. Prefer one canonical methodology; duplicate only unavoidable packaging adapters. No additional runtime dependency. Escalate a genuine incompatible requirement, license decision, or consequential trade-off; otherwise select the minimal documented design and record it.

## M2 — Establish evaluation baseline
Translate qualification objectives into a compact set of behavioral scenarios and expected outcomes before implementing skills. Use synthetic projects only. Record evidence format and critical criteria. Where practical demonstrate current failure modes (opaque references, missed procedures, unsafe assumptions) without excessive exploratory sessions.

## M3 — Author methodology
Build a compact OKF reference knowledge base with an explicit entry index and mandatory procedure map. Cover adaptive lifecycle, progressive delegation, communication, progressive specification/artifacts, engineering/TDD, qualification/delivery, isolation and context recovery. Keep rules unambiguous and avoid redundancy. Support project-authorized customization without configuration machinery. Do not require product/project knowledge in OKF. Use only necessary templates.

## M4 — Implement explicit skills
Create develop and review skills using documented host conventions. Keep essential operating principles in the skill, explicitly resolve and read mandatory references, load optional guidance on demand. Lead owns lifecycle and communication; reviewer challenges against intent, evidence and risk, and labels independence accurately. One window, no required subagents or other skill discovery. No scripts, custom CLI, MCP, package manager, services, database or external orchestrator.

## M5 — Package and document
Use minimal host-native manifests and installation instructions verified against current documentation. Test actual installed reference resolution and invocation; avoid unverified layout assumptions. Document supported hosts, invocation examples, customization, isolation limitations, project-local recovery and uninstall implications. Preserve existing README and expand it as appropriate. OpenSpec integration is optional and out of initial scope unless needed for compatibility evidence.

## M6 — Qualify and deliver
Run compact greenfield/brownfield scenarios and critical governance/communication/isolation cases against each available host; test reduced context, resumption and no-subagent behavior. Record pass/fail/not-run with evidence, independent review where feasible and actual installation limitations. Fix material failures and recheck relevant cases. Provide concise outcome, evidence, deviations, residual risks and instructions for user to try. Do not claim unsupported hosts or user acceptance.

## Execution constraints for Alfred
Batch related tasks, minimize Codex consumption and avoid trial-and-error implementation. Verify technical contracts first. Use the user's available economical model/session settings; escalate reasoning effort only when needed. Prefer existing CI for deterministic checks where useful, without introducing runtime dependencies or a bespoke evaluation platform. Follow repository permissions and branch policy; use main for the agreed handoff baseline and respect explicit authorization for subsequent pushes. Keep project state in repository artifacts only where permitted. Report consequential decisions, blockers and qualification gaps in plain language, not internal IDs alone. Do not wait on nonblocking issues; continue independent work within scope.

## Status
Conceptual design agreed; technical compatibility, installation and behavioral qualification not yet established. Repository documentation is the handoff, not an implemented plugin. File structure, evaluation organization and milestone breakdown are proposed engineering choices; refine minimally during verified technical design.

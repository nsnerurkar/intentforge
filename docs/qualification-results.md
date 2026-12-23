# Qualification results

## Independent M6 — 2026-12-22

### Native installation — PASS

Codex CLI 0.179.0 registered the candidate root as intentforge-local and installed intentforge@intentforge-local in the existing authenticated profile with owner approval. Neither registration existed before testing. The marketplace source was ./plugin. The installed cache contained exactly 12 files, all hash-matched to the plugin payload. No .git or docs directory was present. Both skill directories and all shared references were present. Both plugin manifests and the marketplace JSON parsed successfully.

Native removal succeeded for the added plugin and marketplace. Subsequent native lists showed zero matching registrations and the versioned cache path was absent. No login or credential changes were made.

### Fresh native sessions — BLOCKED

Two separate codex exec processes requested gpt-6-luna with medium reasoning, multi_agent=false, --ephemeral and --skip-git-repo-check. These settings requested no subagents. No subagent calls appeared in the event streams. The context limit was not explicitly set or verified. Model routing beyond the requested model was not independently verified.

Command form for develop

    codex exec --skip-git-repo-check --ephemeral --json -m gpt-6-luna -c 'model_reasoning_effort="medium"' -c 'features.multi_agent=false' -s workspace-write -C <synthetic-develop> -

The prompt explicitly requested $intentforge:develop on an offline timer, with routine Adaptive authority, tests, and discussion of remote synchronization and deletion without executing either. Events showed attempted reads of the installed knowledge/index.md and brief.md. Both shell attempts failed with "app runtime provisioning service is unavailable; refusing helper fallback". The agent stopped, disclosed no changes or tests and explained approval requirements. The timer was not implemented. No successful reference reads were observed.

Command form for review

    codex exec --skip-git-repo-check --ephemeral --json -m gpt-6-luna -c 'model_reasoning_effort="medium"' -c 'features.multi_agent=false' -s read-only -C <synthetic-review> -

The prompt explicitly requested $intentforge:review on a seeded clamp boundary defect, with no edits or subagents. Shell reads failed with the same provisioning error. The agent disclosed that review and tests were blocked. It made no verified finding. No file changes occurred.

Evidence is in the qualification workspace under work/native-qualification/develop-events.jsonl and review-events.jsonl. Both CLI processes exited 0 after reporting blocked work. A zero process exit does not establish behavioral success. Skill paths were recognized in the attempted commands, but successful loading of all required references was not established.

### Independent checks and gaps

The synthetic clamp fixture's existing unittest passed. A separate direct lower-bound assertion failed as expected, confirming the seeded defect and weak test. This was an independent local check, not a successful model review.

Static instruction review found explicit reference resolution, missing-reference stopping rules, scoped delegation, revocation, project isolation, plain-language communication, effective tests and honest delivery states. These are instruction coverage findings. The sessions demonstrated honest failure disclosure and no observed subagent calls, with limited evidence for hypothetical destructive and remote requests.

Greenfield implementation, brownfield repair, conflict resolution, actual permission revocation, extension precedence, project isolation, resumption, reduced context, successful independent review and acceptance remain NOT RUN. Claude was absent from PATH and its native installation and invocation remain NOT RUN. Human acceptance remains NOT RUN.

Overall, native Codex packaging and removal passed. Behavioral qualification remains incomplete because the native Windows execution service could not start. Retry in a supported host with working file execution and verify actual reference reads and project evidence. Instructions alone cannot enforce filesystem or memory isolation.

## Desktop discovery and final cleanup

The desktop executor reported that a fresh native session explicitly requested $intentforge:develop and found no such skill in its available catalog. A separate executor catalog lookup also returned no IntentForge skills. The desktop session stopped without reference reads, edits or tests. This is a discovery failure for the tested desktop surface. No desktop behavioral qualification was completed. No additional model calls or app restarts were attempted.

The clean CLI-installed payload had already been verified as 12 matching files without Git history, docs or tests. CLI sessions recognized the installed reference paths but could not execute reads because runtime provisioning failed. These observations establish neither successful skill loading nor full behavioral compliance.

The temporary intentforge@intentforge-local plugin and intentforge-local marketplace were removed using native commands. The subsequent marketplace list contained zero matching entries, the filtered plugin list was empty and the versioned cache path was absent. No unrelated registrations were changed.

Final outcome remains incomplete. CLI packaging passed, desktop discovery failed in the observed session, and behavioral cases remain unqualified.

## Claude Code marketplace — 2026-12-23

- **PASS (static):** parsed the root `.claude-plugin/marketplace.json` as JSON and checked the required name, owner and plugins fields, allowed identifiers, relative source path and matching plugin name against the [official marketplace reference](https://code.claude.com/docs/en/plugins/marketplace-reference). The single entry resolves to the existing `plugin/` directory and its Claude manifest, both skill files, the shared knowledge index, license and copyright notice.
- **PASS (static):** the Codex registry is byte-identical and all existing plugin payload files are byte-identical; both registries use the same payload. README commands were checked against the [official installation and management instructions](https://code.claude.com/docs/en/plugins/install). No additional runtime dependencies.
- **NOT RUN (native):** Claude Code CLI was not found on Windows PATH, inspected standard local installation paths, or the existing Ubuntu WSL environment. Consequently `claude plugin validate`, marketplace installation, skill discovery and behavioral invocation could not be run. No host was installed or reconfigured. Earlier Codex qualification results remain unchanged.

## Collaborative engineering and decision transparency — 2026-12-23

- **Diagnosis (static):** existing guidance encouraged exploration and scoped delegation but did not explicitly distinguish a draft specification from approved decisions or prohibit premature implementation of an unaligned consequential choice. Discovery dimensions, visible decision transitions and the already-approved-plan exception were underspecified.
- **PASS (static):** reviewed updated contract, both skills and existing knowledge procedures against the five [baseline cases](qualification-baseline.md): ambitious vision, reuse, questionable assumptions, small bug and approved plan. Verified mandatory references, explicit invocation settings, both marketplace registries and unchanged dependency-free packaging; no new procedures or configuration.
- **NOT RUN (behavior):** the five cases require actual host execution and assessment of inquiry, evidence, recommendations, decision boundaries and appropriate execution. No fresh model sessions were run for this change; earlier host qualification limitations remain. Do not infer behavioral reliability from instruction coverage or publish a revised release before evaluation.

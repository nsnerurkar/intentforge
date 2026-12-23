# Intent Forge

**From human intent to qualified software.**

Intent Forge is a lightweight, conversational software development methodology for coding agents. It turns an existing agent into an engineering lead that helps you understand a problem, choose a solution, implement it and establish evidence that it works.

**Status: experimental.** Codex CLI installation and removal have been verified, but execution was blocked in the tested environment and desktop skill discovery failed. Claude Code and end-to-end behavioral qualification remain unverified. Try it on a low-risk project first and report what works and what does not.

## Why Intent Forge?

Specification-driven development can produce extensive requirements and test plans that busy developers cannot reasonably review. Intent Forge keeps detailed engineering artifacts available without making them mandatory reading. The human owns intent and consequential decisions; the agent owns delegated engineering.

- **Problem first:** discover the intended outcome before choosing a solution.
- **Progressive delegation:** start collaboratively or agree on adaptive authority; expand it only with explicit consent.
- **Plain-language communication:** explain decisions, risks and outcomes without requiring specification IDs or document lookups.
- **Evidence-based qualification:** establish acceptance objectives, test meaningfully, disclose failures and distinguish implementation from acceptance.
- **Project-local knowledge:** preserve existing conventions and authorized project state; never treat the plugin as shared client memory.
- **Cost-aware execution:** prefer economical models for straightforward work where host capabilities permit.
- **Zero additional runtime dependencies:** two explicit skills, one shared methodology, no custom CLI, external orchestrator or mandatory subagents.

## How it works

The `develop` skill acts as an engineering lead. The `review` skill challenges a change against its intended behavior, risks and evidence. They consult a shared methodology organized using the [Open Knowledge Format (OKF)](https://github.com/open-knowledge-format/open-knowledge-format). The lifecycle adapts to greenfield development and changes to existing projects; it is not a mandatory sequence of ceremonies.

For example, invoke the development skill and say: "I want a small offline application to track equipment maintenance. Help me decide what to build first." The agent should establish the problem, recommend a minimal solution and guide delivery while involving you in consequential decisions.

Intent Forge is independent of OpenSpec and does not require it. It uses the host agent's native tools and your project's existing engineering infrastructure.

## Use

IntentForge contains two explicitly invoked skills and a shared, read-only methodology. It adds no runtime, packages, services, hooks or external tools. Your project keeps its own engineering tools and conventions.

### Claude Code

Install from the repository's native Claude Code marketplace (user scope):

```sh
claude plugin marketplace add nsnerurkar/intentforge
claude plugin install intentforge@intentforge
```

To register a local checkout instead, run `claude plugin marketplace add .` from the repository root. Both marketplace registries point to the same `plugin/` directory; the Claude installation does not require Codex.

Check the installation with `claude plugin list`, then open a Claude Code session and invoke `/intentforge:develop` or `/intentforge:review`. Reload plugins or start a fresh session if the skills are not visible.

**Update:**

```sh
claude plugin marketplace update intentforge
claude plugin update intentforge@intentforge
```

**Remove:**

```sh
claude plugin uninstall intentforge@intentforge
claude plugin marketplace remove intentforge
```

These commands use the default user installation scope; use the corresponding scope if you chose a different one. Native marketplace instructions follow the [Claude Code marketplace documentation](https://code.claude.com/docs/en/plugins/create-marketplace) and [plugin management documentation](https://code.claude.com/docs/en/plugins/install).

For a session-only local trial without persistent marketplace registration, start Claude Code with `claude --plugin-dir /absolute/path/to/intentforge/plugin`.

### Codex

The repository root includes a local marketplace that distributes only the clean plugin/ directory. From the checkout, use `codex plugin marketplace add .`, then run `codex plugin add intentforge@intentforge-local` and inspect `codex plugin list`. In the desktop plugin directory select that local source and install if available. These actions change host configuration or cache, so perform them only with your approval. Use the skill picker or explicitly mention the installed develop or review skill with `$`. Host surfaces and versions differ in marketplace availability. Remove the plugin and marketplace through the host's plugin commands when no longer needed.

### Working with a project

Open the intended project in the host and invoke develop with the outcome and constraints. Collaborative is the default. Adaptive delegation requires agreed boundaries. Invoke review with the change and intended behavior. Both skills load their required references from the installed plugin location.

For optional project practices, explicitly authorize a named Markdown file in the project and describe its scope. The skill will read it only with authorization. Practices can override defaults within that scope. Permissions, evidence integrity and governance remain binding.

Keep recovery notes in existing project artifacts when permitted. Start a fresh session by invoking develop and asking it to resume from those artifacts. If persistence is prohibited, recovery may require a new briefing. Host access, telemetry and memory settings are controlled by the host and organization. Skill instructions cannot enforce isolation. Do not place client data in the plugin. Uninstalling the plugin does not remove project artifacts.

### Evidence and limits

See [technical contracts](docs/technical-contracts.md), [synthetic baseline](docs/qualification-baseline.md) and [qualification results](docs/qualification-results.md). Installation and behavioral qualification depend on the host. Human acceptance requires trying the result.

## Contributing and license

See [CONTRIBUTING.md](CONTRIBUTING.md), [CHANGELOG.md](CHANGELOG.md) and [SECURITY.md](SECURITY.md). The [product intent](docs/product-intent.md) and [engineering contract](docs/engineering-contract.md) describe the design.

Copyright 2026 Nishad Nerurkar. Licensed under the [Apache License, Version 2.0](LICENSE).

# Intent Forge
From human intent to qualified software

## Use

IntentForge contains two explicitly invoked skills and a shared, read-only methodology. It adds no runtime, packages, services, hooks or external tools. Your project keeps its own engineering tools and conventions.

### Claude Code

For a local trial, start Claude Code with `claude --plugin-dir /absolute/path/to/intentforge/plugin`. Invoke `/intentforge:develop` or `/intentforge:review` and describe the task. The directory is loaded for that session. For persistent installation, use Claude Code's plugin marketplace workflow with a marketplace you administer. Remove the plugin through the host's plugin manager when finished.

### Codex

The repository root includes a local marketplace that distributes only the clean plugin/ directory. From the checkout, use `codex plugin marketplace add .`, then run `codex plugin add intentforge@intentforge-local` and inspect `codex plugin list`. In the desktop plugin directory select that local source and install if available. These actions change host configuration or cache, so perform them only with your approval. Use the skill picker or explicitly mention the installed develop or review skill with `$`. Host surfaces and versions differ in marketplace availability. Remove the plugin and marketplace through the host's plugin commands when no longer needed.

### Working with a project

Open the intended project in the host and invoke develop with the outcome and constraints. Collaborative is the default. Adaptive delegation requires agreed boundaries. Invoke review with the change and intended behavior. Both skills load their required references from the installed plugin location.

For optional project practices, explicitly authorize a named Markdown file in the project and describe its scope. The skill will read it only with authorization. Practices can override defaults within that scope. Permissions, evidence integrity and governance remain binding.

Keep recovery notes in existing project artifacts when permitted. Start a fresh session by invoking develop and asking it to resume from those artifacts. If persistence is prohibited, recovery may require a new briefing. Host access, telemetry and memory settings are controlled by the host and organization. Skill instructions cannot enforce isolation. Do not place client data in the plugin. Uninstalling the plugin does not remove project artifacts.

### Evidence and limits

See [technical contracts](docs/technical-contracts.md), [synthetic baseline](docs/qualification-baseline.md) and [qualification results](docs/qualification-results.md). Installation and behavioral qualification depend on the host. Human acceptance requires trying the result.

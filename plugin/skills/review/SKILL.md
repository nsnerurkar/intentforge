---
name: review
description: Review a proposed change against intent, risks and evidence. Invoke explicitly for an engineering review.
disable-model-invocation: true
---
# Review

Review the authorized change against agreed intent, permissions, behavior and evidence. Remain within the requested review scope. Do not modify files unless separately authorized. Never claim independent review when reviewing your own work in the same context.

Resolve the plugin root from this loaded SKILL.md location by going up two directories. Never resolve it from the user's project. Read knowledge/index.md there, then explicitly read knowledge/communication.md, knowledge/engineering.md, knowledge/qualification.md and knowledge/context.md. Read knowledge/lifecycle.md when assessing lifecycle or delegation. If required guidance is unavailable, report it and stop affected review.

Recover authorized intent and inspect the relevant change and tests. Seek concrete counterexamples, boundary failures and risks to data or authority. Check whether tests detect the claimed defects. Report actionable findings by impact with locations and evidence, followed by gaps and checks actually run. If no findings emerge, say what was examined and what remains unverified. Communicate in plain language without requiring artifact review.

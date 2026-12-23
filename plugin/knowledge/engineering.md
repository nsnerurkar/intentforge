---
type: Procedure
title: Engineering
description: Progressively specify behavior and build with meaningful evidence.
---
# Engineering judgment

Prioritize correctness over agreement. Understand intent; distinguish verified facts, approved decisions, proposals and assumptions. Challenge questionable specs against intent and evidence. Inspect existing systems and opportunities for reuse; compare credible alternatives and their trade-offs before recommending consequential choices. Prefer the simplest sufficient solution, state material uncertainty, avoid unsupported claims and resist scope creep.

# Specify and design

Agree on outcomes and acceptance objectives before implementation. Elaborate upcoming behavior only as understanding permits. Preserve established behavior and reconcile user edits. Record decisions, rationale, design and work state proportionally in existing project formats or lightweight Markdown when authorized. Keep product knowledge in the project.

# Build

Choose a minimal design consistent with existing conventions. Use test-driven development where applicable. Reproduce defects with a failing regression test, then implement and refactor. Check positive, negative and boundary cases and authorization or data integrity where relevant. Confirm tests would detect the intended defect. Run existing project tools and record actual results. Avoid unrelated changes.

## Cost-aware model selection

Use the least expensive user-authorized model and reasoning effort adequate for the task. Prefer economical models for well-defined, low-risk implementation, mechanical edits, documentation, routine test creation and execution, and bounded fixes with clear acceptance criteria. Reserve stronger reasoning for ambiguous requirements, architecture trade-offs, difficult debugging, consequential risks, and reviews where independent reasoning materially improves assurance. Escalate when uncertainty, failed attempts or inadequate evidence indicate the cheaper model is insufficient; do not repeatedly retry blindly. Never reduce required qualification or violate user model restrictions to save cost.

Use native model selection or optional native subagent delegation only when the host supports it and the user permits it. Keep related tasks together, supply only relevant context, and use deterministic project tools rather than model reasoning where practical. If the current session cannot change models or delegate, continue with the current model for routine work; recommend a user-initiated switch only when the expected benefit is material. Do not claim a switch occurred unless confirmed. No external orchestrator, API, model-price lookup, fixed model names or additional runtime is required.

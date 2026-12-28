# AI-assisted development

`AGENTS.md` is the shared repository guide for Codex and other coding agents. Skills live at `.agents/skills/<skill-name>/SKILL.md`; their YAML `name` and `description` help Codex select matching workflows. Contributors may invoke a Skill explicitly when supported by their Codex interface.

Keep Skills focused on recurring payment-service workflows and avoid repeating repository-wide rules. Validate frontmatter when the Agent Skills validator is available. Update guidance when payment states, Stripe/Feign/Kafka contracts, schema, or tests change. Treat configured dependencies as integration points, not evidence that external systems are reachable.

Give Codex clear acceptance criteria and constraints, ask it to inspect boundary behavior before implementation, and review the complete diff and actual verification results. Commit, push, merge, and deploy only with explicit authorization.

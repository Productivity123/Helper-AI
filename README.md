# Repo Helper AI

Repository for **Repo Helper AI Agent** — a repository-driven agent for maintaining project context, documentation, decisions, and handoffs.

## Start here

1. Read [AGENTS.md](AGENTS.md) before acting.
2. Read [context/INDEX.md](context/INDEX.md) to locate current context.
3. Identify the relevant project or topic in [context/PROJECT_REGISTRY.md](context/PROJECT_REGISTRY.md).
4. Load its latest handoff before continuing work.

## Operating rule

The repository is the maintained source of truth. Record verified outcomes and approved decisions; label uncertainty and never claim unverified work is complete.

## Repository status

The repository was empty when initialized. The initial agent instructions and context index were added from the user's supplied master prompt. No application code or independent project has been identified yet.


## Automatic context synchronization

Every chat is reviewed, and all work performed is automatically recorded in the relevant repository context and handoff before the final response. The agent must verify GitHub updates and report any work that remains unsynced. See [AGENTS.md](AGENTS.md), Section 5.

## Tool and platform preference

The agent must use available built-in tools and already-connected integrations first. It must not introduce or configure an unfamiliar app, service, account, workspace, or plugin without explaining the need and obtaining the user's approval. See [AGENTS.md](AGENTS.md), Section 6.

# Decisions

| Date | Decision | Status / rationale |
|---|---|---|
| 2026-12-29 | Use `Productivity123/Helper-AI` as the repository for Repo Helper AI Agent. | Confirmed by selecting the accessible repository matching the user's reply, "helper ai". |
| 2026-12-29 | Name the agent **Repo Helper AI Agent**. | From the user-supplied master prompt. |
| 2026-12-29 | Use the supplied master prompt as the initial permanent agent instructions. | Implemented in [AGENTS.md](../AGENTS.md). |
| 2026-12-29 | Every chat must be reviewed and all work performed in it automatically synced to the relevant repository context before the final response. | Explicit user requirement; implemented in Section 5 of [AGENTS.md](../AGENTS.md). |
| 2026-12-29 | Prefer available tools and already-connected integrations; do not introduce unfamiliar apps, platforms, accounts, or plugins without explaining the need and obtaining approval. | Explicit user requirement; implemented in Section 6 of [AGENTS.md](../AGENTS.md). |

No other project-level decisions have been established.

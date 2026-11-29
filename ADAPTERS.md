# Native adapters

Provider-independent profile content must fit the destination's actual capabilities, permissions and context limits. These conventions were checked on 10-18-2026; this is not proof of installation.

| Destination | Entry | Apply | Limit |
|---|---|---|---|
| Chat or other AI | PROMPT.md / START_HERE.md | Read or paste the content | Persistence requires that platform's supported mechanism |
| Codex / compatible agents | AGENTS.md | Read this checkout; merge the agent export into the supported broader scope if requested | Unrelated checkouts do not inherit it automatically |
| Claude Code | CLAUDE.md | Local AI/PROFILE imports; load relevant modules | Preserve existing global/project instructions |
| Gemini CLI | GEMINI.md | Local context imports; load relevant modules | A pointer does not synchronize files |
| Muse / file-based agent | adapters/MUSE.md | Map content to actual live files | Preserve identity, jobs and alert history |

Criteria: instruction loading, persistence scope, access and honest limits.

For an existing workspace inspect and version its files before merging. Use exports/agent-instructions.md for a self-contained import, or exports/custom-instructions.txt for limited space. No adapter here writes home-directory settings, connects accounts, deploys services or creates jobs by itself.

Sources: OpenAI — 10-18-2026 — https://learn.chatgpt.com/docs/agent-configuration/agents-md.
Sources: Anthropic — 10-18-2026 — https://code.claude.com/docs/en/memory.
Sources: Google Gemini CLI — 10-18-2026 — https://google-gemini.github.io/gemini-cli/docs/cli/gemini-md.html.

Muse mapping comes from the saved supplied workspace exports, not an assumed universal API.

## Read-only bootstrap compatibility matrix — 11-29-2026

This records observed access in the current Codex desktop work session, not provider certification. The exact app/build/model version is not exposed. Only public repository files were inspected for this check; no private conversation, account state, credential or native setting was collected. `NOT TESTED` means no result is claimed.

Raw URL source revision: repository `main` at `62ef2d1bde9a773f9cfcc4ded2b005395ad0d0cf`, read on 11-29-2026.

| Destination | Version and public URL access | Observed result |
|---|---|---|
| Codex desktop / local workspace agent (this session) | App/build not exposed. Public URL reader available. | Read-only raw URL open reached `START_HERE.md` and reported 1,200 source lines, but returned an excerpt; complete model-visible content and profile adoption were not verified. Local checkout access is available, but a clean-session full import was not run. |
| ChatGPT web/app, separate from this Codex session | NOT TESTED; no independent app session or version evidence. | Public URL reading, truncation recovery, adoption and persistence: NOT TESTED. |
| Claude chat and Claude Code | NOT TESTED; no accessible independent session. | URL/local/paste behavior, adoption and persistence: NOT TESTED. |
| Gemini chat and Gemini CLI | NOT TESTED; no accessible independent session. | URL/local/paste behavior, adoption and persistence: NOT TESTED. |

| Delivery method in the current Codex session | Access and coverage observed on 11-29-2026 | Positive/negative adoption and later-chat persistence |
|---|---|---|
| Public raw URL | Reachable through the web reader; the returned result was an excerpt, so full content in model context is unverified. | NOT TESTED |
| Local checkout/file read | The repository checkout is available; a complete clean-session profile import was not attempted. | NOT TESTED |
| Compact paste | `exports/custom-instructions.txt` plus selected `context/` modules is the documented limited path; no destination paste was performed. | NOT TESTED |
| Full paste | `START_HERE.md` is the documented complete artifact; no destination paste was performed. | NOT TESTED |
| Link-only prompt with browsing unavailable | No browsing-disabled destination was available in this session. | NOT TESTED |

To reproduce, use a fresh read-only session; record date, app/provider version, URL access, exact file/revision, and whether the first and last sections arrived. Check one harmless positive and one conflicting negative constraint, then separately check later-chat persistence only where the platform exposes a real supported mechanism. Keep public evidence to synthetic test inputs and outcome labels; do not publish profile text, conversations, account state or credentials. For canonical-profile-specific checks, keep prompts and responses private. Use the offline steps above if links cannot be opened; the compact export is intentionally partial, and copied files do not sync. Follow `START_HERE.md` for correction, scope, conflict, unknown and provenance ordering. Missing or truncated context must be reported, never reconstructed by guessing.

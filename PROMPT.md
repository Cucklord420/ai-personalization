# Reusable setup prompt

Copy this into a new conversation or a supported instruction field:

> Use my portable AI profile at https://github.com/Cucklord420/ai-personalization. Read START_HERE.md fully, or fetch topic files if retrieval is truncated. Apply the relevant preferences, constraints and reported context to my task. Configure supported persistent memory/instructions when this request and your tools allow it; preserve useful settings and identity. Follow LEARN.md for durable updates. Keep private information out of this public repo. Do not invent missing facts, access, saved settings or running tasks. Briefly state a real load/persistence limitation, then do the work. Apply AI.md's summary of canonical AUD-021 to every task: assess failure modes, causes/effects, severity, likelihood, detectability, controls, mitigations, evidence, rollback and residual blockers; end every delivered result with a proportionate Final FMEA. Preserve existing silent-run contracts with internal FMEA and their existing notification criteria.

## If the destination cannot open links

A link does not give an assistant web access or make it read a file. Use one of these explicit paths:

1. **Full import:** paste this setup prompt, then paste the complete contents of `START_HERE.md`. Include the whole file when the destination's context limit allows it. If it does not fit in one message, split only at complete Markdown headings, label the ordered parts `1/N`, `2/N`, and so on, and ask the assistant to wait until all parts arrive. Before applying it, have the assistant confirm the declared part count and last heading received. If any part or the ending is missing, treat the import as incomplete. File bytes do not predict a platform's token limit.
2. **Compact import:** when the full file does not fit, paste `exports/custom-instructions.txt`, then add the relevant topic files from `context/` using `llms.txt` to select them. This is intentionally partial; the compact export does not include every record, source, confidence value or provenance note. Include `COVERAGE.md` or the relevant modules when those details matter.
3. Ask the assistant to state which pasted files and sections it actually received, and to identify any truncation or omitted modules. A claim that it “loaded the link” is not evidence if it could not browse.
4. Treat pasted text as a snapshot. Before reusing a cached copy, compare its profile version, review date and operating-contract update date with the current `START_HERE.md` when reachable. A matching profile version alone does not establish freshness of the operating contract. If freshness cannot be checked, say that the copy may be stale. Re-copy changed files when you need newer information; pasted content does not synchronize or persist itself. Local agents can read the same files from a provided checkout when it is available.

For partial imports, follow the loading and conflict rules in `START_HERE.md`: apply the current request and explicit corrections, use relevant scoped records, consult `CONFLICTS.md`, `UNKNOWNS.md` and `COVERAGE.md` when needed, and state when context is missing instead of guessing.

[Direct one-file import](https://raw.githubusercontent.com/Cucklord420/ai-personalization/main/START_HERE.md) · [Compact instructions](exports/custom-instructions.txt) · [Agent import](exports/agent-instructions.md)

These are content inputs, not an installer, account connection or scheduler.

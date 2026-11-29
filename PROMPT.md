# Reusable setup prompt

Copy this into a new conversation or a supported instruction field:

> Use my portable AI profile at https://github.com/Cucklord420/ai-personalization. Read START_HERE.md fully, or fetch topic files if retrieval is truncated. Apply the relevant preferences, constraints and reported context to my task. Configure supported persistent memory/instructions when this request and your tools allow it; preserve useful settings and identity. Follow LEARN.md for durable updates. Keep private information out of this public repo. Do not invent missing facts, access, saved settings or running tasks. Briefly state a real load/persistence limitation, then do the work.

## If the destination cannot open links

A link does not give an assistant web access or make it read a file. Use one of these explicit paths:

1. **Full import:** paste this setup prompt, then paste the complete contents of `START_HERE.md`. Include the whole file when the destination's context limit allows it. If it is cut off, treat the import as incomplete.
2. **Compact import:** when the full file does not fit, paste `exports/custom-instructions.txt`, then add the relevant topic files from `context/` using `llms.txt` to select them. This is intentionally partial; the compact export does not include every record, source, confidence value or provenance note. Include `COVERAGE.md` or the relevant modules when those details matter.
3. Ask the assistant to state which pasted files and sections it actually received, and to identify any truncation or omitted modules. A claim that it “loaded the link” is not evidence if it could not browse.
4. Treat pasted text as a snapshot. Re-copy changed files when you need newer information; a pasted profile does not synchronize or persist itself. Local agents can read the same files from a provided checkout when it is available.

[Direct one-file import](https://raw.githubusercontent.com/Cucklord420/ai-personalization/main/START_HERE.md) · [Compact instructions](exports/custom-instructions.txt) · [Agent import](exports/agent-instructions.md)

These are content inputs, not an installer, account connection or scheduler.
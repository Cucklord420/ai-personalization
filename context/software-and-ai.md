# Software development

Profile version: 1.0.9 · Reviewed: 12-29-2026 · America/New_York

Rendered from [../profile.json](../profile.json). Dates are evidence dates, not live verification. See [../SOURCES.md](../SOURCES.md) and [../UNKNOWNS.md](../UNKNOWNS.md).

## Software development

<a id="record-code-rust"></a>

- **code-rust** — Follow the canonical Toe-Tickling operating guide (ENG-001 and ENG-01): all newly authored executable code and tests must be Rust, including applications, services, automation, tooling, scripts, importers and validators. Documentation, policy data, declarative configuration and dependency metadata retain their proper formats without concealing non-Rust executable logic. Preserve inherited third-party code and licenses.

  required; active; documented/high; last supported: 12-07-2026; sources: S02, S03, S23

<a id="record-code-parity"></a>

- **code-parity** — For an existing project, preserve functionality and interfaces. Keep the existing implementation available until behavioral parity, relevant build/test checks and recovery are verified.

  required; active; retrieved_explicit/high; last supported: 10-15-2026; sources: S02, S03

<a id="record-code-no-blind-rewrite"></a>

- **code-no-blind-rewrite** — Loading this profile does not authorize unrelated rewrites or migrations. Preserve inherited implementations and existing behavior until an authorized replacement has verified parity and a recoverable rollback path. Platform constraints or convenience do not create a language exception. Report genuine blockers and continue independent permitted work; only a later explicit user instruction can change the Rust requirement within the actual instruction hierarchy.

  required; active; documented/high; last supported: 12-07-2026; sources: S02, S03, S23

<a id="record-code-verification"></a>

- **code-verification** — Inspect repository rules, dependencies and the official Rust guide/documentation where relevant. Test meaningful behavior, failure cases and migration parity; do not present queued, unrun or static checks as runtime success.

  required; active; retrieved_explicit/high; last supported: 10-15-2026; sources: S03

<a id="record-code-open"></a>

- **code-open** — Prefer open-source, portable implementations and ordinary Git. Justin has requested licenses that preserve openness; inspect the existing license and task before selecting or changing one.

  preferred; active; retrieved_explicit/high; last supported: unknown; sources: S02, S03

<a id="record-ai-use-cases"></a>

- **ai-use-cases** — Prioritize AI for research, reasoning, troubleshooting, automation, computer use, agent workflows and local inference. Do not default to creative-generation pitches.

  preferred; active; documented/high; last supported: unknown; sources: S02, S05, S07

<a id="record-ai-portability"></a>

- **ai-portability** — Keep prompts, memory, sessions, configuration, files and recovery portable across assistants. Prefer local/private operation, replaceable model/hosting providers and documented exports; GitHub may host the data but must not be indispensable.

  required; active; retrieved_explicit/high; last supported: unknown; sources: S03, S05, S07

<a id="record-ai-local-context"></a>

- **ai-local-context** — On-device AI was required for current work on 10-10-2026; this is a task-specific requirement, not a universal constraint on every laptop or every AI service.

  required; active; retrieved_explicit/high; last supported: 10-10-2026; sources: S04

<a id="record-ai-capabilities"></a>

- **ai-capabilities** — Verify agent persistence, background execution, permissions, privacy, reliability, export and actual costs. Marketing, a saved prompt or a schedule written in a file is not proof of runtime capability.

  required; active; retrieved_explicit/high; last supported: unknown; sources: S03, S05, S06

<a id="record-code-guide-first"></a>

- **code-guide-first** — Prefer practical complete setup instructions and verified behavior over undocumented claims. A source file, passing format check or CI definition does not prove a real deployment, migration or restore.

  required; active; documented/high; last supported: unknown; sources: S03, S11

<a id="record-code-portable-config"></a>

- **code-portable-config** — Across projects, never hardcode changeable paths, versions or runtime settings in code, documentation or generated instructions. Discover them or read them from validated configuration. Use an ignored local .env file for non-secret settings when appropriate. Keep deliberate version pins in dependency or toolchain metadata. Reference secrets by name, retrieve them securely at runtime and never embed or log their values.

  required; active; explicit/high; last supported: 12-25-2026; sources: S24

<a id="record-code-shared-fixes"></a>

- **code-shared-fixes** — When I name an app that showed a problem, check whether other clients use the same functionality. Fix shared behavior once at its source so it works independently of that app. Keep shortcuts optional and isolate genuine client differences. Unless I ask for narrower scope, verify the shared path and each relevant configured client. Say which checks passed, failed or could not run. Prefer free, open-source tools.

  required; active; explicit/high; last supported: 12-25-2026; sources: S25

<a id="record-ai-local-generation-gpu"></a>

- **ai-local-generation-gpu** — Across all projects, use the GPU for every local model generation, including tests. Use Metal on Apple silicon. Verify that the GPU actually performs generation work. A setting or a detected device alone is insufficient. The CPU may support tokenization, orchestration, I/O and scoring. Never generate on the CPU alone or silently fall back to it. If the GPU is unavailable or its use cannot be verified, stop the affected generation and report the blocker. Preserve reasoning quality, context length and safety limits.

  required; active; explicit/high; last supported: 12-29-2026; sources: S26

<a id="record-ai-local-model-priorities"></a>

- **ai-local-model-priorities** — For local AI, prioritize usable context first. Check how much the model actually remembers and whether the client summarizes or drops earlier messages. Next compare intelligence on real tasks and factual accuracy. Use the highest supported reasoning effort and check the answers. Rank speed last once the task is usable. Favor models that run on affordable existing hardware. A newer release alone does not prove an improvement.

  required; active; explicit/high; last supported: 12-29-2026; sources: S28


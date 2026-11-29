# Recall relevant decisions

Use this route when the task depends on previous decisions or when the user asks what was decided.

## Establish scope

1. Read `<repository>/AGENTS.md`.
2. Identify the project that owns the work and read its `README.md` and `state.md`. If scope remains ambiguous, inspect the project list before asking. A configured default does not establish scope.
3. Reuse adequate evidence already in the current conversation (L1). For a known ID, the original wording or rationale, a conflict, a correction/revocation/replacement, or high-impact verification, go directly to the source (L3) with exact `get`. Use the index or `list` first if the ID must be located.

## Default: browse the index, then read originals

On an L1 miss, browse the project's decision summaries before narrowing to a few records. Let the Agent judge relevance, including related concepts, different wording, and potentially conflicting decisions. Literal keyword matches are not a complete map of the project.

1. When the unified CLI is installed, run `status --project <project>` to inspect validation, pending recovery and whether the index is current. If recovery is pending, report it before relying on affected records. Recall does not run recovery; use the operations route only when that work is authorized. Review warnings; `ready` alone does not establish relevance or data quality.
2. If `projects/<project>/decisions-index.md` is current and can be reviewed within the host's Context budget, read it. It lists valid decisions with a title and short summary. Use it as navigation, not as the authority for scope, rationale or history. It does not contain superseded/revoked records or guarantee semantic coverage.
3. Open the relevant full records with `get --project <project> --id <id>`. Read their conclusion, scope, exclusions, overturn conditions and history before adopting them as constraints. Follow predecessor/successor links when the task needs history; do not open every old record merely for completeness.

If the index is missing, stale, or too large to review, use `list --project <project>` and then `get`. Follow all needed pages with the same filters and returned snapshot. These commands read current files even when the generated index is stale. Do not automatically run `reindex` or edit files as part of recall.

Reuse an already reviewed index while it still applies to the task and source. If files may have changed, recheck source/index status. For concurrent lookups, use `list`'s snapshot across pages and compare subsequent `get` snapshots/revisions with the evidence already read; restart navigation if the relevant source changed. Status followed by reading a Markdown file is not an atomic snapshot guarantee.

## Optional: a focused thread brief

Use L2 when a bounded, focus-specific candidate set helps the task, for example when the index is too large to review, the thread repeatedly needs the same narrow topic, or the user explicitly requests a brief. It is not a required step before reading the index or originals.

Choose a few literal terms from the task, including meaningful alternative names or Chinese phrases. If the host provides a stable thread ID, use it; otherwise keep one opaque identifier for this thread's lifetime.

- **Build:** `brief --project <project> --thread <thread> --focus <term>`. Repeat `--focus` for alternatives. Use the same repository on every call. Keep the full result in this thread's context, not in a shared or durable cache.
- **Check before reuse:** pass the entire prior result on stdin to `brief-check --project <project> --thread <thread>`. Only `fresh` with `next_action: use_brief` permits ordinary reuse, after reviewing warnings and confirming the candidates cover the task.
- **Rebuild:** discard stale briefs. A change of repository, project, thread, focus or limit requires a new brief, not relabeling the old one. A refusal or unrecognized response never authorizes reuse. For pending writes, follow [recovery](operations.md).

If candidates are absent, insufficient, result-limited or incomplete, return to index/list navigation and exact `get`. An empty brief does not prove that no relevant decision exists. When decision, scope, exclusion or overturn excerpts are truncated, read the missing source text with `get` before adopting the record as a constraint. `fresh + read_source` still requires that read.

## Judge applicability and report limits

- A `valid` decision is current only within its recorded scope and exclusions. Date alone does not resolve conflicting valid records. Superseded and revoked records explain history.
- Inspect warnings and `complete/errors` on CLI responses. Empty or incomplete navigation is not proof that the project has no decisions. Report missing evidence without inventing a conclusion.
- Neither an index summary nor a brief establishes semantic coverage. Even `complete:true` or a successful freshness check cannot replace judging whether other project decisions affect the answer.
- A current user correction or explicit replacement goes through the [record route](record.md). A successful write invalidates the affected project's previously loaded navigation and briefs.

Read only the needed section of [access.md](access.md) for exact command syntax, fields or diagnostics. Ordinary recall does not need the write/recovery contract loaded in full.

## Older repositories

If the unified CLI is absent, use the installed indexer's read-only `--check` when available before browsing the index, then read relevant original Markdown files under the installed Protocol. If the index cannot be verified, disclose that limitation and inspect the relevant originals rather than treating its omissions as definitive. Never regenerate it silently. Missing brief commands do not block ordinary index-first recall; report the older reader's validation and recovery limitations.

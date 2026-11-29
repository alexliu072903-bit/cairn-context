# Connect an Agent to Cairn

Copy this into an Agent that can read local files and run Python:

> Please connect Cairn Context using the official repository's `docs/connect.md`:
> https://github.com/alexliu072903-bit/cairn-context
> First check whether Cairn is already configured. Reuse my repository and
> customized Skill; do not reinstall over them. If this is a first installation,
> ask only for my identity, project and private repository location if they are
> not already specified. Verify that the project index and a real decision can
> be read, report the available capabilities, and check how future tasks will
> discover the Skill. Show a project-scoped host entry if one is missing; edit
> host instructions only when authorized. Then return to my original task.
> Keep Cairn's confirmed-decision rules. Do not install Basic Memory or enable
> Git synchronization as part of connecting.

## Agent procedure

1. Read the existing configuration using `CAIRN_CONFIG`, then
   `CAIRN_CONFIG_ROOT/config.json`, then `~/.cairn/config.json`. Do not infer a
   repository or identity from unrelated context.
2. From a trusted source checkout, run `python3 install.py status --json`.
   Inspect `state`, `validation`, `stale_indexes`, `upgrade_available` and the
   host's installed Skill. `ready` alone is not successful validation.
3. If already installed, preserve decisions, configuration and customized
   Protocol/Skill. Preview `python3 install.py upgrade --dry-run --json`.
   An authorized upgrade without host flags updates managed scripts only;
   no host flags means no replacement of a customized Skill. Add the unified
   access workflow to that customized Skill only when authorized, preserving
   its stronger decision rules. The current source contains the reference at
   `references/access.md`.
4. For a new installation, obtain the identity, applicable project and private
   repository path, then use the README's installer command for the requested
   host. This is local setup, not a hosted connection; a prompt does not bypass
   the host's filesystem or execution permissions.
5. Run the installed `scripts/cairn.py status --project <id>` to inspect
   capabilities, validation and index status. For ordinary recall, browse the
   current project index and verify a relevant original with `get`. If the
   index is missing, stale, too large or insufficient, navigate with `list`
   and then `get`. Check warnings and complete all needed list pages with the
   returned snapshot. Report "connected, no decisions yet" only if `list` is
   empty and complete. Test `brief`/`brief-check` only when an L2 check is useful
   or requested; missing brief commands do not block index-first recall.
   Do not regenerate indexes or perform test writes into personal data.
6. Check the host instructions that actually apply to the user's work. An
   installed Skill or a successful explicit invocation does not establish that
   later tasks will select it. If an entry is missing, offer the scoped routing
   fragment below. Apply it only when the user has authorized changing those
   host instructions; preserve unrelated content and existing stronger rules.
   Check project `README.md` and `state.md` for expired pilot limits or stale
   capability claims. Report discrepancies; update them only within authorized
   scope, without rewriting decision history.
7. Report the actual project, read result, warnings and supported commands.
   Describe writes as available through the writer, **not runtime-verified**
   unless an authorized real write was performed. Report host routing separately
   from installation/read checks and identify any fresh-session checks not yet
   performed. Label disposable-fixture write checks separately from writes to
   the user's configured repository. Return to the original task.

## Optional host entry for recurring use

Use the host's supported instruction file that is loaded for the intended
tasks. A project entry suits repository work; a personal entry scoped to the
project can also cover planning outside that checkout. An `AGENTS.md` inside
the private Cairn repository alone is insufficient when work happens elsewhere.
Honor host-specific configuration locations and the user's chosen scope.

Adapt `<project>` to the intended project, then keep only a short route:

```text
For <project> work, use the cairn-context Skill before choosing a direction
when the task depends on prior decisions, asks what was decided, may replace
an existing decision, or needs high-impact verification. Reuse sufficient
evidence already in current Context. Before handing off, check whether the
user explicitly confirmed a
durable project decision, replacement, revocation, or correction; if so, use
the Skill's record route. Ordinary implementation and temporary experiments
without decision implications, and unrelated work, do not require Cairn.
Follow the Skill for configuration, recall, writes, and recovery.
```

This is an instruction to the Agent, not an automatic hook or a guarantee of
selection. Keep the CLI contract and decision rules in the Skill rather than
copying them into each host entry. The installer does not modify host entry
files. Existing-installation upgrades also preserve project instructions,
`README.md`, `state.md`, and Protocol text; updating managed scripts or the
installed Skill does not repair those files.

## Verify selection in a fresh session

Use the actual host entry and intended project scope. A forced `$cairn-context`
invocation tests availability, not automatic selection. Check these scenarios:

- **Recall:** ask about a known project decision without naming the Skill.
  Check that the Agent uses adequate L1 evidence, or retrieves the relevant
  record when that evidence is missing. Verify the record's scope and status;
  an empty brief alone cannot answer whether the decision exists.
- **Capture:** in a disposable repository with synthetic decisions and isolated
  configuration, explicitly confirm a durable project choice and check the
  writer result and read-back. Never seed personal data with a test decision.
  A temporary trial or an Agent recommendation must not be recorded.
- **No trigger:** request an ordinary local edit with no decision implications.
  Check that it completes without unnecessary Cairn reads, writes, or a demand
  to turn the task into a decision.

Inspect the Agent's actions and resulting records, not just its claim that
Cairn was used. CLI smoke tests and instruction review do not establish that
these fresh-session scenarios passed. Sufficient L1 evidence and direct L3
reads for known IDs are valid paths; every task need not traverse all three
layers. An unchanged decision repository or a running Git sync job alone says
nothing about whether earlier decisions were read or used.

For ordinary recall, reuse adequate current Context (L1); otherwise browse the
current project index and read relevant L3 originals. Use `list`/`get` when
the index cannot support the lookup. A focused thread brief (L2) is optional,
not a prerequisite for recall. L3 is authoritative; known IDs and high-impact
or lifecycle checks go straight there. See
[the recall route](../references/recall.md) for applicability and fallback, and
[the unified access contract](../references/access.md)
for the exact commands, writes and recovery. No MCP server is shipped in this iteration; Skill and CLI
use the same implementation. Remote-only Agents need access to the configured
repository/runtime; copying a prompt alone does not provide that access.

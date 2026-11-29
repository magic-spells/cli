---
name: 'Run an operation from the command line: argv → operation → render → exit'
status: planned
triggers:
  - kind: manual
connections:
  - COMPONENT-SHELL
  - COMPONENT-OPERATION-REGISTRY
  - COMPONENT-RENDER
  - DATATYPE-OPERATION
  - DATATYPE-ERROR-ENVELOPE
  - DECISION-OPERATIONS-ARE-THE-CONTRACT
  - DECISION-OPERATION-CONTRACT
  - ROLE-DEVELOPER
notes:
  - kind: decision
    text: >-
      2026-11-29, PR #14 (merge cbf9b57) on release/0.3.2, unreleased (npm still has 0.3.1; ships
      with the next version): in step 3, the literal `null` becomes JSON null for any field whose
      zod schema is nullable (`--owner null`, `--due-date null`). It lives in the one place the kit
      coerces argv values (next to strings to numbers), so it holds for every operation of every
      product; zod still has the final word. Rejected: an empty value, or a `--no-<field>` flag.
      Why: the operation summaries and MCP already say "null", so one word serves both front-ends.
    sha: cbf9b57
  - kind: decision
    text: >-
      2026-11-29, PR #14 (merge cbf9b57) on release/0.3.2, unreleased: in step 2, `-h` or `--help`
      anywhere after the product token (or `help` first) prints that product's help to stderr and
      runs nothing, before any flag or positional is read. Before, `magic pyramid task comment
      WEB-42 -h` posted a comment reading "-h". Rejected for now: per-command help; it stays an open
      question for Cory.
    sha: cbf9b57
---

# Run an operation

Generalises pyramid-cli's FLOW-CLI-INVOKE (pyramid-cli plan).

1. **shell**: parse global flags anywhere in argv; the first remaining token picks a top-level command or a product.
2. **shell**: load the product's registry (lazy; the Sites adapter may spawn its child here — [[FLOW-SITES-ADAPTER-BOOT]]); find the operation by `<noun> <verb>`. No match → usage, nearest names suggested, exit 2.
3. **kit argv**: map positionals and `--flags` to an input object from the zod shape (booleans are presence flags, arrays take repeats or comma lists); `op.input.safeParse`; failure → usage error naming the field, exit 2.
4. **kit**: destructive gate — `meta.destructive` needs `--yes` and `MAGIC_ALLOW_DESTRUCTIVE=1`, else `destructive_action_disabled`, exit 8, nothing changed.
5. **kit**: resolve the session: env key → store item for `--workspace` or the default workspace → `not_logged_in` (exit 3) unless `requiresSession` is false.
6. **product**: `op.run(input, ctx)`; on `auth_expired` the kit re-mints once ([[FLOW-PRODUCT-SESSION-MINT]]).
7. **render**: result to stdout (JSON or human); hints and pagination to stderr; errors as the envelope, exit by class.
8. **shell**: update notice (if due) and telemetry event (if on), after output, then exit.

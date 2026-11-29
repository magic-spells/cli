---
name: 'Error envelope: { error: { code, message, hint?, candidates?, product, details? } } and the code → exit class table'
status: built
connections:
  - DECISION-OPERATION-CONTRACT
  - COMPONENT-RENDER
  - COMPONENT-KIT
  - COMPONENT-MCP-AGGREGATOR
  - COMPONENT-SITES-ADAPTER
notes:
  - kind: deviation
    text: >-
      As built in packages/kit/src/errors.ts: `product` is a string; shell-raised errors (usage)
      carry "magic". A 404 whose envelope names none of the product's declared nouns is `not_found`
      with no details.kind. 400/422 put the rejected field in details.field as well as the hint.
      Product-specific rule breaches without a family code map to validation_failed with
      details.reason (Pyramid: status_not_in_stage, invalid_field_value, reply_depth_exceeded,
      task_archived), done in packages/pyramid/src/errors.ts. MCP isError results carry the full `{
      error: {...} }` envelope (pyramid-cli's toToolError returned the inner object).
    sha: abf9d7d
  - kind: state
    text: >-
      2026-10-31: shipped in magic-spells 0.1.0 (packages/kit/src/errors.ts, exitCodeFor); 0.2.0
      added `auth_cancelled` (exit 3) and the `account` product for Account failures.
  - kind: state
    text: >-
      PR #13, merged into release/0.3.2 on 2026-11-15, unreleased (0.3.1 still has both codes):
      Pyramid's details.reason values are `invalid_field_value` and `task_archived` only.
      `status_not_in_stage` and `reply_depth_exceeded` are gone: a status that is not in the named
      stage is `not_found` (exit 5, details.kind `status`), and a reply to a reply returns the
      server's 422 as `validation_failed` (exit 7). Supersedes the Pyramid list in the abf9d7d
      deviation note.
    sha: 4fdc7f6
  - kind: state
    text: >-
      2026-11-29, PR #14 (merge cbf9b57) on release/0.3.2, unreleased: when the CLI prints this
      envelope to stderr, any key-shaped token in it is masked (COMPONENT-RENDER, DOC-SECURITY). The
      envelope's shape and codes are unchanged; an `isError` result over MCP is not masked.
    sha: cbf9b57
---

From pyramid-cli's `McpError.toJSON()` (`src/errors.ts`) with the product added and the not-found and ambiguous families collapsed. Printed to stderr by the CLI under `--json` and returned as the text of an `isError` MCP result.

```ts
type MagicErrorCode =
  | 'usage'                         // exit 2
  | 'not_logged_in' | 'auth_invalid' | 'auth_expired'   // 3
  | 'permission_denied'             // 4
  | 'not_found'                     // 5   details.kind: 'project' | 'task' | 'page' | …
  | 'ambiguous_name'                // 6   candidates[]
  | 'validation_failed' | 'conflict' | 'diagnostics'    // 7
  | 'destructive_action_disabled'   // 8
  | 'rate_limited'                  // 9
  | 'network'                       // 10
  | 'product_unavailable'           // 11  engine missing, version mismatch, product down
  | 'unknown';                      // 1

interface ErrorEnvelope {
  error: {
    code: MagicErrorCode;
    message: string;              // for people; callers act on code, never parse this
    hint?: string;                // the next thing to do ("run magic login")
    candidates?: string[];        // ambiguous_name / not_found close matches
    product: 'magic' | 'pyramid' | 'sites' | 'app' | 'marketing';
    details?: Record<string, unknown>;   // field, kind, diagnostics[] for Sites theme checks
  };
}
```

HTTP mapping stays pyramid-cli's `mapHttpError`: 401 → `auth_invalid` (or `auth_expired`), 403 → `permission_denied`, 404 → `not_found`, 400/422 → `validation_failed` (with `details.field`), 409 → `conflict`, 429 → `rate_limited`, 5xx → `unknown`; network failures → `network`.

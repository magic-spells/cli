---
name: 'whoami and doctor: who am I in each product, and is everything working'
status: built
release: RELEASE-0-SCAFFOLD-AND-BASE
change: feature
connections:
  - COMPONENT-SHELL
  - COMPONENT-LOGIN
  - COMPONENT-KIT
  - DATATYPE-PRODUCT-SESSION
  - DOC-COMMAND-TREE
notes:
  - kind: state
    text: >-
      Built (a337923, packages/cli/src/commands/{login,whoami,doctor}.ts). `magic login
      --product-key [<product>]`: key from a hidden TTY prompt or piped stdin (secret.ts), never
      argv — a positional containing `_` is refused without echo; product named or detected by key
      prefix; stored via the kit's saveProductKey as `<product>:manual`; prints `{ product, key
      (masked), stored_in: keychain|file }`, plus a stderr note when MAGIC_<PRODUCT>_KEY shadows it.
      `magic login` alone is a usage error pointing at --product-key (Account login is R1). `magic
      logout [--product p]` forgets the known `<product>:manual` items (never `security
      dump-keychain`), prints `{ removed: [...] }`. `magic whoami [--json]` → `{ account: null,
      products: { <id>: { source: env|keychain|file|none, key, identity, error? } } }`; identity is
      the product's `<id>.whoami` operation; exit = class of the first product error, 3 when no
      product has a key. `magic doctor [--json]` → `{ ok, checks }`: cli version, node >=24,
      credential store (file = warn, not fail; silent when MAGIC_CREDENTIALS_FILE=1), then per
      product `<id> api` (HEAD to the API URL, any HTTP answer passes), `<id> key`, and the
      product's doctor checks via runDoctorChecks(…, id) so every result carries `product`; exit =
      class of the first failure. Kit additions: CredentialStore.locate (which backend holds an
      item), contextFor. `magic pyramid login` kept as is (browser mint), not folded. Gates:
      cli/tests/commands.test.ts against a fake API (15 tests) incl. both acceptance rows.
      Deviations: doctor has no install-method or latest-version check (COMPONENT-UPGRADE is later);
      --workspace on top-level commands is a usage error.
    sha: '2952966'
  - kind: state
    text: >-
      R1 on feat/r1-login (fce00fd). whoami --json is now `{ account: { user, grant_id, expires_at,
      idle_expires_at, account_url } | null, products: { <id>: { source: env|account|manual|none,
      stored_in: keychain|file|null, key (masked, the one commands use, null when several workspaces
      and no default), default, workspaces: [{ handle, name, role, key (masked), expires_at }],
      identity, error? } } }`. `source` changed meaning from R0 (was the storage location, now where
      the key comes from; the location moved to `stored_in`). Identity runs through runWithRemint.
      Exit 3 only when no grant and no key anywhere. doctor adds `account` (HEAD MAGIC_ACCOUNT_URL;
      fail only with a grant stored) and `account grant` (warn when absent, fail not_logged_in when
      idle-expired); `<id> key` names the workspace and source; a missing key is a warning when
      anything else is signed in, and several workspaces without a default is a warning. logout
      output is `{ removed, revoked, account: revoked|unsupported|failed|kept|none, errors? }`.
    sha: 9d2583d
  - kind: decision
    text: >-
      2026-11-15: `magic pyramid whoami` leaves the CLI; identity is root-only and every product
      keeps a `<product>.whoami` operation without a `magic <product> whoami` command.
      `pyramid.whoami` stays, MCP-only, because `magic whoami`, `magic doctor` and agents over MCP
      depend on it. Cory: “I think whoami can just be at the root under "magic whoami" right? the
      identity doesn't change, it's all tied to one account”. Planned, not built (0.3.1 still has
      the command).
  - kind: state
    text: >-
      Root-only identity built (8ac9a48, PR #13, merged into release/0.3.2 on 2026-11-15,
      unreleased): `pyramid.whoami` carries `meta.surfaces: ['mcp']`, so `magic pyramid whoami`
      exits 2; `magic whoami`, `magic doctor`, the `pyramid_whoami` tool, `pyramid://me` and the
      `pyramid_doctor` prompt still run the operation. Ships with the next version; the published
      0.3.1 still has the command. Supersedes "Planned, not built" in the 2026-11-15 decision note.
    sha: 4fdc7f6
  - kind: state
    text: >-
      2026-11-29, PR #14 (merge cbf9b57) on release/0.3.2, unreleased (npm still has 0.3.1; ships
      with the next version): the `<id> api` check's severity depends on whether the product is in
      use. An unreachable API host is a warning for a product with no key and a failure for a
      product with a key (even one that does not resolve yet). Before, the unreachable Marketing
      host made every `magic doctor` run exit 10. A missing key is still a warning while anything
      else is signed in.
    sha: cbf9b57
  - kind: decision
    text: >-
      2026-11-29, PR #14 (merge cbf9b57) on release/0.3.2: `magic doctor` keeps two "has a key"
      checks, one for "a stored item exists" and one for "resolution succeeded". Rejected: folding
      them into one, because that means hoisting config and credential resolution into a first pass,
      which costs about what it saves; the two differ only in odd store states.
    sha: cbf9b57
  - kind: gotcha
    text: >-
      2026-11-29, known gap after PR #14 (merge cbf9b57) on release/0.3.2, not built: `magic doctor`
      lists every Pyramid project name and reads the project list twice. That is long output and
      extra requests for someone in hundreds of projects.
    sha: cbf9b57
---

# whoami and doctor

## Scope

- `magic whoami`: R0 — per product, the stored key's source (env, store, none), masked key, and the product's own whoami (Pyramid: user, workspace). R1 adds the Account identity (name, email, grant expiry) and every workspace reachable per product, marking the default. `--json` returns `{ account, products: { <id>: { workspaces, default, source } } }`.
- `magic doctor`: Node version, install method, CLI version vs latest, credential store backend (keyring or file, with the warning), per product: credential present, API reachable, auth valid; Sites: engine package present, version matches. Exit 0 when all pass, else the class of the first failure; `--json` lists every check.
- `magic login --product-key` and `magic logout` (R0 shapes from [[COMPONENT-LOGIN]]).
- Identity is root-only (decided 2026-11-15; built on release/0.3.2, ships with the next version). Every product has a `<product>.whoami` operation, which `magic whoami` runs and prints under that product and `magic doctor` runs to prove the key works; no product has a `magic <product> whoami` command. `pyramid.whoami` stays an operation on the MCP surface only (`meta.surfaces: ['mcp']`): over MCP, `pyramid_whoami`, the `pyramid://me` resource and the `pyramid_doctor` setup prompt are the only way an agent learns which user, workspace and projects it acts on, including with keys not tied to the Account sign-in (`MAGIC_PYRAMID_KEY`, `magic login --product-key`). On release/0.3.2 `magic pyramid whoami` is not a command (exits 2); the published 0.3.1 still has it.

## Acceptance

- With only `MAGIC_PYRAMID_KEY` set, `magic whoami --json` shows Pyramid with `source: "env"` and the other products `source: "none"`.
- `magic doctor` on a machine without a keyring reports the file backend as a warning, not a failure.

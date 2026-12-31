---
name: 'Account CLI grant: the identity-only opaque grant from the cli application kind'
status: built
connections:
  - DECISION-ACCOUNT-IDENTITY-PRODUCT-AUTHORITY
  - API-ACCOUNT-DEVICE-AUTHORIZATION
  - API-ACCOUNT-CLI-INTROSPECT
  - COMPONENT-LOGIN
  - COMPONENT-KEYCHAIN
  - DATATYPE-KEYCHAIN-ENTRY
notes:
  - kind: state
    text: >-
      2026-10-31: shipped in magic-spells 0.2.0 (packages/kit/src/sessions.ts). Product session
      answers may now carry a top-level `user`, which fills the grant's user ahead of a product
      whoami (see DATATYPE-PRODUCT-SESSION), so the "user cannot come from the mint" paragraph is
      only the fallback case.
---

What the CLI stores after a device or loopback login, as the `account:grant` item. The token is Account's opaque grant (no JWT; DECISION-OPAQUE-SESSIONS, account plan), prefixed `magic_`; the CLI never inspects it beyond that prefix.

```ts
interface StoredGrant {          // packages/kit/src/sessions.ts
  access_token: string;          // opaque `magic_…`; Bearer for every product's CLI sessions route
  grant_id: string;
  token_type: 'Bearer';
  obtained_at: string;           // ISO-8601
  expires_at: string;            // obtained_at + expires_in (60 days absolute)
  last_used_at: string;          // last successful mint: Account's idle clock restarts on each introspection
  user?: {                       // from the first product whoami after the mint; absent until then
    id: string;
    display_name: string;
    email: string;
  };
  account_url: string;           // which Account issued it (prod vs staging)
}
```

No entitlements, no `paid`, no product data: authority lives in the product sessions. 14 days without use ends it (Account's idle rule); `magic whoami` reports `idle_expires_at` = min(last_used_at + 14 d, expires_at), an estimate because only Account knows the true idle clock.

When no sessions answer (Sites `/v1/cli/sessions`, Pyramid and Marketing `/api/v1/cli/sessions`) carries a `user`, the CLI runs the first minted product's `<id>.whoami` operation (Pyramid today) and reads `user` from it; with no such product the grant stays without a user and whoami shows "Signed in".

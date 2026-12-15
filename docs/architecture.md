# YT Passport Architecture

## 1. Scope

YT Passport provides shared authentication and single sign-on for independent products. It does not consolidate product accounts into a single global business profile.

## 2. Identity model

A passport identity has a stable subject identifier. Each product retains its own local user ID and maps it to the passport subject through an explicit link.

```text
Passport P10086
├── Stellaris local user 100000
├── Product B local user 37
└── Product C local user 1204
```

The passport subject must not replace local primary keys or become a shared business ID.

Profiles are also independent. Passport profile fields belong to Passport; product profiles remain under each product's control.

## 3. Account linking

Account linking requires two authenticated contexts:

1. The user is authenticated in the local product.
2. The user authenticates or confirms the intended passport account.
3. The product displays both identities on a confirmation page.
4. The product stores the link in a transaction after conflict checks.

Default constraints for the initial version:

- One passport subject can link to at most one local account per product.
- One local account can link to at most one passport subject.
- Existing links are never overwritten automatically.
- Matching email addresses, names, or other profile fields are not proof of ownership.

If a passport login returns no local link, the product offers either linking an existing local account or creating a new one.

## 4. OIDC login flow

```text
Product → Authorization endpoint → Passport login
       → One-time authorization code → Product callback
       → Token endpoint → Validate ID token
       → Passport subject → Local identity link → Product session
```

Requirements:

- OAuth 2.0 Authorization Code flow with PKCE
- Short-lived, single-use authorization codes
- `state` and `nonce` validation
- Signature, issuer, audience, and expiry validation
- Exact redirect URI registration
- Server-side storage of client secrets

Passport sessions belong to the passport domain. Product sessions remain product-specific; cookies are not shared across applications.

## 5. Local identity links

Each product owns a table equivalent to:

```text
auth_identities
- id
- local_user_id
- issuer
- passport_sub
- linked_at
```

The product enforces uniqueness appropriate to its account-linking policy. Existing business tables continue to reference local user IDs.

## 6. Passport Lab

Before integrating real products, the project will provide two demo clients. They will demonstrate:

- Upgrading an authenticated local account to a passport-linked account
- Linking a second product with a different local UID
- Passport login and SSO
- Independent local profiles
- Link-conflict handling

The demo clients use test data only.

## 7. Future account hub

A future account hub may request read-only summary cards from connected products. Each product resolves its own local user and controls the returned data. The hub must not connect directly to product databases.

## 8. Rollout

1. Identity-provider technical validation
2. Passport Lab with two demo clients
3. First real product adapter with legacy login preserved
4. Second adapter using a different application stack
5. Progressive product integrations
6. Optional account hub and summary APIs

Membership consolidation, profile synchronization, global logout, and cross-product billing are outside the initial scope.

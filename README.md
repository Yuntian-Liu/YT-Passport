# YT Passport

YT Passport is an open-source, self-hosted identity and single sign-on project for a family of independent web products.

One passport account can link to multiple product accounts without replacing their local user IDs, profiles, memberships, or business data.

> **Status:** architecture and project scaffolding. No production service or client integration has been released.

## Principles

- **Federated authentication, not unified business identity.** Passport identity and product identity remain separate.
- **Local UIDs stay unchanged.** Each product keeps its own users, profiles, permissions, and data.
- **Explicit account linking.** Linking requires proof of both the passport session and the local account session. Matching email addresses alone is never enough.
- **Standard protocols.** OAuth 2.0 and OpenID Connect with Authorization Code + PKCE.
- **Independent products.** Existing local login remains available during migration.
- **Progressive adoption.** A demo lab comes first; real products are connected one at a time.

## Planned components

- Passport identity service and account center
- Passport Lab with two demo clients and distinct local user IDs
- Product adapters for Python/FastAPI and Node.js
- Local identity-link storage for each connected product
- Read-only product summary APIs for a future account hub

## Architecture

See [docs/architecture.md](docs/architecture.md).

## Technology direction

The exact identity-provider implementation is not locked yet. The project will evaluate a mature self-hosted OIDC provider first, with a lightweight FastAPI/Authlib implementation as a possible alternative. Client integrations will use established OIDC libraries.

## Security and privacy

- No production credentials, environment files, certificates, user data, or private operational documentation belong in this repository.
- Authorization codes are short-lived and single-use.
- State, nonce, PKCE, issuer, audience, signature, and expiry validation are required.
- Conflicting account links must fail closed rather than overwrite an existing link.

## License

MIT

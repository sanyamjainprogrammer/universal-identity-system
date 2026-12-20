# High-Level Architecture

## Proposed components

1. **Web application** — public website, user dashboard, organization console, and developer portal.
2. **API service** — validates requests and enforces authorization on the server.
3. **Identity core** — user profiles, public IDs, sessions, and account lifecycle.
4. **Organization service** — organizations, invitations, memberships, and provisioning.
5. **Provider connections** — supported external identity connections.
6. **OAuth/OIDC service** — a future standards-based identity provider for third-party applications.
7. **Database** — persistent identity, membership, consent, and audit records.

## Suggested technology direction

- Frontend: Next.js and TypeScript.
- Backend: Node.js with Fastify or Express.
- Database: PostgreSQL with Prisma.
- Validation: Zod.
- Authentication: maintained OAuth/OIDC and authentication libraries.
- Password storage, if passwords are used: Argon2id.
- Deployment: static website on GitHub Pages; application services on suitable application hosting.

## Data model concepts

Potential entities include `identities`, `users`, `organizations`, `organization_members`, `invitations`, `linked_accounts`, `oauth_clients`, `oauth_consents`, `sessions`, and `audit_logs`.

Use internal UUIDs as database keys. Public IDs are references for display and support, not secrets.

# Universal Identity System (UIS)

A project overview and public website for the Universal Identity System.

UIS is a proposed identity platform designed to give people, organizations, and developers a consistent way to manage identity, connect supported external accounts, and manage organization membership.

> **Project status:** Concept / development planning. Features described here are proposed unless explicitly marked as implemented. This repository's website is informational; it does not provide live authentication or identity services.

## Identity types

| Public ID | Represents |
|---|---|
| `USR-XXXXXX` | Person / user |
| `ADM-XXXXXX` | Administrative role or profile |
| `DEV-XXXXXX` | Developer profile |
| `ORG-XXXXXX` | Organization |

Public IDs are display identifiers, not passwords, access tokens, or authorization credentials. The planned backend uses internal UUIDs and server-side authorization.

## Repository contents

- `website/` — static public-facing website.
- `docs/PROJECT_OVERVIEW.md` — product summary and goals.
- `docs/ARCHITECTURE.md` — high-level architecture.
- `docs/IDENTITY_SYSTEM.md` — identity and organization model.
- `docs/SECURITY.md` — security principles.
- `docs/ROADMAP.md` — proposed development roadmap.
- `.github/workflows/deploy.yml` — deploys the static website to GitHub Pages.

## View the website locally

Open `website/index.html` in a browser. No build step is required.

## Publish with GitHub Pages

1. Push this repository to GitHub.
2. Open **Settings → Pages**.
3. Set the publishing source to **GitHub Actions**.
4. Push a change to the `main` branch, or manually run the **Deploy UIS Website** workflow.
5. The deployment URL will appear in the workflow run and in the Pages settings.

The workflow publishes only the `website/` directory.

## Planned technology direction

A possible implementation stack is TypeScript, Node.js, Next.js, PostgreSQL, Prisma, and maintained OAuth/OIDC libraries. The final stack may change as implementation begins.

## Contributions

For now, contributions can focus on documentation, design proposals, accessibility, and issue reports. Do not submit secrets, credentials, personal identity documents, or real user data.

## License

See [LICENSE](LICENSE).

# UIS — Project Overview

## 1. Vision

The Universal Identity System (UIS) is a proposed platform for managing a person's digital identity and their relationships with organizations and supported external services from one central account.

The long-term vision is to make identity management clearer for users, organizations, and application developers.

## 2. Goals

- Give each person one stable UIS user identity.
- Provide clear public identifiers for users, admins, developers, and organizations.
- Allow users to connect supported external accounts.
- Let organizations invite people or provision managed accounts.
- Provide a developer-facing route for applications to integrate with UIS.
- Build privacy, security, consent, and account control into the design.

## 3. Identity identifiers

- `USR-XXXXXX` — user identity.
- `ADM-XXXXXX` — administrative profile or role.
- `DEV-XXXXXX` — developer profile.
- `ORG-XXXXXX` — organization identity.

These are human-readable public references. They must never be used as authentication secrets or as the sole basis for granting permissions.

## 4. Main capabilities (planned)

### Personal identity
Registration, sign-in, profile management, account recovery, session management, and verification.

### Connected accounts
A directory of supported providers, with clear labels for:
- Authenticated connection (provider authorization completed).
- Verified profile (ownership confirmed using an approved method).
- External reference (a URL or identifier saved without ownership verification).

Not every service supports a secure integration. Provider availability depends on official APIs and authorization methods.

### Organization management
Organizations may use:
- Invitation-based membership, where a person accepts an invitation.
- Managed provisioning, where an organization creates a pending account record that the person activates.

Organization membership should not give an organization control over a person's private UIS credentials or unrelated personal identity data.

### Developer integration
A future developer portal may support application registration, redirect URI management, scopes, consent screens, and standards-based sign-in.

## 5. Important boundaries

This repository currently contains project information and a static website. It does not implement account registration, login, OAuth, ORCID linking, organization provisioning, or a production identity provider.

## 6. Success principles

UIS should be understandable, accessible, privacy-conscious, secure by default, and interoperable through established standards.

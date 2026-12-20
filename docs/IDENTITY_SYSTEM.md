# Identity System

## Public identifier types

| Prefix | Meaning | Notes |
|---|---|---|
| `USR-` | User | One stable personal UIS identity |
| `ADM-` | Admin | Privileged role/profile; never self-assigned |
| `DEV-` | Developer | Developer profile and application ownership |
| `ORG-` | Organization | Separate organization identity |

The `XXXXXX` portion is illustrative. A production identifier generator must ensure uniqueness and avoid leaking sensitive information.

## People and roles

A person should normally have one `USR` identity. Administrator and developer capabilities should be represented as separately controlled roles or profiles associated with that identity, rather than creating duplicate personal identities.

## Organization membership

Suggested roles: Owner, Admin, Manager, Member, and Guest.

Membership is scoped to an organization. Removing a person's membership must not delete their personal UIS identity.

## Provisioning modes

### Invitation-based
An organization sends an invitation. The recipient signs in or registers, reviews the invitation, and accepts it.

### Managed provisioning
An organization creates a pending account record. The intended person receives an activation process and establishes control of the account. Organization administrators should not set or know the person's private password.

## External account connections

Distinguish authenticated provider connections, independently verified profiles, and unverified external references. Use stable provider account identifiers where available; do not rely on email address as the unique external account key.

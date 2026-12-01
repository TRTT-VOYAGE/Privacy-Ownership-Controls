# Privacy, Ownership & Controls

A product concept for giving people clear control over what stays private, what is shared with a team, and what becomes public—with portable Markdown/JSON export as a core ownership principle.

## Product principles

- Private by default.
- Explicit, understandable audience and permissions.
- User control over sharing and revocation.
- Least-privilege access and transparent data handling.
- Portable exports with clear manifests and honest exclusions.
- Clear retention and deletion limits.

## Product and security specification

See [Privacy, Ownership & Sharing Model](docs/PRIVACY-OWNERSHIP-SHARING-MODEL.md) for the proposed classification model, roles, sharing lifecycle, export requirements, deletion/retention safeguards, security requirements, and future acceptance tests.

## Current implementation status

This repository currently contains concept and specification documentation. Authentication, server-side authorization, database storage, encryption, share links, Markdown/JSON export, deletion workflows, and audit services are **not verified as implemented** by this documentation change.

## Safety boundary

A privacy control is effective only when enforced by the service/API, not merely hidden in the interface. Any future implementation must test both permitted and denied access, protect secrets, and accurately disclose backup and recipient-copy limitations.

## Governance

Changes are developed on feature branches and submitted as pull requests for review. No direct writes to the default branch and no unapproved production deployment.

**TRTT Voyage — Explore Beyond. Discover Everything.**

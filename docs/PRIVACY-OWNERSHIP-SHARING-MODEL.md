# Privacy, Ownership & Sharing Model

## Purpose

This document proposes a product-neutral control model for a user-facing application that lets people decide what remains private, what is shared with a team, and what is published. It is a design specification, not evidence that access controls or export features are implemented.

## Core principles

1. **User ownership:** users should be able to inspect, export, correct, and request deletion of their own content, subject to clearly disclosed legal and operational limits.
2. **Private by default:** newly created content is private unless the user deliberately changes its audience.
3. **Explicit audience:** every share action identifies who can access the content and what permissions they receive.
4. **Least privilege:** grant only the minimum access needed, for the shortest practical period.
5. **Revocability:** users can review and revoke active shares, while understanding that recipients may already have copied or exported content.
6. **Portable data:** exports should use documented, machine-readable formats and avoid proprietary-only lock-in.
7. **Transparent processing:** explain what data is collected, why it is needed, where it is processed, and how long it is retained.

## Suggested information classification

| Level | Intended audience | Examples | Default handling |
|---|---|---|---|
| Private | The individual user | Personal notes, drafts, saved preferences | Not visible to other users |
| Shared | Named people or a defined workspace | Team project notes, shared plans | Explicit invitation and scoped role |
| Public | Anyone with access to the public URL | Published articles, public profiles | Explicit publish action and preview |

Classification must be attached to the resource, not inferred from its folder name or URL.

## Permission model

A future implementation should define permissions independently for each resource:

- **Owner:** manage access, export, update, archive, and request deletion.
- **Editor:** modify content within the granted scope; cannot transfer ownership.
- **Viewer:** read only; cannot modify or invite others.
- **Public reader:** access only resources intentionally published as public.

Avoid implicit inheritance that silently broadens access. If workspace or folder inheritance is supported, show the effective permission and its source.

## Sharing lifecycle

1. Select the resource and choose **Share**.
2. Show the audience, role, link behavior, and any expiry before confirmation.
3. Require an explicit confirmation for public access.
4. Record the grant with actor, resource, role, scope, timestamp, and expiry.
5. Provide an access review screen listing active grants.
6. Allow the owner to revoke a grant and explain that revocation cannot erase copies already made by recipients.
7. Log permission changes without storing the shared content in the audit record.

## Export and portability

A future export feature should:

- Offer documented Markdown and JSON formats where appropriate.
- Include a manifest with export time, schema/version, included resource IDs, and omitted categories.
- Preserve timestamps and stable identifiers where possible.
- Escape untrusted text safely and avoid executable content.
- Exclude credentials, access tokens, session cookies, and other secrets.
- Make partial exports explicit; never imply that an export is complete if some data is excluded.
- Provide a human-readable summary of what was included and what was not.

## Deletion and retention

Deletion must be designed as a lifecycle, not just a button:

- Explain what will be deleted, what may remain in backups, and any legal retention exceptions.
- Separate user-visible deletion from backup expiry and provider-side retention.
- Define retention periods before collecting data.
- Support a verifiable deletion request workflow where technically and legally feasible.
- Do not promise immediate erasure from recipient copies, external systems, or immutable backups.

## Security and privacy requirements

- Enforce authorization server-side on every read and write; hiding a UI control is not access control.
- Use secure authentication, session handling, and transport encryption.
- Protect against insecure direct object references by checking resource ownership and grants on every request.
- Rate-limit sensitive actions such as invitation, export, and public-link creation.
- Use short-lived, revocable share tokens where link-based sharing is necessary.
- Do not put personal data or secrets in URLs, analytics events, or audit logs.
- Keep secrets in approved secret storage; never commit or document their values.
- Minimize telemetry and document its purpose, retention, and access.
- Test access-control boundaries with both allowed and denied cases.

## Minimum acceptance tests for a future implementation

- [ ] A newly created resource is private by default.
- [ ] A user without a grant cannot read another user's private resource through UI or API.
- [ ] Viewer cannot edit, delete, invite, or change permissions.
- [ ] Editor cannot grant access beyond the scope explicitly permitted.
- [ ] Public access requires a clear confirmation and is visible in an access review screen.
- [ ] Revoking a grant blocks subsequent access.
- [ ] Export contains only resources the requesting user is authorized to export.
- [ ] Export manifest identifies format, version, time, and exclusions.
- [ ] Deletion messaging accurately describes backups and third-party copies.
- [ ] Audit events record permission changes without copying sensitive content.

## Implementation boundary

The current repository contains a short concept README. This document establishes a proposed product and security model only. It does not implement authentication, authorization, a database, encryption, sharing links, export, deletion, or an audit service. Those capabilities require separately scoped implementation, threat modelling, tests, and review.

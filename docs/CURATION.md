# Curation contract

Awesome VLA is a curated decision guide, not an exhaustive bibliography, leaderboard, or claim-verification service.

## Inclusion test

Each entry must have:

1. a direct VLA use: understanding, data, architecture, training, evaluation, deployment, safety, or efficiency;
2. a primary or official locator;
3. a specific reader benefit expressed in English and Chinese;
4. a stable track, level, type, and artifact-availability labels;
5. enough enduring value to justify maintenance cost.

Resources can be removed when they drift out of scope, duplicate a stronger entry, lose all stable primary locators, or no longer provide a clear reader benefit.

## Evidence boundaries

The catalog records **locator facts** such as “a paper page exists” or “public code is linked.” It does not imply that maintainers:

- reproduced the reported result;
- audited the implementation or dataset;
- verified statement-to-experiment correspondence;
- established novelty or priority;
- endorse a model for physical deployment;
- confirmed license compatibility for a user's application.

Every user should independently inspect licenses, hardware assumptions, data provenance, safety constraints, and evaluation protocols before use.

## Update policy

- The `project.updated` date means the catalog as a whole was reviewed or changed on that date.
- Link checking is automated, but a successful HTTP response is only reachability evidence.
- Corrections to titles, links, artifact labels, and scope take priority over adding more entries.
- New work is not automatically better. We favor durable landmarks, open evaluation paths, and resources that clarify decisions.

## Language parity

English and Chinese files are equal public interfaces. A contribution is incomplete if it changes the scope, labels, instructions, or promises in only one language.

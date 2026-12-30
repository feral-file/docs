# AGENTS.md — docs.feralfile.com

Repository contract for coding agents working on `docs.feralfile.com`, the canonical technical documentation for Feral File (MkDocs Material).

## Engineering principles

Follow [Canon's engineering principles](https://github.com/feral-file/canon/blob/main/reference/engineering-principles.md) (the 5-step algorithm: question requirements, delete, simplify, shorten the cycle, automate last) and Canon's Error Correction Culture: PRs have no named approver or merge gate; safety comes from checks, harnesses, and fast correction.

## Scope and IA

Three primary audience lanes:
1. **FF1 CLI** (developers, creative technologists): install, build, validate/sign, send/display.
2. **DP-1** (developers, partners, institutions): understand the protocol, validate a sample, run/connect a feed, display on FF1 or compatible players.
3. **Agents / Claw builders**: discover OpenAPI, schemas, and deterministic tool flows without duplicating CLI or DP-1 onboarding.

IA boundaries:
- `feralfile.com` = story, exhibitions, product framing; `docs.feralfile.com` = canonical technical docs; GitHub repos = source of truth for code, specs, and schemas.
- Keep Exhibitions and The Digital Art System distinct; bridge only where it reduces confusion.
- Mini-sites live inside `docs.feralfile.com`, not separate doc domains unless requested. Prefer curated entry routes over sprawling trees.

## Terminology

Use [Canon's naming and brand reference](https://github.com/feral-file/canon/blob/main/reference/naming-brand.md) as the source of truth for product names (Toko, Art Computer, FF1, DP-1, display vs Art Panel). Docs-specific usage rules:
- The verb for art is **display**, never "play", and the public noun is **channel** (`playlist` stays only in DP-1, code, and CLI identifiers where the spec or flag requires it). Teach `ff-cli display`, `find --display`, and `@feralfile/display`; do not teach hidden `play` aliases (keep `play` only in legacy URLs/anchors and app store names). "run" is acceptable on developer surfaces.
- Keeping a shared channel in the app is **Add**; removing is **Remove** (never Follow, Subscribe, or Unfollow).
- Say "token" or "a work on chain", not "NFT", unless the reader must type the word.
- Hardware is an instrument, not a gadget.

## Documentation rules

- First success in under 5 minutes for the primary flow; one obvious next step per page.
- Deletion-first: remove friction before adding explanation; rewrite existing pages before creating new ones.
- Link canonical schemas, OpenAPI, READMEs, `--help`, hardware specs, and npm packages rather than copying them — copies drift.
- Never describe software internals on a docs page (the code is open; link it). Never repeat what the Art Computer screen or app already shows at the moment of use.
- Keep version numbers off pages unless the reader must type them to proceed (install pins, field values). No "since X", "this page describes version X", or "beta"/"prototype" labels — write limits as what the thing does not do. Versions live in the changelog.
- Put test records in the PR, never on the docs page. Never invent claims, roadmaps, benchmarks, or support promises.
- Concept pages state what the thing is, give one runnable command, state what it does not do, and stop.
- No template filler ("What this is / Why use it / What to do next", Status/Notes sections, or how-we-got-here narration).

## Validation

- Respect the existing MkDocs Material setup and ensure commands are copy-pastable.
- Run the docs build in strict mode (`mkdocs build --strict`).

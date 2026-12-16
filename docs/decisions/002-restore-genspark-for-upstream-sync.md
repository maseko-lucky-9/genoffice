# 002: Restore Genspark code; keep Claude Code as an added provider

- Status: accepted
- Date: 2026-12-16
- Supersedes: 001 (the Genspark removal only; the Claude Code provider and keyless guards stay)

## Context

ADR 001 deleted all Genspark code. Merging two months of upstream (717 commits)
into that deletion gave 197 conflicts, and upstream keeps adding Genspark-aware
code. Reverting the deletion first left 4.

## Decision

Take upstream's Genspark code as is. The fork's own diff is the `claude-code`
provider, the shared `requestConfigError()` guard for keyless providers, and
their tests.

## Consequences

- Upstream syncs are small merges.
- Genspark sign-in and cloud code are in the build again, and a fresh profile
  defaults to the `genspark` provider. Existing settings keep their provider.

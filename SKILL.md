---
name: knowledge
description: Query and update an external, repo-aware, temporal knowledge graph through the `knowledge` CLI. Use for durable organizational facts, ownership, topology, conventions, decisions, or user preferences; for capturing source episodes; and when stored assertions need validation or refutation.
---

# knowledge — external temporal knowledge graph

The store and generated SQLite graph live outside every repository they
describe. Repository awareness comes from canonical `owner/repo`, commit, path,
and typed-entity references. Never create knowledge files or indexes inside an
application repository.

CLI: `~/bin/knowledge` (a symlink to this repository's `bin/knowledge`). Use the
absolute path in hooks. Run `knowledge config` before writing when store
selection is uncertain.

## Three layers

| Layer | Command | Trust |
|---|---|---|
| Episode | `knowledge ingest` | Untrusted raw evidence |
| Candidate assertion | `knowledge propose` | Unvetted lead |
| Confirmed assertion | `knowledge confirm` | Citable subject to status and time |

The boundary is enforced at retrieval. Episodes and candidates never enter
unattended recall, so ingestion does not need a numeric rate limit.

## Capture without throwing observations away

Use `ingest` silently for potentially reusable source material. It is
append-only and deliberately has no dedupe gate:

```bash
knowledge ingest "<observation or quote>" \
  --kind observation --source "<source>" \
  [--repo owner/name] [--revision <sha>] [--path <repo-relative-path>]
```

For explicit ownership evidence, extract reviewable typed candidates from an
existing CODEOWNERS episode. This never confirms a relation:

```bash
knowledge extract <episode-id> --extractor codeowners
```

To make authored fact links and explicit repository metadata visible in the
graph, queue the same reviewable relation candidates from confirmed facts:

```bash
knowledge backfill-relations --dry-run
knowledge backfill-relations
```

This uses only `[[fact-id]]` links and a fact's `repo` field; it does not infer
relationships from prose. Candidates remain unvetted until human review.

Do not ingest secrets, credentials, one-off task status, or narrative reasoning.
Long-form investigation belongs in session notes.

Use `propose` for an atomic assertion worth retrieving later. Link existing
episodes with repeatable `--episode`; without one, `propose` creates an episode
from its evidence automatically.

```bash
knowledge propose "<one sentence>" --topic <t> \
  --provenance user-stated|inferred --evidence "<quote or source>" \
  [--subject service:checkout --predicate owned_by --object team:widgets] \
  [--valid-from YYYY-MM-DD] [--valid-to YYYY-MM-DD]
```

For `user-stated`, quote the person. For `inferred`, give evidence that can be
checked without repeating the investigation. Capture liberally; consolidation,
trust-aware retrieval, and sweeping control quality after ingestion.

`add`, `confirm`, and `reject` remain human operations. Never cite an episode or
candidate as established, and never derive a new citable assertion solely from
an unconfirmed candidate.

## Read before asserting

Before asserting ownership, topology, conventions, or “how do we do X”, check:

- `knowledge recall "<prompt>"` — gated hook lookup.
- `knowledge search "<query>"` — explicit ranking; supports `--repo`,
  `--all-repos`, and `--as-of`.
- `knowledge topics` / `knowledge list --topic <t>` / `knowledge get <id>`.
- `knowledge graph-neighbors <entity> [--depth 1..3]` for typed relations.

The repository you are standing in **ranks** results; it never removes them. An
explicit `--repo` restricts (to that repo's assertions plus repo-less ones);
`--all-repos` lifts that restriction. The distinction matters because `propose
--repo` defaults to cwd, so `repo:` records where a fact was learned at least as
often as what it is about — and because the facts platform work needs most are
usually about a *different* repo than the one open. Commit-validity fields are
still evaluated against the current checkout when available.

Treat metadata as load-bearing:

- `confidence: low` is a hint, not authority.
- `epistemic_status: unknown|contested` must be surfaced with the assertion.
- `refuted`, `superseded`, or `invalidated_at` assertions are not retrievable.
- `valid_from`/`valid_to` are world time; `recorded_at` and validation events are
  system time. `--as-of` queries world time.
- A stale assertion must be flagged or swept before relying on it.

## Validation and refutation

Typed assertions can carry deterministic validator specifications. Current
built-ins are `git-path` for `contains_path`/`has_path` relations,
`git-file-contains` for literal source evidence, and `git-codeowners-owner`
for typed `repo-path:* —owned_by→ github-team:*` declarations.

```bash
knowledge propose "The repo contains deploy.yaml." --topic deploy \
  --repo acme/widgets \
  --subject repo:acme/widgets --predicate contains_path --object path:deploy.yaml \
  --repo-path deploy.yaml --validator git-path

knowledge sweep                         # every validator-backed assertion
knowledge sweep <id>                    # one assertion
knowledge sweep --repo acme/widgets --stale-only
```

Sweeps append validation observations and update epistemic state:

- authoritative agreement → `supported` and refreshed verification time;
- authoritative contradiction → `refuted`;
- unavailable repository/source or insufficient structure → `unknown`, never
  refuted.

If you independently observe a contradiction where no validator applies, run
`knowledge invalidate <id> --reason "<what contradicted it>"`, then ingest the
evidence and propose the replacement.

## Graph projection

`knowledge graph-rebuild` materializes entities, typed assertion edges,
episodes, and validation history into an external SQLite cache. It is disposable
and rebuilt from the store; never treat it as the source of truth.

For an existing legacy store, `knowledge migrate` is an idempotent structural
backfill. It creates labelled untrusted source episodes and safe metadata
defaults, but never fabricates typed graph relations from prose.

`knowledge usage` reports whether retrieval is effective. `knowledge dupes` and
`knowledge tune` use review outcomes to improve consolidation thresholds.

## Watching for retrieval regressions

`knowledge retrieval-health [--days N] [--by day|week|agent|repo]` buckets recall
events into recalls, hit rate, facts per recall, and how many assertions were
eligible out of the whole store — plus which gate dropped the rest.

Read hit rate and `elig` together. Hit rate falling while `elig` holds means the
floor or the scoring moved; falling *with* `elig` means assertions stopped being
eligible, and `dropped` names the gate. That pairing is the point: an
eligibility change is invisible in hit rate alone until someone notices recall
has quietly gone thin.

Every write and every lookup is stamped with the agent and session that made it
(`agent`, `session_id`), sniffed from the harness env. `KNOWLEDGE_AGENT` and
`KNOWLEDGE_SESSION_ID` override the sniffer for a harness it does not know; an
unrecognised one records blank rather than a guess. `confirm` carries the
*proposing* session onto the fact, since that is the run whose judgement the
claim rests on.

`knowledge pending --session <id>` and `--agent <name>` narrow the queue to one
run. A bad session produces a bad batch, and reviewing it as a batch is the
point of recording the id at all.

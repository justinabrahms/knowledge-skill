# knowledge

An external, repo-aware temporal knowledge graph for agent memory. Raw episodes
are append-only, assertions remain human-readable Markdown, and a disposable
SQLite projection provides typed graph traversal without putting memory state in
the repositories it describes.

*Every measured number below — similarity scores, threshold values, queue sizes —
comes from one private store built by one person. They are offered as evidence
that the design decisions were made against real data, not as defaults that will
hold for yours. `knowledge tune` derives your own.*

    knowledge init                       # writes .knowledge.yml + the store + the agent protocol
    knowledge ingest "raw observation"   # unlimited, untrusted evidence capture
    knowledge extract <episode>           # explicit source → pending typed candidates
    knowledge backfill-relations --dry-run # explicit fact links/metadata → pending typed candidates
    knowledge migrate --dry-run           # inspect legacy-store migration
    knowledge propose "..." --topic t --provenance inferred --evidence "src/x.py:12"
    knowledge sweep                      # validate/refute deterministic assertions
    knowledge sweep --explain --json     # scheduled-run preview with selection reasons
    knowledge graph-neighbors repo:acme/widgets
    knowledge dupes                      # group near-duplicate candidates for review
    knowledge confirm <id> | reject <id> --reason "duplicate of <survivor>"
    knowledge recall "<prompt>" --quiet  # gated retrieval, for a prompt hook
    knowledge usage --unread             # which stored facts nothing ever reads
    knowledge tune                       # derive thresholds from your own review history

## Install

It installs as a Claude or Codex skill. Clone it into the global skill directory
for the agent you use; the directory name is the skill name and `SKILL.md` at its
root is the discovery entry point.

    git clone https://github.com/justinabrahms/knowledge-skill.git \
        ~/.claude/skills/knowledge

For Codex, use `~/.codex/skills/knowledge` instead.

Requirements are `uv` and Python ≥3.11. The CLI declares its own dependencies
inline and is run with `uv run --script`, so there is nothing to install into an
environment. `qmd`, if present, adds a semantic check to `knowledge add`; without
it that check is skipped with a warning.

`SKILL.md` expects the stable `~/bin/knowledge` entry point. **The commands in
this README are written as bare `knowledge`, which assumes a symlink you make
yourself:**

    mkdir -p ~/bin
    ln -s ~/.claude/skills/knowledge/bin/knowledge ~/bin/knowledge

Then create a store and check what it resolved to:

    knowledge init
    knowledge config        # prints the store and the file that decided it

Run `knowledge config` before filing anything. The store is found by walking up
from the working directory, so a clone that sits under a directory already
carrying a `.knowledge.yml` inherits that store — including this one. That is the
intended mechanism and it surprises everyone once.

Verify the install with the suite, which needs nothing beyond `uv`:

    ./run-tests.sh

### Wiring `recall` into a prompt hook

`recall` is built for a `UserPromptSubmit` hook, and the prompt does **not**
arrive in the environment — Claude Code hands hooks a JSON object on stdin, so
`$PROMPT` is empty and the hook silently recalls nothing. Measured against a
store holding one matching fact: the `$PROMPT` form produced 0 bytes, the form
below produced 416. Read the prompt out of stdin instead:

```json
"hooks": {
  "UserPromptSubmit": [{
    "hooks": [{
      "type": "command",
      "command": "~/.claude/skills/knowledge/bin/knowledge recall \"$(jq -r .prompt)\" --quiet 2>/dev/null || true",
      "timeout": 10
    }]
  }]
}
```

Use the absolute path — a hook's `PATH` is not your shell's. `|| true` keeps a
broken recall from blocking prompt submission, and `recall` prints nothing and
exits 0 when nothing clears the gate, so the quiet case costs one process.
Measured at 0.08-0.18s per prompt on a small store.

### Wiring capture into a stop hook

`hooks/knowledge-capture-stop.sh` asks the agent to append reusable source
episodes and queue durable assertions silently after a session has run long
enough. It deliberately carries no numeric capture cap; episodes remain
untrusted and cannot enter recall. Install or reference that script from the
harness's Stop hook rather than copying its prompt into multiple configs.

## Why three layers

Agents append raw episodes (`episodes/**/*.yml`) without a numeric cap, derive
candidate assertions into a queue (`pending/*.yml`), and humans promote
assertions into the store (`*.md`). Deterministic validators subsequently
maintain support/refutation state. Episodes and candidates
are YAML outside the Markdown fact set on purpose: unreviewed model output can
accumulate indefinitely without contaminating unattended recall.

This separates ingestion volume from trust. Losing an observation is no longer
the mechanism that keeps recall clean; retrieval only serves confirmed,
non-refuted assertions.

## External and repository-aware

The store and graph index are external to application repositories. A checkout
is read-only evidence and supplies canonical `owner/repo`, `HEAD`, branch, path,
and commit ancestry. `search` and `recall` automatically use the current repo as
context: assertions about another repo are excluded unless `--all-repos` is
passed, while org/global assertions remain eligible.

`knowledge init` defaults the store to `~/.local/share/knowledge`; the SQLite
projection defaults to `~/.cache/knowledge/<store-hash>/graph.sqlite3`.
`.knowledge.yml` may sit above a tree of checkouts as a pointer, but no fact,
episode, validation log, or graph database is written into those checkouts.

## Temporal assertions and sweeping

Assertions may carry typed `subject` / `predicate` / `object`, world-validity
(`valid_from`, exclusive `valid_to`), commit-validity, evidence revision/path,
and an `epistemic_status`. `search --as-of` and `recall --as-of` query world time;
commit intervals are checked against the current checkout when available.

`knowledge sweep` runs deterministic validators and appends every result to
`.validations.jsonl`. Agreement marks an assertion `supported`, authoritative
contradiction marks it `refuted`, and an unavailable checkout or insufficiently
structured assertion marks it `unknown` — never refuted. The first built-ins are
`git-path`, `git-file-contains`, and `git-codeowners-owner`. The ownership
validator reads a CODEOWNERS file and checks the assertion's typed
`repo-path:*` subject and owner entity directly; missing access remains
`unknown`, while an absent declared row is a contradiction.

`knowledge graph-rebuild` projects assertions, entities, episodes, and
validation history into SQLite. `graph-neighbors` traverses typed assertions up
to three hops. The projection is disposable; Markdown/YAML plus append-only logs
remain the source of truth.

For an existing two-layer store, run `knowledge migrate` once. It is idempotent:
it links every legacy fact and current candidate to a clearly labelled untrusted
episode, adds `recorded_at` and safe epistemic defaults, and rebuilds the graph.
It deliberately does not infer `subject` / `predicate` / `object` from prose;
typed edges must be supported by direct evidence.

### Typed candidate extraction

`knowledge extract <episode> --extractor codeowners` parses only explicit
CODEOWNERS rows from an existing episode. Each owner declaration becomes a
low-confidence pending relation linked to the episode and exact source line;
it never becomes trusted memory until review. The extractor requires the
episode to carry the repository it describes. It rejects ordinary prose and
only handles explicit ownership declarations. Re-running it is safe: existing or near-duplicate
candidates are reported without another write.

`knowledge backfill-relations` makes the existing graph legible without
guessing: it turns confirmed facts' authored `[[fact-id]]` links into
`assertion:<id> —references→ assertion:<id>` candidates, and (by default) their
explicit `repo` metadata into `—about_repo→ repo:<owner/name>` candidates. Start
with `--dry-run`; re-running the write is idempotent. Both relation types remain
pending until review.

## Retrieval

A store nothing reads back is a diary. `search` is for a human who already
suspects the answer is in here; `recall` is for a prompt hook that runs on every
message with nobody watching, so it is gated and returns nothing rather than
something weak.

Ranking is the geometric mean of tf-idf cosine and *query coverage* — the share
of the query's idf mass the fact accounts for. Cosine alone over-rewards a short
fact that collides with one rare token, which is how "who owns the checkout
service" matched a fact about `git checkout`.

Eligibility, though, is a token gate rather than a score gate, and that
distinction was measured rather than assumed. On real prompts a conversational
aside ("did you do the config file thing too?") scored *higher* than a genuine
question about the deploy pipeline, so no floor separates them; matched idf mass
and token rarity fail the same way. In a store of a few hundred facts about one
organisation, "config" and the name of your deploy tool have identical document
frequency, so idf cannot tell domain vocabulary from filler. What separates them
is only ever *which* tokens matched. `recall_generic` lists the filler: those
tokens still count toward the score, but a fact matched only on them is not
eligible. Extend that list when recall fires on noise — it is the maintenance
surface, not the floor.

`recall` prints confirmed facts only. Matching candidates are named so you can
go read them, never pasted inline. Stale and expired facts are surfaced *with*
their marker rather than filtered out, so retrieval cannot quietly launder an
old fact into a current answer.

The repository you are standing in is a **ranking** signal, worth `repo_boost`,
not an eligibility one. It was briefly a filter, and that was a mistake worth
recording: `propose --repo` defaults to the cwd repo, so `repo:` records where a
fact was learned about as often as what it is about — and cross-repo facts are
exactly what platform work needs. On one real store, standing in the GitOps repo
cut the eligible corpus from 355 to 322 and turned a two-fact recall into zero,
for a query whose best answers were tagged with a different repo. An explicit
`--repo` still restricts, because that is someone asking a question about one
repository rather than a directory happening to be open.

## Knowing whether any of it is used

Reads append to `.usage.jsonl` in the store. `knowledge usage` reports per-fact
read counts, the recall hit rate, and how many facts have never been surfaced at
all. Without it, curation can only prune by age, which says nothing about
whether a fact ever changed an answer — and `usage --misses` lists the queries
that matched nothing, which is the only honest input for retuning the floor.
`KNOWLEDGE_USAGE_LOG=0` disables it.

`knowledge retrieval-health` answers the different question of whether retrieval
itself has regressed. Each recall records not just whether it hit but the shape
of the corpus it ran against: how many assertions were eligible out of the whole
store, which gate dropped the rest, and the floor in force. Bucketed by day,
week, agent or repo, an eligibility change lands as a step in one column.

That column exists because hit rate on its own cannot tell "the floor moved"
from "the corpus shrank". The repo filter above degraded recall for a full day
of sessions while every metric then recorded — hit rate included — stayed within
its normal range, because the queries that would have hit were no longer being
scored against the facts that would have answered them.

Writes and lookups also carry `agent` and `session_id`, sniffed from the harness
environment (Claude Code, Codex, Cursor), so a store several agents write to
stays attributable and a bad batch can be traced to the run that produced it.
`KNOWLEDGE_AGENT` / `KNOWLEDGE_SESSION_ID` override the sniffer; an unknown
harness records blank, because a guessed provider reads as evidence at review
time and is worse than no answer.

## The retrieval eval

`tests/test_retrieval_eval.py` scores `recall` against a fixed corpus of
labelled questions. The unit suite tests recall the *function*; this tests
recall the *answer*, which is the layer where quality actually lives. The repo
filter described above shipped with the whole unit suite green.

Two gates, graded differently. Returning a refuted, superseded or out-of-window
fact, or firing on pure filler, fails on its own — that is correctness. recall@3
and MRR are compared against `tests/fixtures/eval-baseline.json` with a small
tolerance, because no absolute bar is defensible for a corpus this size while
"this change made it worse" always is. Rebaseline deliberately:

    UPDATE_EVAL_BASELINE=1 ./run-tests.sh

Reintroducing the repo filter moves it from 0.95 to 0.85 and fails the gate by
name, which is the only evidence that an eval is worth keeping.

The corpus is invented end to end. It is not an anonymised export: a public
repository should not carry scrubbed private notes, and a scrubber is not a
thing to stake that on. Facts share vocabulary on purpose — a corpus where every
fact is lexically distinct scores 1.0 forever and detects nothing. One case,
`how-to-roll-back`, is left permanently failing and baked into the baseline as
recorded headroom: its question and answer share no content token, so lexical
scoring cannot bridge it, and any move toward stemming should surface there
first.

`TestRecallHookContract` covers the hook rather than the CLI under it, with
synthetic stdin and no model spend. That exists because this repo has already
shipped a recall hook reading the prompt from an environment variable the
harness does not set: it recalled nothing on every message and looked healthy.

## Duplicate detection

Similarity is tf-idf cosine, not token overlap. Token overlap does not survive
paraphrase: in the corpus this was built against, genuine duplicate pairs scored
between 0.26 and 0.67 Jaccard, so a 0.75 gate caught nothing for three months.

Three thresholds, deliberately ordered:

| setting | role |
|---|---|
| `duplicate_cosine` | `propose` refuses. Strictest — refusing is destructive. |
| `related_cosine` | queue it anyway, but record neighbours in `near:` |
| `cluster_cosine` | grouping for `dupes`. Loosest — review can split a group with one keystroke, but a missed duplicate becomes a second confirmed fact. |

Do not copy these numbers. `knowledge tune` derives them from your rejection log:
every candidate rejected with a reason naming the fact it duplicated is a
labelled positive pair, so you can measure what a threshold would have caught
instead of guessing. Since grouping is single-linkage, the statistic that matters
is each member's *best* edge to a clustermate, not the average pair.

## The entity guard

Similarity metrics weight words by how common they are, so a shared sentence
template drowns out the rare tokens carrying the meaning:

> "The Payments team files its work in the Jira **PAY** project."
> "The Search team files its work in the Jira **SRCH** project."

These score 0.42 on tf-idf and rank each other second under sentence embeddings.
They are unrelated facts. So configured identifier classes get a veto that runs
before similarity is consulted.

The rule is narrow on purpose: a merge is blocked only when each side names
**exactly one** identifier of a class and they differ. A fact naming one
identifier is *about* it; a fact listing several is illustrating with them, and
those must stay mergeable. Measured against 150 pairs from 11 hand-verified
duplicate clusters, the guard wrongly vetoed zero of them.

Leave `entities: []` to disable it.

## Nothing is deleted

`prune-pending` moves aged-out candidates and old rejections to
`pending/archived/` rather than unlinking them. A candidate aging out means
review didn't keep up, which is not a finding that the claim was wrong, and
destroying text nobody ever judged settles nothing. Archived entries stay *out*
of the duplicate corpus on purpose: if the same fact matters again, an agent
re-proposing it is the signal that it does.

`evidence` carries from `propose` through `confirm` into the stored fact. It used
to be dropped at promotion, which left `source: session-<date>` as a fact's only
pointer — unverifiable without redoing the original research.

## Review UI

`review/` is a local one-card-one-decision client for the queue: `build_plan.py`
groups it into a deck, `review.py` serves it on localhost, and every write shells
out to this CLI rather than touching the store directly. `test_keys.mjs` drives
the real page in headless Chrome over CDP, because the bug it guards — edit mode
swallowing bare-letter shortcuts — is invisible to anything that reasons about
the handler instead of pressing keys.

Neither of the two files it reads and writes lives in this tree. The generated
deck (`<store>/.review-plan.json`) and any hand-authored merge cards
(`<store>/.review-cards.py`) both describe one store's actual contents, so they
live in that store, beside `.knowledge.yml` and `.usage.jsonl`. Per-store rather
than global is the load-bearing part: a global path collides the moment there is
a second store, and merge decisions written for one corpus are meaningless
against another. That they also sit outside any repository — where no `git add
-f` can reach them — falls out of the same rule.

The only genuinely global file is `~/.config/knowledge/config.yml`, which names
the default store and nothing else.

## Before publishing

    cp scripts/scrub-patterns.example ~/.config/knowledge/scrub-patterns.txt
    $EDITOR ~/.config/knowledge/scrub-patterns.txt
    scripts/check-no-internal-data.sh

This was extracted from a working private store, so the leak risk is not someone
typing a secret — it is an illustrative example, a test fixture, or a code
comment quoting the real corpus. Those read as generic unless you know the
organisation, which is why a human skim is not a control. The gate has already
caught a generated deck carrying a container-registry name, GitHub App secret
names, an employee address and incident IDs.

The patterns live outside the repo, and that is not incidental. A filled-in
deny-list names your employer, its vendor stack, its ticket prefixes and its
cluster naming — committing it would make the gate the most revealing file in
the tree, which is the failure it exists to prevent. `scrub-patterns.example`
ships with placeholders; your real one stays in `~/.config/knowledge/`. Add a
pattern the moment you notice a leak; the list is the memory.

## Configuration

`.knowledge.yml`, found by walking up from the working directory. Resolution
order for the store:

    --store flag  →  KNOWLEDGE_DIR  →  nearest .knowledge.yml  →  ~/.config/knowledge/config.yml

The user-level fallback matters more than it looks: agents frequently run in
scratch directories that sit under no project at all, so cwd traversal alone
files facts into whichever directory the shell happened to be in.

**Settings resolve separately from the store, and the store owns them.** Once the
store is located, its own `.knowledge.yml` is the settings base, and whichever
config named it overlays on top. Without that rule a config that merely *points*
at a store merges alone, leaving scope vocabulary, thresholds and the entity
guard at their defaults — so `--scope <yours>` starts being rejected and the
guard goes inert, silently, in exactly the sessions that run outside the store's
own tree. Overrides still work: any key the pointing config sets wins.

This is what makes a marker file at the root of a source tree useful. Drop one at
`~/src/github.com/acme/` naming the store, and every session under every repo in
that tree files facts into it, whatever the global default happens to be.

`knowledge config` prints the store, the file that decided it, and the settings
chain in merge order, so an unexpected value can be traced to a file.

## Clones and store discovery

The store is found by walking up from the working directory, which means a clone
placed under a directory that already has a `.knowledge.yml` inherits that store —
including this repo's own checkout, if you keep it somewhere already covered by a
marker. That is the intended mechanism, but it surprises people once. `knowledge
config` prints the resolved store and the file that decided it.

## Requirements

Python ≥3.11. The script declares its own dependencies inline and is meant to be
run with `uv`. `qmd` is optional — if present it adds a semantic check to
`knowledge add`; if absent that check is skipped with a warning.

## Tests

    ./run-tests.sh

93 tests, weighted toward the failures that actually occurred while this was
built rather than toward line coverage:

- a tokenizer that kept `per-cluster` whole and so never matched a paraphrase
  written `per cluster` — this silently halved a duplicate cluster
- a malformed config degrading to defaults, silently relocating the store and
  silently disabling the entity guard
- the entity guard vetoing an edge, *and* not vetoing when one side merely lists
  several identifiers as examples (the case that would break real merges)
- `derive_id` colliding between two facts that open with the same words, which
  is why merges pass `--id` explicitly
- candidates never appearing in the fact set — the safety property of the
  two-tier design, asserted rather than assumed
- recall firing on generic vocabulary alone, and recall returning unvetted
  candidate bodies — the two ways unattended retrieval goes wrong
- the test suite itself reading the developer's real `~/.config/knowledge`:
  `tune --write` wrote thresholds derived from synthetic fixtures into a live
  config before an autouse fixture isolated it
- unlimited episode ingestion remaining untrusted and outside recall
- typed assertion fields surviving proposal/confirmation and graph projection
- repo/date filtering, external graph placement, and deterministic sweep state
  transitions from supported to refuted or unknown

Each of those was checked by mutation: reverting the fix makes the corresponding
test fail. A test that passes against broken code is not evidence.

## Coverage is uneven, on purpose

The 79 tests cover `bin/knowledge`. `review/` has one test, `test_keys.mjs`,
which drives the real page in headless Chrome over CDP — it needs a Chrome binary
and a running server, so it does not run in the normal suite and it is the part
most likely to rot. Treat the CLI as tested and the review UI as exercised
daily by one person, which is not the same thing.

## Status

Extracted from a working single-user store, so the schema and the review flow are
exercised daily, but only by one person against one corpus. The thresholds in
particular are properties of that corpus — run `knowledge tune`.

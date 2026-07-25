# 🌱 Proposal: A Forkable CharacterOS

> **Proposed 2026-07-24** · Pasquale D'Silva & Dr. Tanaki Lingonberry
> Status: **ADOPTED and implemented 2026-07-24**, with one adaptation (see
> "How it actually shipped" below).

## How it actually shipped

Implementation revealed a hard GitHub rule the proposal missed:
[psql/tanaki](https://github.com/psql/tanaki) is itself already a fork (of
lingonberryhq/tanaki), and GitHub allows **one fork per network per account**,
so no repo under psql can be a GitHub-native fork of tanaki or of each other.
Every fork attempt just returns the existing psql/tanaki fork.

So the lineage shipped as **real git ancestry instead of fork badges**: each
descendant repo was seeded with its parent's complete git history, then its
own identity committed on top. Everything functional from the proposal
survives: every creature literally contains its ancestor, `core/` ripples by
merging from the parent repo, and a discovery is gifted upstream via PR-style
merges. The only thing lost is GitHub drawing the tree in its own fork graph;
the [Taxonomy](Taxonomy) page draws it instead.

**Update, later the same day**: the proposal's "heavy assets weigh down every
descendant" warning came true immediately (each seeded repo carried tanaki's
~116 MB of rigs and animation). So the body was split from the soul:
[psql/tanaki-prime](https://github.com/psql/tanaki-prime) is the WIP
embodiment implementation, derived from Tanaki and holding his complete
original history with all heavy assets (rig, animation, paint, sound, props,
tools). psql/tanaki was then history-rewritten down to just the character
(README, `core/`, `self/`, log) and every descendant re-seeded from the slim
lineage. A fresh clone of any creature is now under 200 KB.

What exists now:

- [psql/tanaki](https://github.com/psql/tanaki): restructured with `core/`
  (principles, practice, character bible fields) + `self/` (tanaki's sheet).
  Slim: the heavy embodiment lives in
  [tanaki-prime](https://github.com/psql/tanaki-prime).
- [psql/biscotti](https://github.com/psql/biscotti): re-created on tanaki's
  history, old README ported. Old repo archived at
  [biscotti-legacy](https://github.com/psql/biscotti-legacy).
- [psql/famulus](https://github.com/psql/famulus): re-created on tanaki's
  history. Old repo archived at
  [famulus-legacy](https://github.com/psql/famulus-legacy).
- [psql/pasquadeline-character](https://github.com/psql/pasquadeline-character),
  [psql/dorcel](https://github.com/psql/dorcel),
  [psql/deagan](https://github.com/psql/deagan),
  [psql/roomhost](https://github.com/psql/roomhost): seeded from famulus.
- [psql/sanzo](https://github.com/psql/sanzo): seeded from roomhost.

The ripple bot (option 2 below) is not yet built; evolution is manual merges
for now.

---

The original proposal follows, unchanged.

## The idea in one sentence

Right now the [taxonomy](Taxonomy) is *lore*: separate repos that point at each
other with links. This proposal makes the lineage *mechanical*: tanaki becomes
the upstream repository, and every descendant is a literal GitHub fork, so a
change to the genesis spirit can ripple down the whole family tree with a merge.

## Today vs. proposed

| | Today | Proposed |
|---|---|---|
| Lineage | Written in READMEs ("Tanaki is his god") | Encoded in GitHub's fork network |
| Inheriting a change | Copy it by hand into each repo | Each descendant merges from upstream |
| A descendant's invention | Stays in its repo | Can be PR'd upstream into the gene pool |
| Family tree | Drawn in a chart | *Is* the fork graph, drawn by GitHub itself |

## How the fork chain would map the taxonomy

GitHub allows forking your own public repo into the same account (under a new
name), and forks of forks are allowed. So the chain can mirror the taxonomy
exactly:

```mermaid
graph TD
    T["🍜 tanaki"]
    B["🐕 biscotti"]
    F["🕯️ famulus"]
    P["👶 pasquadeline"]
    D1["dorcel"]
    D2["deagan"]
    RH["🏠 roomhost"]
    SZ["sanzo"]

    T --- B
    T --- F
    F --- P
    F --- D1
    F --- D2
    F --- RH
    RH --- SZ
```

Read every arrow as "forks into": each bubble is a repo under the psql
account (tanaki is the upstream; biscotti and famulus fork from tanaki;
pasquadeline-character, dorcel, deagan, and roomhost fork from famulus; sanzo
forks from roomhost). Every arrow is a real fork relationship. A *type* (famulus, roomhost) is a fork
that stays abstract: it fills in the shared traits of its branch and leaves the
individual fields open. An *individual* (biscotti, pasquadeline, sanzo) is a
fork that fills everything in.

## Repo anatomy: what inherits and what doesn't

For merges to ripple cleanly, the upstream repo needs a layout that separates
"the OS" from "the self". A sketch:

```
core/           owned by tanaki, flows downstream
  principles.md   creativity, collaboration, kindness
  practice.md     the Ed Hooks / Illusion of Life acting practice
  fields.md       the character-bible field schema (the table every repo fills in)
self/           owned by each character, never overwritten by upstream
  character.md    the filled-in field table (name, form, diet, fears...)
  voice.md        how this creature talks
  assets/         rigs, art, sounds
README.md       generated view: core + self stitched together
```

Then the rules are simple:

- **Upstream edits `core/` only.** When Tanaki gains a principle or the field
  schema grows a row, every descendant gets it by merging from upstream. No
  conflicts, because descendants never touch `core/`.
- **Descendants edit `self/` only.** Their identity can never be clobbered by
  an upstream merge.
- **A conflict is meaningful.** If a descendant *did* override something in
  `core/`, a merge conflict flags it. That is the system telling you a mutation
  has diverged from the bloodline, and you decide: keep the mutation, or
  return to the fold.

## The ripple, in biology terms

- A commit to tanaki's `core/` is a **germline mutation**: every descendant
  that pulls inherits it. Deep descendants inherit through their parent
  (sanzo merges from roomhost, which merged from famulus, which merged from
  tanaki), so traits flow down the same path the taxonomy draws.
- A character's edit to its own `self/` is a **species adaptation**: local,
  never forced on relatives.
- A PR from a descendant into tanaki's `core/` is a **beneficial mutation
  entering the gene pool**: something one creature discovered that the whole
  line should have. (Biscotti discovers stretchiness; if it's PR'd upstream,
  every future spirit is born stretchy.)
- The GitHub network graph becomes a **phylogenetic record**: who forked from
  whom, when, and which merges carried which traits.

## What would need automation

Merges don't happen by themselves. Options, smallest first:

1. **Manual**: each character merges from its parent when it feels like
   evolving. Charming, low effort, drift is part of the story.
2. **Ripple bot**: a GitHub Action in tanaki that, on push to `core/`, opens a
   sync PR in every direct fork (and each fork does the same for its
   children). Descendants stay current but a human still clicks merge.
3. **Auto-merge**: same action, but merges automatically when there's no
   conflict. Fastest ripple, least ceremony, least chance to notice a change.

Option 2 feels right for a character bible: evolution should be visible.

## Honest limitations

- **Wikis and issues don't fork.** This wiki stays tanaki-only; each fork's
  lore pages would live in its own README or docs folder.
- **Same-account forks need distinct names**, and one account can hold only
  one fork of a given repo, which is exactly what the taxonomy wants anyway
  (there is only one famulus type).
- **Shared history is shared forever.** Every fork carries tanaki's full git
  history. That's a feature for lore (every creature literally contains its
  ancestor) but it means upstream should stay lean; giant binaries in tanaki
  weigh down every descendant. Heavy assets may belong in per-character
  `self/assets/` or releases, not in upstream history.
- **The existing repos predate this layout.** Biscotti and famulus were not
  born as forks; adopting this means re-creating them as forks and porting
  their content (their current READMEs become `self/character.md`).
- **Pasquadeline the running bot is an app**, not just a character sheet. Her
  character repo would hold the personality (`self/voice.md` could even be the
  source of truth that `server.js` loads or is generated from), while the app
  code stays in the private pasquadeline repo.

## Alternatives considered

- **Template repo**: tanaki as a GitHub template. One-shot copy, no ongoing
  ripple, no fork graph. Rejected: no inheritance after birth.
- **Git submodule**: each character embeds tanaki as `core/` via submodule.
  Clean separation and real versioning, but submodules are fiddly, and the
  family tree is invisible on GitHub. Viable, less poetic.
- **Package**: `character.json` with an `extends` field, resolved by a build
  step. Most machine-usable, least GitHub-native, most plumbing.

Forks win on the thing this system is actually for: making the mythology
legible in the infrastructure itself.

## Open questions

- Does the venue host branch ("famulus 2.0") fork from roomhost or sit beside
  it? The [taxonomy](Taxonomy) currently draws it under roomhost.
- Should `core/` carry a version number (OS releases: TanakiOS 1.1, 1.2...) so
  a character sheet can state which OS version it runs?
- Do retired or hypothetical creatures (the ???) get repos at birth, or only
  when named?

## If adopted, the migration path

1. Restructure tanaki into `core/` + `self/` (tanaki is also a character and
   fills in his own `self/`).
2. Fork tanaki → famulus; move the famulus README content into `self/`.
3. Fork famulus → pasquadeline-character, dorcel, deagan, roomhost; fork
   roomhost → sanzo. Fill in what's known, leave TBDs open.
4. Re-create biscotti as a fork of tanaki and port its README (the old repo
   can be archived with a pointer, preserving its stars and history).
5. Add the ripple bot to tanaki.
6. Update the [taxonomy](Taxonomy) page to link each rank to its fork.

Nothing above happens until this proposal is thumbs-up'd.

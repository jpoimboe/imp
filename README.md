<p align="center">
  <img src="docs/images/imp-logo.svg" alt="imp terminal splash with pixel-art mascot and prompt" width="640">
</p>

# imp

<p>
  <img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT">
  <img src="https://img.shields.io/badge/python-3.11%2B-blue" alt="Python 3.11+">
  <img src="https://img.shields.io/badge/status-pre--release-orange" alt="Status: pre-release">
</p>

imp is a workflow engine for coding agents.

This project is my attempt at bringing some order to the chaos that is LLM
coding, with the idea of making it more like a structured development process
rather than ad-hoc chat sessions.

Imp supports custom workflows, though much of the below describes the default
workflow.  Feel free to create your own workflow to suit your needs.

With imp, a change is called a **quest**.  With the default workflow, a quest
starts with a human interview, then automatically moves through spec, planning,
implementation, review, testing, integration, and merge.

## Design goals

- generate maintainable code by using prompts that prioritize clean code,
  adversarial reviews, logically separated commits, and a *lot* of unit tests
- protect the human's time and attention by interviewing upfront and automating
  the rest (including merge) where possible
- workflow agnostic, though it ships "batteries included" with a default workflow
- full logging of all conversations and agent work, making it possible to "imp
  blame" to find the original conversation associated with a given line of code
- for a given quest, track the lifecycle from backlog, interview, spec, plan,
  code, review, test, integration, and merge
- parallel feature development (multiple quests running at once for the same
  project)
- context management: each step starts with fresh context; intra-step
  communication happens via files and handoff messages

After the initial bootstrap, imp has been developed by running imp on itself.
This repo has over 1,000 merged quests and 15,000 tests.

The overabundance of tests created by the default workflow would be a nightmare
for humans to manage (you can't sneeze without turning the suite red) but
that's actually a good thing for pure LLM-written projects as it keeps the
agents honest.

It currently works with Claude/Codex CLI or API backends. Local models aren’t
supported yet (but will be easy to add).

## Examples

With the [default workflow](#default-workflow), a quest typically takes under
an hour (of imp's time, not yours) and ~1% of a weekly Claude Ultra quota.
See [Token costs](#token-costs) below.

Here are some recent real-world examples of imp running on its own code base.

### Adding a feature

*[Edited for brevity.  Full transcript [here](docs/examples/seru99.md).]*

```console
$ imp new "add a --json flag to imp list"
seru99 · new

  [imp splash screen]

> add a --json flag to imp list

• The first decision is the overall shape. My recommendation is a flat JSON
  array, one object per quest, each tagged with a zone. It keeps the same order
  as the text board, and the filters only change which rows appear.

  The alternative is an object keyed by section, like {"active": [...],
  "backlog": [...], "history": [...]}. That matches the on-screen layout more
  closely. The cost is that scripts have to join the sections back together to
  filter by status or date, and a filter like --merged would leave empty keys
  behind.

  Should we go with the flat array tagged by zone?

> ok

  [remaining interview and approvals omitted]

  [spec]                       ✓  (1 round of review)
  [plan]                       ✓  (1 round of review)
  [implementation]             ✓  (each commit reviewed individually)
  [full test suite]            ✓
  [final code review]          ✓
  [integration]                ✓

Merged seru99 into master.
```
Mid-run screenshot:

<p align="center">
  <img src="docs/images/hero-run.png" alt="imp mid-run: the live status bar shows the quest, phase, plan and task counters, model, and context gauge, above a coder subagent's own gauge">
</p>

<p align="center">
  <em>Mid-flight: task 3 of 4, with a <code>coder</code> subagent working under a context budget.</em>
</p>


Stats:
- 34m runtime
- human input: 1 opening prompt, 4 approvals
- 5 commits, 9 files, +341/-38
- 14 new tests
- 0.9% of a weekly Claude Ultra quota

The run produced five logically separated commits:

```console
$ git log --oneline --reverse --no-merges --grep='Quest: seru99'
72c65ca6 list: name every --since keyword in the error
b6291026 list: split the board gather stage from text rendering
0e2473cb list: add --json
c9d433fe docs: document imp list --json
09e59f13 docs: list completed quests in the README imp list example
```

Full quest log and quota summary: [`docs/examples/seru99.md`](docs/examples/seru99.md)

### Fixing a bug

I asked imp to debug an issue by running `imp chat "why did kelu74 fail"`.

imp read the earlier quest's event log and traced the crash to an event
generator that was still open when Codex was re-prompted. It fixed the race,
turned its reproducer into a regression test, and improved futured debugging by
adding tracebacks to `imp log --full` for unclassified provider errors.

Stats:
- 1h 3m runtime
- human input: 1 opening prompt, 5 approvals
- 3 commits, 15 files, +325/-85
- 9 new tests, including a regression test that reproduces the crash against a
  fake codex executable
- 0.9% of a weekly Claude Ultra quota

The run produced three commits:

```console
$ git log --oneline --reverse --no-merges --grep='Quest: vida80'
62b972f7 agents: close per-turn event generators before re-prompting
93be0593 providers: record a traceback tail on unknown provider errors
1b66a556 cli: show error tracebacks in imp log --full
```

Full quest log and quota summary: [`docs/examples/vida80.md`](docs/examples/vida80.md)

## Token costs

The above [examples](#examples) took 30-60 minutes of clock time.  The
[default workflow](#default-workflow) can be quite a bit more heavyweight than
a typical Claude session.  Most of the time and tokens go towards design and
planning (through multiple rounds of review), before any code is written.  That
up-front effort makes the code less buggy, more maintainable, and more likely
to meet the user's expectations, with fewer "surprises".

Quality isn't cheap.  When using the default workflow, **a Claude Max or Ultra
(or ChatGPT Pro) subscription is recommended.**  Subscriptions are *much*
cheaper per token than API billing.  With Anthropic API billing, the `--json`
feature above would have cost ~$9, and the bug fix (including debugging)
would have cost ~$15.

The example runs each cost about ~1% of my weekly Claude Ultra window.  That
means *roughly* 100 quests per week for a single subscription.

Multiple quests can run in parallel on the same project.  I often have 3-5
quests running at the same time, batching my "human input" at the beginning and
then just let them run unattended for a few hours (or overnight).

If you want to use fewer resources for a given project or quest, you can create
your own workflow YAML file.  However, from my experience the overhead of the
default workflow is well worth the cost for developing a maintainable project
with decent code.

## Where it fits

This might *not* be useful for something like my $DAYJOB (Linux kernel) where
unit tests are lacking and human review is a major part of the workflow, but
I've been using it on a wide variety of other personal projects (some even
non-code-related) and it seems to work quite well.

## Error handling and safety

- pauses a quest after excessive token use, repeated review failures, or
  agent-reported errors
- flaky or unrelated test failures are noted and reported to you at the merge
  gate, where they can be deferred to a backlog quest or ignored
- all agent activity is logged and can be audited
- imp can ping you on [Telegram](docs/guide/remote-control.md) if your
  attention is needed, where you can reply directly
- if there are no open issues for you to decide on, it auto-merges to your
  integration branch (this default is configurable)
- imp doesn't push to or fetch from any git remotes; you are free to push the
  quest-specific branch, or create your own PR on GitHub; forge integration is
  planned

## Try it

imp needs Git, Python 3.11+, and `uv`.

For automatic sandboxing (currently Linux-only), it also needs
[bubblewrap](https://github.com/containers/bubblewrap), and util-linux 2.38+
(`nsenter`, `unshare`).

Login to your `claude` CLI (or `codex`) and ensure they're in your path.  Or to
use provider APIs, export `ANTHROPIC_API_KEY` or `OPENAI_API_KEY`.  imp has a
pluggable provider backend but local models are not yet supported.

### Install

```bash
uv tool install git+https://github.com/jpoimboe/imp
```

Or install from a local clone:

```bash
git clone https://github.com/jpoimboe/imp && cd imp
uv tool install .
```

Working on imp itself? Install with `uv tool install --editable .` instead, so changes merged in your checkout take effect without reinstalling.

### New project

```bash
mkdir /path/to/my-new-app
cd /path/to/my-new-app

# imp init does the following:
#  - create imp/config.yaml and imp/memory scaffolds
#  - add .imp/ to .gitignore
#  - git init (if needed) && git commit
#  - bootstrap ~/.imp/config.yaml (providers, theme)
imp init

# create the initial quest and start the interview
# (quest state is persisted in ~/.imp/projects/my-new-app)
imp new "build a local-first task tracker with a web UI"
```

After creating and initializing the repository with `imp init`, `imp new`
starts the interview.  It asks questions, proposes options, pushes on
tradeoffs, searches the web, and does experiments as needed.

When the design is settled, it creates a git worktree and starts the autonomous
run.  You can pause it at any time with Ctrl-D for resuming later with `imp
resume`, or interrupt at any time with Ctrl-C to send an agent in a different
direction.

### Existing project

Just run `imp init` and `imp new` from an existing git checkout.

```bash
cd /path/to/my-existing-app

# imp init does the following:
#  - create imp/config.yaml and imp/memory scaffolds
#  - add .imp/ to .gitignore
#  - git init (if needed) && git commit
#  - bootstrap ~/.imp/config.yaml (providers, theme)
imp init

# create the initial quest and start the interview
# (quest state is persisted in ~/.imp/projects/my-existing-app)
imp new "add rate limiting to the public API"
```

### Disabling auto-merge

To approve every merge by hand, put the following in `imp/config.yaml`:

```yaml
vars:
  auto_merge: false
```

imp will then stop and ask before merging.  You can then approve, send it back
for rework, open related backlog quests for followups, or pause it
indefinitely.  Pass `--var auto_merge=false` to `imp new` to do so for a single
quest.

### Chat

If you want to ask imp questions about your code base, about another quest, or
about imp itself, you can run `imp chat` rather than `imp new`.  If the
conversation leads to the need for a code change, it can convert itself into a
proper quest.

## Quests

A *quest* represents a unit of work, from the opening intent to the final
merge: kind of like a pull request that starts at the idea instead of the
finished diff.

After the initial interview, the quest "goes live", with its own worktree,
artifacts, and event log.  Prompts, responses, and tool outputs are logged
alongside decisions, test runs, and gate outcomes.  State is rebuilt from the
log rather than held only in memory, so an interrupted run can be resumed in
the middle of a step.

When the quest finishes, its conversation and artifacts are archived and remain
searchable.  Quests can be interacted with via the CLI:

```bash
imp list                         # active work, drafts, and backlog
imp show <id>                    # intent, status, timing, result, and run ledger
imp log <id>                     # readable story of the run
imp log --summary <id>           # per-step ledger of time, tokens, and quota
imp search "rate limit"          # active, backlog, and history quests
```

Every commit log produced by the default workflow carries a `Quest: <id>`
trailer.  That makes it possible to associate every line of code with the
quest and conversation that created it:

```bash
git blame path/to/file
git log -1 --format='%(trailers:key=Quest,valueonly)' <commit>
imp log <quest-id>
```

You can also see all in-progress, backlog, and completed quests:

```console
$ imp list
ID      TITLE                                                  STATUS    UPDATED
fego87  README that shows imp working                          running   0s

backlog:
jara67  Revisit migrating codex to the official app-server S…  backlog   10d
timo83  Make test_cmd_slow false skip the slow gate            backlog   36d
jiro48  Restore archived-row titles and intents under the sa…  backlog   36d
  … 15 rows elided …

completed:
seru99  JSON output for imp list                               merged    2h
gepa93  Wire the completion nudge into codex live tests        merged    10h
sobi11  Adopt filelock 4.0                                     merged    10h
vuka12  Cut redundant review ceremony                          merged    10h
  … 867 rows elided …
```

And full fast search is supported:

```console
$ imp search "merge queue"
433 matches for "merge queue"

vuka12 · Cut redundant review ceremony · completed · 10h
  … "wait-for-head": "waiting in merge queue", "reconciler": "resol …
  … body). _IR_SIG = "HEAD of the merge queue" def _prompt_carries_ir(**kw …

fesa14 · Wait for dependencies outside the provider call · completed · 6d
  … ** for the next quest in the **merge queue**, i.e. the next quest waiting …
  … acquire step, not yet head in merge queue → `raise AwaitingUserInput()` …
  … thing that happens when in the merge queue (and what happens today for cr …
  … +3 more

gevu23 · Resume without replaying the integrate phase · completed · 10d
  … aml # ── integrate: the FIFO merge queue (base lock from wait-for-head) …
  … lane label: waiting in merge queue rules: - {el …
  … y:1290–1293`), enqueues in the merge queue, waits until head, then **mark …
  … +8 more
```

## Default workflow

imp runs workflows, each of which consists of a YAML file and agent markdown
files.  The default "batteries included" workflow can be found [here](src/imp/assets/workflows/default/workflow.yaml).

```mermaid
flowchart LR
  intent([intent]) --> interview[interview]
  interview --> spec[spec]
  spec --> plan[plan]
  plan --> implement[implement]
  implement --> converge[converge]
  converge --> integrate[integrate]
  integrate --> merged([merged])
  spec -. review .-> spec
  plan -. review .-> plan
  implement -. test or review failure .-> implement
  implement -. next plan .-> plan
  converge -. gap found .-> plan
  integrate -. rework .-> plan
```

## Isolation and sandboxing

Each live quest runs in a separate git worktree, which enables parallel runs,
but is not a proper isolation boundary.

To achieve that, imp runs agent shell commands under bubblewrap, in separate
user, IPC, and UTS namespaces.  The filesystem is read-only outside an explicit
writable set; credentials are replaced with empty mounts; and shared Git escape
paths such as hooks, config, the index, and refs outside the quest's namespace
are remounted read-only.

Network access is allowed by default; set `sandbox.network: false` to disable it.
File-editing tools enforce the same path policy in-process, so the kernel-level
guarantee applies to shell commands.

## Status and contributing

imp is pre-release.

See [Architecture](docs/internals/architecture.md) for an overview of the engine
and bundled workflows.

Issues and pull requests are welcome.  To work on imp itself, clone the repo and
run `make sync-env` for a `.venv` matching `uv.lock`, then `make check` before
opening a pull request.

## License and trademarks

imp is released under the [MIT License](LICENSE).  The imp name, the imp
logo, and the slogan "mischief, at your command." are trademarks of Josh
Poimboeuf; see [TRADEMARKS.md](TRADEMARKS.md) for how you can use them.

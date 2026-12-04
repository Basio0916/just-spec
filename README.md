# Just Spec

[日本語版はこちら / Japanese](./README.ja.md)

**Just the spec — that's all your agent needs.**

Just Spec has no plan and no task list. It settles a single spec with you in conversation, and everything after that — the implementation, its tests, the review — follows from that spec. That is how the name reads: *just the spec*.

It does this with two commands. `/just-spec:spec` works out with you what must be true and writes it down as a behavioral contract a teammate can review before anything is built. `/just-spec:impl` builds against that contract and records which test confirmed which acceptance criterion. For a long run nobody watches, the same spec is a completion condition for Claude Code's `/goal`.

The spec comes out of a disciplined conversation rather than a template:

- The only questions that reach you are decisions that can change whether the implementation is correct, and decisions that would be expensive to overturn later. A question is not skipped just because the answer looks settled.
- Expensive branches arrive as options with a recommendation, each with its upside and downside, so answering is a choice rather than an essay.
- Every item shows where it came from: stated in the request, decided by a named person (`👦`), or inferred (`🤖`). A reviewer who was not in the conversation can tell a decision from a guess.
- A decision the person answering should not make alone is put on hold instead of guessed at. The spec is blocked until someone answers it.
- A hard-to-reverse choice is recorded together with the option that was rejected and the reason for choosing against it — the part code never shows.
- The rules of the run are written into the spec itself: evidence saved per acceptance criterion, and a stop with a question instead of a completion when a criterion turns out to be unsatisfiable.

Review the finished spec, run `/just-spec:impl`, and the run ends with evidence for every acceptance criterion.

```text
Request
   ↓
/just-spec:spec        ← material ambiguity is decided here
   ↓
Behavioral Contract    ← reviewed here, before anything is built
   ↓
/just-spec:impl        ← implements and verifies against the contract
   ↓
Implementation + AC Evidence
```

What follows from that:

- **The spec is both the output of the conversation and the input to the implementation.** A reviewer reads it and so does the run, so its acceptance criteria have to be checkable from what the run reports.
- **Implementation is one bounded run.** A spec is cut to one coherent outcome, so `/just-spec:impl` is expected to finish in a single session. A spec that does not fit one run was cut too large. For a long run nobody watches, the same spec can be handed to Claude Code's `/goal`.
- **Done means the contract is satisfied, not that a plan was executed.** The acceptance criteria are the detectors; the run reports evidence for each one, and partial satisfaction is not completion.
- **The spec has two readers.** The person who answers decides: Just Spec brings each material decision with options and a recommendation, and they choose. A teammate who was not in the conversation reviews: the spec shows who decided what, what the request asked for, and what is still open, so they can look for what is missing.

## The Commands

Just Spec exposes two skills.

### `/just-spec:spec`

Creates a Behavioral Contract from your request and the existing codebase.

```text
/just-spec:spec <change request>
```

Just Spec does not ask questions that can reasonably be answered from the codebase, existing behavior, or established conventions.

It asks about **material ambiguity** — decisions that can change whether the implementation is correct, and decisions that would be expensive to overturn later:

- User-visible behavior
- Public or shared contracts
- Authorization
- Data retention
- Backward compatibility
- Destructive behavior
- Business policy
- Hard-to-reverse implementation choices such as transaction boundaries, event publication, concurrency control, cache coherence, and schema design

That last group matters because nothing externally observable distinguishes the options today. The cost arrives later, when the choice has to be undone.

A decision is also not skipped just because a conventional default exists. List sort order, whether a date comes from the business current date or the real clock, tie-breaking, rounding — they look settled and still change what people see. The run does not ask, so an inferred default never reaches the person who reviewed the spec.

Questions arrive one at a time, as a selection with a recommendation. When several options are genuinely defensible, you also get each option's upside and downside and the reason behind the recommendation, so answering is a choice rather than an essay.

```text
Lending is blocked by two rules: an overdue loan, and the per-member limit
on books out at once. Which one does the refusal name when both apply?

  A. Append the limit check to the end of the existing order
     + Today's messages stay as they are; the diff is one branch.
     − A member who is both overdue and at the limit is told to return one
       more book, returns it, and is then told about the overdue loan.
  B. Check the overdue loan first
     + The first message names the blocker that has to be cleared anyway.
     − The existing order changes, so the messages members at the limit
       see today have to be re-checked.

Recommended: B. Being at the limit clears by returning any book. Being
overdue clears only by returning the overdue book, so it outlives A's
advice and the member comes back to a second refusal.

❯ 1. Overdue first (recommended)
     Name the overdue loan; check the limit only when nothing is overdue.
  2. Limit appended last
     Keep today's order and add the limit check at the end.
```

After every answer, Just Spec reevaluates the remaining ambiguities instead of following a predefined questionnaire. There is no fixed question limit.

Specs are split based on cohesive goals and independently verifiable outcomes, not on the number of questions or technical layers.

The resulting spec is stored at:

```text
.just-spec/specs/<slug>.md
```

### Reading a Spec

Three kinds of content live in a spec, and each item shows which kind it is:

```text
- **R1:** (S1) A signed-in user can request deletion of their own account.
- **R2:** 👦 (D1) A deletion request schedules permanent deletion after 14 days.
- **R4:** 🤖 Deletion is rejected while a payout is still pending.
```

- An unmarked item is stated in the source request. `(S1)` points at the source, listed under Context.
- `👦` means a human decided this during the interview. `(D1)` points at the decision, which records who decided, the option that was rejected, and why.
- `🤖` means Just Spec inferred this item from the codebase and nobody decided it.

Acceptance criteria carry no mark. Each one cites the requirements it verifies, such as `(R1, R3)`, so a requirement with no acceptance criterion is visible, and so is an acceptance criterion nobody asked for.

### Putting a question on hold

Every material question includes a hold option, for a decision the person answering cannot or should not make alone. The interview continues with the questions that do not depend on it. The held question is written into the spec's Open Questions with its options, their upsides and downsides, and the recommendation, so someone who was not there can answer it. The spec's `status` becomes `blocked`, the items that depend on the question stay undecided, and no line to run is offered.

To answer later, pass the spec path back:

```text
/just-spec:spec .just-spec/specs/<slug>.md
```

Only the held questions are asked again.

### Team conventions

Some decisions are the same for every spec in a codebase: how lists are sorted, which clock a date comes from, how amounts are rounded. Write them once in `.just-spec/conventions.md`. Just Spec reads the file when it exists and does not ask about what it settles. The file is yours to edit; Just Spec never writes to it.

### `/just-spec:impl`

Implements a spec and verifies it.

```text
/just-spec:impl .just-spec/specs/<slug>.md
```

When the spec is ready, `/just-spec:spec` ends by handing you this line. The run reads the spec itself and follows its Completion section: every acceptance criterion `PASS` with executed evidence, expected results taken from the contract and never from the code, and a stop with a question when an acceptance criterion cannot be satisfied or keeps failing. The command has no iteration rules of its own.

```text
Behavioral Contract
      │
      ├──────────────▶ Implementation
      │
      └──────────────▶ Verification
                              │
                              ▼
                         AC Evidence
```

The model may plan internally as needed, but the implementation plan remains ephemeral. No plan and no task list are produced.

It does not run every spec:

- a `ready` spec, or a `partial` one from an earlier run, is implemented;
- a `blocked` spec is not, and you get the list of its held questions;
- a `verified` spec is not, until `/just-spec:spec` updates it and makes it `ready` again.

If the run finds that the contract is silent on something that changes correctness, it stops and brings the question back to `/just-spec:spec`. It does not guess, even though you are there to ask: the decision belongs in the spec, where a reviewer will see it.

#### The evidence file

The run ends by writing the per-AC evidence table to `.just-spec/evidence/<slug>.md`:

```text
| AC | Result | Test | Command | Observed |
|---|---|---|---|---|
| AC1 | PASS | loan.test.ts › names the overdue loan when both rules block | npm test -- loan | passed |
| AC2 | PASS | loan.test.ts › checks the limit only when nothing is overdue | npm test -- loan | passed |
| AC3 | PASS | loan.test.ts (whole file) | npm test -- loan | 41 passed, 0 failed |
| AC4 | PASS | checked in the browser | npm run dev | a member who is overdue and at the limit is shown "Return the overdue book" |
```

Each row names the test that checked the acceptance criterion, the command that ran it, and what it printed.

#### Long or unattended runs

For a run you do not want to sit with, hand the same spec to Claude Code's `/goal`. Its evaluator checks the condition after every turn and the session continues until it holds. The spec's Completion section carries the same rules into that run, including the evidence file.

```text
/goal Implement the spec at .just-spec/specs/<slug>.md. Done only when: you have read it; every AC in it is PASS with executed evidence; you reported a per-AC evidence table (AC / result / evidence); no Constraint is violated. Partial satisfaction is not done. If an AC is unsatisfiable or keeps failing, do not complete: report the conflict, what you tried, and the question the human must decide, then stop. Stop after 10 turns even if not done: do not declare completion; report which ACs are PASS, which are not and why, and a summary of what you did, then stop.
```

The 10-turn cap in the condition is a runaway guard, not a target: a complete spec normally finishes in far fewer turns. If the cap fires, suspect the spec and start from the unmet ACs the run reported.

#### Where `/just-spec:build` went, and why `impl` exists

Version 0.7.0 removed an earlier `build` command and handed execution to `/goal` alone. `/just-spec:impl` brings a command back for a different reason: once specs are cut to one coherent outcome, most of them are implemented in one attended pass, and a loop is more than they need. `/goal` remains the tool for the runs that do need one.

## Installation

Add the marketplace in Claude Code:

```text
/plugin marketplace add Basio0916/just-spec
```

Install Just Spec:

```text
/plugin install just-spec@just-spec
```

Reload plugins if necessary:

```text
/reload-plugins
```

## Usage

Create a spec:

```text
/just-spec:spec Add account deletion with a 14-day recovery window
```

If there is material ambiguity, Just Spec asks only the questions required to make the behavior unambiguous.

Review the spec. When it is ready, Just Spec prints the line that implements it:

```text
/just-spec:impl .just-spec/specs/account-deletion.md
```

The run finishes with an implementation summary and evidence for each Acceptance Criterion, saved to `.just-spec/evidence/account-deletion.md`.

## Using Just Spec in a Team

**Review the spec before the implementation.** Open a pull request that contains only the spec, and review it before anything is built. This is the main path: a mismatch found here costs one edit to one file. Reviewing the spec in the same pull request as the code also works; read the spec first, then the code against it.

**Read for what is missing.** A missing acceptance criterion produces no failing test and no finding later, so it can only be caught here. Read in this order:

1. `👦` items — who decided, what was rejected, and whether you agree.
2. `🤖` items — nobody decided these.
3. Out of Scope — nothing you expected is listed there.
4. Sources against Requirements — every behavior the source asks for is a Requirement or an Out of Scope item.
5. Requirements against Acceptance Criteria — every Requirement is cited by an AC that would fail if it were broken.

**Review the code against the evidence.** The pull request with the implementation also contains `.just-spec/evidence/<slug>.md`. Open it next to the spec: for each acceptance criterion it names the test that checked it. Read that test and ask whether it would fail if the criterion were broken. An acceptance criterion whose row is not `PASS`, or whose test does not exercise it, is the finding.

**Fix the spec first.** When review finds that the behavior is not what was wanted, change the spec and then the implementation. Correcting only the code leaves the two disagreeing.

[docs/REVIEW.md](./docs/REVIEW.md) has the full guide for reviewers.

## What Just Spec Persists

Just Spec keeps only the contract needed to decide whether the implementation is correct:

```text
Goal
Requirements
Acceptance Criteria
Material Decisions
Constraints
Out of Scope
```

There is no design document, implementation plan, task breakdown, or test plan. That is a consequence of where review happens rather than a goal in itself: every additional artifact is another place your attention has to go.

The model decides how to implement the change from the current codebase at implementation time.

One more file is written when a spec is implemented: `.just-spec/evidence/<slug>.md`, the per-AC evidence table. It is a record of a run, not a plan or a design, and it is overwritten when the spec is run again.

## Principles

### Persistent What, Ephemeral How

Persist **what must be true**.

Let the model decide **how to make it true** from the current state of the codebase.

File-by-file implementation plans and task sequences become stale quickly. Behavioral contracts tend to remain useful even when the implementation changes.

Implementation steps stay ephemeral. The reasoning behind a hard-to-reverse choice does not: it is recorded as a Material Decision, together with the option that was rejected. Code shows what was chosen. It never shows what was rejected, or why.

### Resolve Material Ambiguity, Not Implementation Detail

Humans should decide things that materially affect correctness, or that would be costly to reverse.

Reversible implementation choices — class names, file placement, helper structure, internal abstractions — are left to the model.

### Behavior Compliance, Not Plan Compliance

Completion is not:

> Did we execute every step in the plan?

Completion is:

> Does the implementation satisfy the Acceptance Criteria?

Just Spec verifies behavior against the contract and reports evidence for each AC.

### Tests Come From the Contract, Not the Implementation

Just Spec does not require Test First, TDD, or Red-Green-Refactor.

The important constraint is not **when** tests are written. It is **where their expected behavior comes from**.

```text
              ┌── Implementation
Spec / AC ────┤
              └── Tests
```

Implementation and verification should both be derived from the same Behavioral Contract.

Tests should verify observable behavior through stable boundaries rather than mirror private implementation details.

## What This Does Not Catch

Tests are detectors for a contract. They can show that an implementation is faithful to the acceptance criteria. They cannot show that an acceptance criterion is missing.

A missing contract produces no failing test, no error, and no review finding. It looks exactly like success. The only place it can be caught is the spec, while you are reading it.

That is the bet this workflow makes, and it is why spec review is the one review Just Spec asks for before implementation. Everything else is arranged so that you still have the attention left to do it.

The evidence has a blind spot of the same shape. Nothing checks whether the evidence table is honest: `/goal`'s evaluator judges a run from what the run wrote into the conversation, and the evidence file is written by the same run it describes. A `PASS` recorded for a check that was never executed reads exactly like one that was. That is why code review reads the test behind each row, not only the row.

## Just Spec and Plan Mode

Plan Mode is a permission mode: Claude Code investigates and proposes before it is allowed to edit, and you approve the proposal.

Just Spec is not a permission mode, and the difference is not one of capability. It is a difference in artifact protocol — what gets persisted, what you are asked, and what counts as done.

| | Plan Mode | Just Spec |
|---|---|---|
| What persists | The approved plan, for as long as you keep it | A behavioral contract committed to the repository |
| What you are asked | To approve an implementation approach before editing begins | To decide material ambiguity, offered as options with a recommendation |
| What "done" means | Whatever you judge it to be, as usual | Evidence that every Acceptance Criterion is satisfied |

The two compose. Plan Mode governs when Claude Code may edit; Just Spec governs what the change has to satisfy.

Detailed planning remains valuable for large migrations, complex parallel execution, or changes where coordination itself is the hard problem.

## When Not to Use Just Spec

Just Spec is not trying to be the right workflow for every kind of development. Deciding whether it fits is your call, not the tool's — it will not refuse a request. These are the cases where a more rigorous planning and review process tends to be a better fit:

- Large-scale migrations
- Multi-agent parallel development
- Security-critical changes
- Complex architectural changes
- Work requiring strong audit or approval processes

Unattended execution is not on that list. A spec can be handed to `/goal` as it is, and what decides whether that goes well is whether the spec is complete enough to be executed without asking you anything mid-run. Just Spec holds every spec to that bar, including the ones you run yourself with `/just-spec:impl`. That is why the spec phase asks about decisions that have a plausible default, and why acceptance criteria for screen behavior say which output they are checked in.

Just Spec does not argue that those workflows are unnecessary. It explores a narrower question:

> **Is one contract, settled in conversation, enough to implement from, verify against, and review?**

## Status

Just Spec is currently experimental.

It deliberately exposes two commands:

```text
/just-spec:spec
/just-spec:impl
```

The goal is not to add more workflow. The goal is to keep human attention on the one document where spending it changes the outcome, and to make the rest — implementation and its evidence — follow from that document.

## License

MIT

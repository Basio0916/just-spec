---
name: impl
description: Implement a ready Just Spec and verify it against its acceptance criteria, leaving a per-AC evidence file. Use explicitly with the path of a spec written by /just-spec:spec.
disable-model-invocation: true
argument-hint: <path of a ready spec>
---

# Just Spec: Impl

Input: `$ARGUMENTS`

Implement the spec at that path in this session, verify every acceptance criterion against the contract, and leave the evidence where a code reviewer can read it.

A spec is cut to one coherent outcome, so this is one bounded run. The spec carries the rules of the run in its Completion section; this skill adds none of its own.

## Principles

- Follow the spec's Completion section. It defines done, where expected results come from, and when to stop. There is no iteration rule, attempt limit, or stop condition here.
- Tests come from the contract, not the implementation. Verification is contract-derived: expected results come from the ACs, Requirements, and Decisions, never from the code you just wrote or the output it printed.
- The spec is the contract and you do not change what it requires. Its Requirements, ACs, Decisions, and Constraints are edited only by `/just-spec:spec`.
- Plan in your head. Do not create `design.md`, `plan.md`, `tasks.md`, `test-plan.md`, a task list, or implementation steps as files. Do not invoke subagents.
- How to build it is yours to decide from the codebase: names, file placement, helper shape, test placement. Do not ask about those.

## Workflow

### 1. Read the spec and check that it can be run

Read the spec at the given path, its `overview.md` when it sits in an initiative directory, and `.just-spec/conventions.md` when it exists.

Then check its `status`:

- `ready` or `partial` — implement it.
- `blocked`, or Open Questions is anything other than `None` — do not implement. Report that the spec has questions on hold, list them, and say that `/just-spec:spec <spec-path>` resumes them. Stop.
- `verified` — do not implement. Report that every AC was already verified and that updating the spec through `/just-spec:spec` makes it ready again. Stop.

Items written as `(Q#) undecided` are not part of the contract. A spec that still has them is blocked whatever its `status` says.

### 2. Implement and verify

Read the nearest relevant code and tests, then implement the Requirements.

Verify each AC through the boundary it names—a public interface, a stable domain boundary, observable state, or for a screen AC the output it says the result is checked in. Run the checks. A check that was not executed is never `PASS`.

When an AC fails, fix the implementation and run the check again. The Completion section says when to stop instead: an AC that cannot be satisfied without violating another AC or a Constraint, or one that keeps failing.

### 3. When the contract has a gap

If you find that the spec is silent on something that changes whether the implementation is correct, or that two of its statements contradict each other, never fill it with a guess and never pick the answer the current code happens to give.

Stop implementing. Report what you found, the options you see, and which Requirement or AC it touches, framed as a question to take back to `/just-spec:spec`. The human is present in this run, but the decision belongs in the spec, where a reviewer will see it.

A choice that does not change observable behavior and is easy to reverse is not a gap. Decide it and continue.

### 4. Write the evidence file

Save the per-AC evidence table to `.just-spec/evidence/<slug>.md`, where `<slug>` is the spec's slug. Overwrite the file when it exists; git keeps the history.

```markdown
# Evidence: <spec title>

- Spec: <spec-path>
- Run: <YYYY-MM-DD>

| AC | Result | Test | Command | Observed |
|---|---|---|---|---|
| AC1 | PASS | <test file> › <test name> | <command that was run> | <what it printed, in brief> |
| AC2 | FAIL | <test file> › <test name> | <command that was run> | <what it printed, in brief> |
```

One row per AC, in the spec's order. `Test` names the file and the test so a reviewer can open it. When an AC was checked by something other than a test, name what was run. Write `NOT RUN` for a check you could not execute, with the reason under Observed.

### 5. Close the run

Set the spec's `status` to `verified` when every AC is `PASS`, and to `partial` otherwise.

Report:

- what changed, in a few lines;
- the evidence table, as written to the file;
- the path of the evidence file; and
- anything the human must decide, when the run stopped short.

Do not commit, push, or open a pull request unless asked.

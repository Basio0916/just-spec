---
name: spec
description: Create or update a lean behavioral contract from a change request, issue, or document, and hand it to Claude Code's /goal. Use explicitly when behavior must be clarified before implementation.
disable-model-invocation: true
argument-hint: <change request, issue, source document, or path of a blocked spec>
---

# Just Spec: Spec

Input: `$ARGUMENTS`

Create the smallest behavioral contract that makes the request implementable and verifiable, then hand it to `/goal`. Persist **what must be true**; leave **how to implement it** ephemeral.

The spec has two readers: the human who answers your questions, and a reviewer who was not in the conversation. Write it so the reviewer can tell who decided what, what the source request asked for, and what is still undecided.

## Principles

- Acceptance criteria describe observable behavior through a public interface, stable domain boundary, or observable state.
- The contract is executed unattended by `/goal`, never by this skill: it must be complete enough that the run never needs to ask, and every AC checkable from what the run reports.
- Tests come from the contract, not the implementation. Expected results come from the request, an explicit existing contract, or a resolved material decision—not from copying the current implementation.
- Exclude private methods, class structure, file layout, algorithms, mock interactions, and implementation order unless they are themselves contractual.
- Do not create `design.md`, `plan.md`, `tasks.md`, `test-plan.md`, implementation steps, or subagent work queues. Do not invoke subagents.
- Ask only about material ambiguity, including choices that are hard to reverse. Resolve reversible choices—class names, file placement, helper shape, test placement—from repository conventions and engineering judgment.
- Ask one question at a time. There is no fixed question limit; after every answer, recompute what remains ambiguous.
- Cohesion determines decomposition. Split by independently meaningful goals and verification surfaces, never by question count or technical layer.

Read `${CLAUDE_SKILL_DIR}/references/ambiguity.md` only when classification, interview order, or decomposition is unclear.

## Workflow

### 0. Resume a blocked spec

When the input is the path of an existing spec whose `status` is `blocked`, do not start over. Re-present only the questions recorded under Open Questions, each with its recorded options and comparison, one at a time. Apply each answer, fill in the items that pointed at that question, and recompute what remains ambiguous. When nothing is on hold, set `status` to `ready` and continue from step 6. A question may be put on hold again.

### 1. Read only the context needed

Read the request, named source material, repository guidance such as `CLAUDE.md` or `AGENTS.md`, and the nearest relevant code, tests, and existing Just Specs. Stop once you can distinguish product behavior from implementation choice.

If `.just-spec/conventions.md` exists, read it. It holds decisions the team has already made for every spec; a decision it settles is not asked again. Never create or append to that file yourself.

Existing code and tests are evidence of current behavior, not authority when they conflict with the request or an explicit external contract.

### 2. Define scope and material ambiguity

Prefer one spec for one coherent outcome. An uncertainty is material only when all are true:

1. focused inspection does not resolve it;
2. multiple plausible answers remain;
3. the choice has externally observable impact—behavior, a public/shared contract, security/privacy, retention/migration, compatibility, destructive behavior, business policy—or is hard to reverse, meaning overturning it later costs a lot even though nothing observable differs today; and
4. a wrong assumption creates meaningful rework or risk.

A conventional default is never a reason to skip a question: judge conditions 3 and 4 independently of it. List sort order, the source of a date or time, numbering, tie-breaking, and rounding all have obvious defaults and still change observable behavior. The widening stops at defaults; anything condition 1 resolves stays unasked.

Split only when capabilities have distinct goals and acceptance criteria and can be implemented, verified, released, or changed independently. Do not split by controller/service/repository/frontend/test layers.

### 3. Resolve ambiguity dynamically

Choose the unresolved decision whose answer is most likely to eliminate or reshape other questions.

Ask through the `AskUserQuestion` tool, one question per prompt, with the recommended option first and marked as recommended. Fall back to plain text only when the tool is unavailable. Always state the contract impact in one sentence.

When several options are defensible for a hard-to-reverse or externally observable choice, put the comparison in your message—each option's upside and downside, then the recommendation and its reason, grounded in Out of Scope, existing Decisions, or the current codebase standard—and keep the tool options to a name and a one-line summary. Simple confirmations skip it.

The human answers by choosing. Never require free text; accept it only as an optional note.

Every question about a material ambiguity carries a hold option, placed last: the human cannot or should not decide this alone and hands it to someone else. The tool allows four options, so offer at most three real ones beside it. When the human holds a question, accept an optional note naming who should answer, never require it, and keep interviewing: go on with the remaining questions that do not depend on the held one.

Apply the answer, then recompute the remaining ambiguities. Drop questions that became irrelevant and rewrite those whose meaning changed.

For long interviews, summarize what is resolved and what remains; orientation, not a gate.

### 4. Check behavioral readiness

Do not mark the spec ready until all are true:

- the goal and the user-observable behavior are unambiguous;
- each AC is verifiable through a stable observation boundary, so another implementer can derive expected results without treating the implementation as the oracle;
- every UI AC's observation boundary is reachable with the current test basis, or its verification means is settled here as an answered question or an explicit Constraint;
- required decisions, contracts, and invariants are resolved; and
- no open issue can materially change whether the implementation is correct.

Question count is not part of the readiness test.

A spec with any question on hold is not ready: its `status` is `blocked`.

If a cohesive change is too large for one bounded run with no independent slice, narrow the release scope.

### 5. Write the contract

Use `${CLAUDE_SKILL_DIR}/templates/spec.md` and save to:

`.just-spec/specs/<slug>.md`

Include only:

- Goal
- minimal Context, with the list of Sources
- numbered Requirements
- numbered Acceptance Criteria
- the fixed Completion section
- Material Decisions and rationale
- Constraints
- Out of Scope
- Dependencies / Shared Contracts when needed
- Open Questions: `None`, or the questions on hold

Each AC states enough precondition/input, action/event, and observable result to serve as an independent verification oracle. Given/When/Then is optional.

An AC about screen output or screen interaction also states its observation boundary: what is executed and in which output the result is checked—"the rendered markup distinguishes rank and status", "an actionable button is shown only when the action can succeed". Otherwise verification drifts to a shallower layer. Do not apply it to domain or service ACs.

Keep the template's Completion section verbatim: it is the only place the rules of the run reach an unattended session.

#### Where each item came from

List what the request was made of under Sources in Context, as `S1`, `S2`, …: a ticket or document location, or the request text quoted. `.just-spec/conventions.md` is a source too: an item it settled is unmarked and cites it.

Every item under Requirements, Constraints, and Out of Scope is exactly one of three kinds:

- **unmarked** — the source says so. Cite it as `(S#)`. An item whose source you cannot cite is never left unmarked.
- **`👦`** — a human chose it in the interview. Cite the decision that records the choice as `(D#)`.
- **`🤖`** — you inferred it from the codebase or existing specs.

Acceptance criteria carry no mark. Each AC instead cites the Requirements it verifies as `(R#)`, and its origin is traced through them.

#### Decisions

Record each choice a human made as a `👦` decision with the chosen option and the main rejected option. Add `Decided by:` with the name from `git config user.name`; never ask for a name, and omit the line when the command returns nothing. When a held question is answered during a resume and the human's optional note names someone else as the one who decided, record that name instead.

The rationale is the comparison you presented, marked `🤖`. Never ask why they chose; against the recommendation, offer an optional one-line note.

Decisions you made yourself without asking are marked `🤖`.

#### Questions on hold

For each held question, write under Open Questions as `Q1`, `Q2`, …: the question, the options, each option's upside and downside, your recommendation, the contract impact, the Requirements and ACs it affects, and who should answer when the human said so. Someone who was not in the interview must be able to answer from that entry alone.

Never fill an item that depends on a held question with the recommended option. Write it as an undecided item that points at the question—`**R4:** (Q1) undecided: what happens to old notifications`—so a reviewer cannot approve something nobody decided. An undecided item carries no mark and needs no AC until its question is answered; the checks in step 6 skip it, and you never fill it in as a gap.

If multiple specs are semantically necessary, place them under `.just-spec/specs/<initiative>/` with an `overview.md` from `${CLAUDE_SKILL_DIR}/templates/overview.md`, holding only shared sources, decisions, vocabulary, cross-spec contracts, invariants, and the spec list.

### 6. Validate and hand off

Confirm that:

- every requirement is covered by one or more ACs, and every AC cites one or more requirements;
- every behavioral statement in the sources maps to a Requirement or to an Out of Scope item;
- every unmarked item cites a source and every `👦` item cites a decision;
- every expected result traces to the contract and survives an internal refactor;
- no material open question other than those on hold, and no contradiction, speculative feature, or implementation plan remains; and
- the scope fits one coherent run.

Fix non-material gaps yourself before reporting; ask again only for a new material decision.

Report:

- the spec path, key material decisions, and assumptions resolved without asking;
- a line telling the human that this spec is the only artifact the workflow asks them to review, and that the `👦` and `🤖` items deserve attention first; and
- the `/goal` line below, in a copyable block.

Fill in only the spec path; do not translate or enumerate Requirements or ACs there. The condition is the same length whatever the spec's size, and the run reads the file itself.

```text
/goal Implement the spec at <spec-path>. Done only when: you have read it; every AC in it is PASS with executed evidence; you reported a per-AC evidence table (AC / result / evidence); no Constraint is violated. Partial satisfaction is not done. If an AC is unsatisfiable or keeps failing, do not complete: report the conflict, what you tried, and the question the human must decide, then stop.
```

Offer it only when `status` is `ready`. While `status` is `blocked`, do not offer it: list the questions on hold instead, and say that running this skill again with the spec path resumes them.

That report is orientation, not an approval gate. Do not wait for sign-off, and do not start implementing.

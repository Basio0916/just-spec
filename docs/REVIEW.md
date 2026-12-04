# Reviewing a spec

A spec has two readers. One answered the questions while it was written. The other is you: a teammate who was not in that conversation and is asked to review the result.

## Look for what is missing

A wrong line in a spec is the easy case. It will be turned into a test, the test will fail or look odd, and someone will notice.

A missing line is the hard case. An acceptance criterion that was never written produces no failing test, no error, and no finding in code review. From the moment the spec is accepted it looks exactly like success. Spec review is the only place it can be caught, so read for omissions before you read for mistakes.

## Reading order

1. **`👦` items.** A human decided these. Follow the `(D#)` to the decision: who decided, which option was rejected, and why. Ask whether that person was the right one to decide, and whether you would have chosen the same.
2. **`🤖` items.** Nobody decided these; they were inferred from the codebase or from existing specs. An inference that reads naturally is the one most likely to pass unchecked.
3. **Out of Scope.** Check that nothing you expected to be delivered is listed here.
4. **Sources against Requirements.** Open the sources listed under Context and walk through them. Every behavior the source asks for should appear as a Requirement citing it as `(S#)`, or as an Out of Scope item. A sentence in the source with no counterpart is an omission.
5. **Requirements against Acceptance Criteria.** Every Requirement should be cited by at least one AC as `(R#)`. For each one, ask whether the cited ACs would actually fail if the Requirement were broken, including its boundaries and its failure cases.

Unmarked items come from the source, so they need the least attention: step 4 covers them.

## A blocked spec

A spec whose `status` is `blocked` has questions on hold under Open Questions. Each entry carries the options, their upsides and downsides, and a recommendation, so it can be answered by someone who was not in the interview. Items that depend on a held question are written as `(Q#) undecided`; they are not yet part of the contract and are not to be approved.

To answer, run `/just-spec:spec` with the path of the spec. Only the held questions are asked again.

## When review finds a mismatch

Change the spec first, then the implementation. If only the code is corrected, the spec and the code disagree from then on, and the next person who reads the spec is misled.

This holds during code review too. When a reviewer notices that the behavior is not what was wanted, the finding is about the contract, and the fix starts there.

## Where the review happens

The main path is a pull request that contains only the spec, opened before anything is implemented. A mismatch found there costs one edit to one file.

Reviewing the spec in the same pull request as the implementation also works, and is still cheaper than deriving the intended behavior from the code. Read the spec first, then the code against it.

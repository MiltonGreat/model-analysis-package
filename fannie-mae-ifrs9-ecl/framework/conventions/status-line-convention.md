# Status-line convention

Every substantive section of every governance artifact ends with a **status line** in one of three states. The status line is how a reader knows whether a section is finished, deferred, or open. Without it, a reader cannot tell an unfinished section from a finished one, and a document whose unfinished sections look finished is a document a reviewer cannot trust.

## The three states

### `Decided`

> **Status: Decided.**

The decision is made and recorded in this section. The section states the decision, the rationale, and any alternatives considered. A reader who asks "what did you decide and why" finds the answer in the section body; the status line confirms the section is complete.

Use `Decided` when:
- The decision is made and recorded.
- The rationale is stated.
- Any alternatives considered are named.
- No further work is needed on this section for the artifact to be reviewable.

### `Deferred to [artifact] — owner: [role]`

> **Status: Deferred to A02 §3.3 / NB03 — owner: [ANALYST: role].**

The decision is intentionally **not** made here. It will be made in the named artifact by the named owner. A `Deferred` status line is a *promise with a destination*: it names where the decision will be made and who will make it, and it makes the deferred item traceable to a place a reviewer can check.

Use `Deferred` when:
- The decision belongs in a different artifact (because that artifact is the authority for that kind of decision).
- The decision has a named owner.
- The decision has a named destination.
- The deferral itself is a decision — "we are not deciding this here" is a decision, and it should be recorded.

Do **not** use `Deferred` for:
- "We haven't got to it yet" — that is `Open`.
- "It will be decided somewhere, by someone" — a deferral without an owner and destination is not a deferral.

### `Open — decision needed by [milestone]`

> **Status: Open — decision needed by NB03 kickoff.**

No decision exists yet, and one is required by a stated milestone. An `Open` status line is a **test with a deadline**: it names what would close the item and by when. The milestone is what makes the openness reviewable — without it, an open item is a wish.

Use `Open` when:
- No decision exists yet.
- A decision is required.
- The milestone by which it is required is stated.

Do **not** use `Open` for:
- "We will decide this later" without a milestone — that is a decision to defer, and should be written as `Deferred`.
- "We don't know" — that is a limitation, not an open decision.

## What a status line is not

A status line is **not a summary**. It does not restate the section. It is a single state label plus, for `Deferred` and `Open`, the two pieces of information that make the state reviewable: the destination/owner, or the milestone.

A status line is **not a claim of correctness**. `Decided` means the decision is made, not that the decision is right. A decision that later turns out to be wrong is still `Decided` until it is revised — and the revision goes through the artifact's change control.

A status line is **not optional**. A section without a status line is a section whose completeness a reviewer cannot assess. The status line is the smallest unit of reviewability.

## Multi-state sections

A section can have two status lines when it records two decisions. For example, a methodology section might have:

> **Status: Decided for the mechanism; Deferred to A11 / DCR §4 for the measured fractions.**

This is one section with two states: the mechanism is decided; the measured fractions are deferred. Writing them as a single `Decided` would hide the deferral; writing them as a single `Deferred` would hide the decision. Name both.

## Where the status-line convention applies

Every section of every artifact in the repository:

- **Problem Definition Record** (A01) — each of §§1–7
- **Data Specification** (A03) — each of §§1–11
- **Feature Decision Log** (A04) — each of §§1–6
- **Methodology Document** (A05) — each of §§1–9
- **Method Specification** (A08) — each technique entry
- **Decision Criteria Register** (A07) — each of §§1–9
- **Reconciliation Record** (A09) — each of §§1–4

The convention does not apply to README files or to lesson/checklist documents, which are not governance artifacts.

## Why this convention exists

A governance artifact is only as reviewable as its **unfinished sections are visible**. An artifact where every section reads as complete is an artifact a reviewer has to trust. An artifact where the unfinished sections are labelled is an artifact a reviewer can *check* — they can skip the `Deferred` sections and focus on the `Open` ones, and they know exactly which parts of the artifact are in scope for their review.

The status-line convention is the smallest intervention that makes this possible. It costs one line per section.

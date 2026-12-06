# Reproducibility standard

A specification is written to the standard: **a second analyst, given the inputs named in the specification, produces the same output.**

This is the test a reviewer applies to every specification in the repository. It is not a claim about whether the pipeline is *correct* — that is a different question, answered by the Decision Criteria Register and the validation artifacts. It is a claim about whether the pipeline is *specified*: whether the specification is precise enough that two people following it would produce the same result.

## What the standard requires

A specification is reproducible if, and only if, for every computed quantity:

1. **The inputs are named.** Every quantity is a function of inputs the specification names — columns, parameters, constants. A specification that says "compute a PD" without naming the inputs is not reproducible.

2. **The operations are stated in order.** Every intermediate computation has a stated order relative to the others. "Combine A, B, C" is not reproducible if the order matters and the order isn't stated.

3. **The bounds are stated.** Every clip, floor, cap, and threshold is stated with its value and where it applies. A specification that says "clip to a reasonable range" is not reproducible.

4. **Every input is a function of the loan, or the population-dependence is declared.** If a computed quantity depends on the *population* (e.g. a normalizer that divides by the sample maximum), the dependence is stated explicitly and justified — or removed. A specification where the same loan receives different PDs in different samples is not reproducible in the sense this standard requires.

5. **The order of operations is unambiguous.** When two mechanisms could apply to the same quantity, the specification states which one applies and in what order. A specification that contains a contradiction cannot be checked against execution, because there are two possible executions.

## The test

A reviewer applies the standard by asking, for each computed quantity:

> **Given this specification and the inputs it names, would a second analyst produce the same output?**

If the answer is "yes," the specification is reproducible. If the answer is "probably, but it depends on what 'combine' means," or "yes, as long as the sample is the same," or "no, because the FICO term is inverted and I can't tell why," then the specification is not reproducible, and the fix is to state the missing information.

## What the standard does not require

- **Calibration.** A specification can be reproducible without being calibrated. A PD formula with analyst-specified weights is reproducible (given the weights, two people produce the same PD) but not calibrated (the weights are not fitted). The standard requires reproducibility; calibration is a separate question.

- **Correctness.** A specification can be reproducible and wrong. If the formula is stated precisely and produces the same answer for two people, it is reproducible — even if the formula is wrong. The Decision Criteria Register is the artifact that tests whether the result is *acceptable*; the reproducibility standard tests whether the specification is *precise*.

- **Determinism of external inputs.** A specification can be reproducible even if the dataset it uses is not the same on two days — as long as the specification names the input hash or version it was written against. The standard is about the specification, not about the world.

## What the standard requires you to *not* write

- **A normalizer whose denominator is a population statistic**, unless the population-dependence is declared and justified. The classic case is `x / max(x)`: if the specification doesn't say what `max` ranges over, it is not reproducible across populations.

- **A formula with an implicit operator.** "A × 0.4 / B × 0.3 / C × 0.2 / D × 0.1" is ambiguous: is that four separate terms, or one fraction? State the operator.

- **A mechanism that appears twice with different meanings.** If the specification says "lifetime PD" in one section and "stage multiplier" in another, and both apply to Stage 2, the specification must state their order and their relationship. Two mechanisms for one quantity is a contradiction the reviewer cannot resolve.

- **A validation claim that the specification cannot support.** "The model is valid" is not a specification statement. "The model's outputs satisfy [specific criterion] when [specific conditions hold]" is.

## How the standard interacts with the other artifacts

- **A03 (Data Specification)** — the data the specification is written against must be identified by version or hash. A specification for a specific dataset is reproducible against that dataset; a specification for "the data" is not.

- **A05 (Methodology Document)** — the mechanism. The reproducibility standard is what A05 is written to.

- **A07 (Decision Criteria Register)** — the criteria. The reproducibility standard does not require the criteria to be satisfied; it requires the *path to the criteria* to be stated. The criteria are the test; the specification is what gets tested.

- **A09 (Reconciliation Record)** — the audit. The reconciliation record is where the reproducibility standard is *applied*: each divergence is a failure of the specification to match the implementation, and the resolution is the fix to one or the other.

## Why this standard exists

A specification that is not reproducible is not a specification; it is a description. A description can be accurate and still not allow a second analyst to produce the same output, because it does not name the inputs, state the operations, or declare the population dependence. The reproducibility standard is what separates the two.

The standard is also the answer to "why does this matter?" A governance artifact that a reader can check against the code is more valuable than one that a reader can only admire. The reproducibility standard is what makes the artifact checkable.

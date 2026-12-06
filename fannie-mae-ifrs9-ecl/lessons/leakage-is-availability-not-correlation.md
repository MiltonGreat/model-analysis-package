# A spec that contains a contradiction cannot be checked

**The finding.** A specification that states two mechanisms for one computed quantity is a specification a reviewer cannot check against the code, because there are two possible implementations and the code can match only one of them. The reconciliation's job is to find the contradiction and resolve it — not by picking one mechanism silently, but by stating which one applies and in what order.

**Where this surfaced.** A05 §3.2 and A05 §5.1, in the Fannie Mae reconciliation. The methodology document specified a lifetime PD by composition (`1 - (1 - pd)^n`) for Stage 2 and Stage 3 loans. It also specified a stage PD multiplier (2.0× for Stage 2, 3.0× for Stage 3) applied to the unconditional PD. Both mechanisms apply to the same loans. The document did not state whether the multiplier applies *on top of* the lifetime PD, *instead of* it, or before it. The two mechanisms coexisted in the spec; the code implemented one of them (the multiplier, on the unconditional PD), and the other (lifetime PD) was effectively dead. A05 §5.1 was corrected to state the order: the lifetime PD is applied first, then the stage multiplier on top of it, then the clip.

**The generalization.** A specification's job is to make the code checkable. A specification with a contradiction is not checkable, because the check depends on which reading the reviewer takes. The two mechanisms may both be correct in isolation — the lifetime PD and the stage multiplier are both defensible techniques — but the specification has to say how they compose. A spec that doesn't say is a spec that has not made the composition decision.

**The test.** For every computed quantity, list every mechanism in the specification that could apply to it. If more than one applies, the specification must state the order, the precedence, and the relationship. If the specification is silent on any of those, the specification is a contradiction waiting to be resolved by the code.

**Why this is hard to catch in review.** A specification with two mechanisms *reads as thorough*. The author included both because both are real techniques; the reader sees both and assumes they are meant to coexist. The contradiction is invisible until the reviewer asks "which one does the code implement?" and the code implements one and not the other. The specification's thoroughness is the mask over its incoherence.

**Why fixing the code is not enough.** A reconciliation that fixes the code to match one reading of a contradictory spec has not resolved the spec. The spec still contains both mechanisms; the next reader will still ask which one applies. The reconciliation must fix the *spec* — state which mechanism applies, in what order — before or alongside the code fix. A09's resolution type for this row should be CODE *and* SPEC.

**What to do in your own project.** Read the specification as a second analyst would: for each computed quantity, try to write the code from the spec alone. If you find yourself asking "which mechanism applies?" or "in what order?", the spec has a contradiction. Fix the spec first, then the code.

**The lesson in one sentence.** A specification that names two mechanisms for one computation is a specification whose implementation the reviewer cannot predict.

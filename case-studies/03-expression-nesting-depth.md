# Case 03: Expression Set Nesting Depth Exceeded

## Context

An Expression Set had been built to calculate a complex rebate. It chained four levels of expression sets: one for base rebate, one for tier rebate, one for volume rebate, and one for promotional rebate. The team had tested each level individually. When they tested the full chain, the outermost Expression Set threw a nesting depth exceeded error.

## Symptoms

The outermost Expression Set errored at runtime with a message that included "nesting depth exceeded" and named the outermost Expression Set. The error appeared in the Action Debugger and in the production debug logs. No result was returned.

## Initial hypothesis

The team thought one of the inner Expression Sets had a configuration error. They spent a day reviewing the inner sets. All four looked correct.

## What was actually wrong

Expression Sets can call other Expression Sets. The Salesforce limit is 3 levels of nesting. The chain had 4 levels.

Level 1: BaseRebate
Level 2: BaseRebate calls TierRebate
Level 3: BaseRebate calls TierRebate calls VolumeRebate
Level 4: BaseRebate calls TierRebate calls VolumeRebate calls PromoRebate

At runtime, when PromoRebate tried to evaluate, the engine counted the chain depth as 4, which exceeded the limit of 3.

## What was done

1. Confirmed the nesting depth by reviewing the Expression Set call structure.
2. Moved the logic out of the 4-level chain into an IP. The IP called PromoRebate directly as a separate step, then passed the result to the next step.
3. This reduced the Expression Set nesting to 3 levels maximum, which was within the limit.
4. Tested the modified chain with the same inputs. It succeeded.

## What was learned

Expression Set nesting depth is a hard limit. You will not hit it until you try to run the full chain. The error message does name the outer Expression Set, which is helpful, but you need to understand the call chain to know which inner set is the problem.

Design Expression Set chains with the 3-level limit in mind. If you need more than 3 levels, move part of the chain to an IP and call the Expression Sets sequentially rather than nested.

Test the full chain end-to-end, not just individual Expression Sets. The individual tests pass because each inner set is tested in isolation. The nesting problem only appears when the full chain is invoked.

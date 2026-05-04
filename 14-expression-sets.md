# 14. Expression Sets

An Expression Set is a chainable calculation structure inside BRE. It can combine multiple expressions, conditionally route logic, and pass results between steps. It is the most powerful BRE construct and the most complex.

Think of an Expression Set as a mini-flow that lives inside BRE. You can build multi-step logic without writing Apex.

## When to use an Expression Set

Use an Expression Set when:
- You need to chain multiple lookups. For example: look up base price, then look up discount, then calculate final price.
- You need conditional logic that depends on intermediate results. For example: if the discount is above 20%, apply a different tax rate.
- You need to compute a value from multiple inputs without a lookup table.

Do not use an Expression Set when:
- A single lookup (matrix or table) handles the entire logic. Use the simpler construct.
- You need loops or recursion. Expression Sets do not support these.
- The logic is complex enough that you would need more than 50 steps. Write Apex instead.

## Structure of an Expression Set

An Expression Set is made of steps. Each step has:
- A name
- A type: Expression, Lookup, Conditional Branch
- Inputs and outputs
- A target (for conditional branches, which step to go to next)

Steps are evaluated in order. The output of one step can be the input of the next.

![Expression Set step chain](diagrams/expression-set-flow.svg)

## Calling other Expression Sets

An Expression Set can call another Expression Set. This is called nesting. The nesting depth limit is 3 levels.

If you hit the nesting depth limit, you get a runtime error. The error message names the outer Expression Set. You solve it by chaining the sets sequentially in an IP instead of nesting them inside each other.

## Expression Set actions

Each step in an Expression Set does one of three things:

**Assignment** -- Computes a value and stores it in a variable. For example: `TotalPrice = BasePrice * Quantity`.

**Lookup** -- Calls a Decision Matrix or Decision Table and stores the result. For example: `Discount = Lookup(DiscountMatrix, Tier, Category)`.

**Conditional Branch** -- Evaluates a condition and routes to a different step based on the result. For example: `IF Discount > 0.2 THEN GoTo Step 5 ELSE Continue`.

## Input and output

Expression Sets have their own input and output definitions. Define input columns just like you do for matrices and tables. Define output columns for the values the caller needs to receive.

Inside the Expression Set, intermediate variables are stored as you go. They do not need to be declared upfront, but they should follow a naming convention.

## Debugging Expression Sets

The BRE UI has a Simulation view for Expression Sets. Enter input values and step through the evaluation to see what each step produces. This is the fastest way to debug a broken Expression Set.

The simulation view shows the value of every intermediate variable at each step. Use this to find where the logic diverges from your expectation.

## Common mistakes

### Exceeding nesting depth

Nesting more than 3 Expression Sets. Solve it by moving the chain to an IP.

### Forgetting to store intermediate results

If a step produces a value that the next step needs, the value must be stored in a variable. If you forget to assign it, the next step receives nothing.

### Making the set do too much

One Expression Set that handles pricing, discounting, shipping, and tax is unmaintainable. Break it into focused pieces and chain them in the IP.

### Not handling errors

If a lookup inside an Expression Set returns no match, the default behavior is to continue with a null value. If the next step tries to use that null, it may produce an error or an unexpected result. Handle the no-match case explicitly.

## References

- [Salesforce Industries Reference: Business Rules Engine](https://developer.salesforce.com/docs/atlas.en-us.industries_reference.meta/industries_reference/business_rules_engine.htm)
- [Salesforce Help: Get Started with Business Rules Engine](https://help.salesforce.com/s/articleView?id=ind.get_started_with_business_rules_engine.htm&language=en_US&type=5)

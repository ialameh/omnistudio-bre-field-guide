# 08. Glossary

This glossary defines every term used in this field guide. It is organized alphabetically.

**Activation** -- The act of publishing a draft version of a rule as the live version. An activated version is immutable.

**BRE** -- Business Rule Engine. The OmniStudio decision logic engine. Not to be confused with the general Salesforce Flow.

**Caller** -- The Integration Procedure, Omniscript, or Flow that invokes a BRE rule. BRE is never the trigger. It is always the responder.

**Condition** -- A row-level matching rule within a Decision Table. Defines which input values or ranges match a particular output.

**Decision Matrix** -- A single-row exact-match lookup. Returns one output row for a given combination of inputs. Does not support ranges.

**Decision Table** -- A multi-row lookup that supports range conditions. Returns one or more output rows for a given set of inputs.

**Draft** -- The current working version of a rule. A draft is editable. It does not respond to invocations until activated.

**Expression Set** -- A chainable calculation structure inside BRE. Combines multiple expressions, conditional routing, and lookups in a sequence.

**Input Column** -- A defined input field for a BRE rule. Has a name, a data type, and a label.

**Input Map** -- The configuration that connects caller variables to BRE input columns.

**IP** -- Integration Procedure. A server-side logic container in OmniStudio. The recommended layer for calling BRE rules.

**Nesting Depth** -- How many Expression Sets can call other Expression Sets. The limit is three levels.

**Omniscript** -- A guided interview user interface in OmniStudio. The most common BRE caller.

**Output Column** -- A defined output field for a BRE rule. Returned to the caller via the output map.

**Output Map** -- The configuration that connects BRE output columns to caller variables.

**Permission Set** -- A collection of permissions that grants access to BRE features. Rule Engine Designer is for editing. A separate permission set covers execution.

**Rule** -- A configured piece of decision logic in BRE. Usually means a Decision Matrix or Decision Table.

**Rule Set** -- A named collection of Rules. Executed together under one umbrella.

**Simulation** -- The test mode in the BRE UI. Evaluates inputs against the draft version without activation.

**Version** -- A numbered snapshot of a rule. Every save creates a new draft version. Every activation creates a new active version.

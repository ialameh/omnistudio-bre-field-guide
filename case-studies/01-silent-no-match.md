# Case 01: Silent No-Match in Production

## Context

A team had deployed a Decision Matrix that looked up shipping surcharges based on product weight and destination zone. The matrix worked perfectly in the sandbox org. After deploying to production, customers in certain zones received no surcharge data. No error was thrown. The field just came back empty.

## Symptoms

The calling Omniscript displayed an empty surcharge. The Action Debugger in the preview showed the BRE action had returned an empty result. There were no error messages in the debug log. Users called the support team to report missing information.

## Initial hypothesis

The team assumed the rule had not been activated after deployment. But the rule was active in production.

## What was actually wrong

The input column `ZoneCode` was defined as Text in the matrix. In the sandbox, the calling IP had always passed `ZoneCode` as uppercase, e.g., "ZONE-A". In production, a different integration had changed the upstream system to pass `zonecode` in lowercase, e.g., "zone-a". The matrix was doing a case-sensitive text match, so "zone-a" did not match "ZONE-A".

The sandbox and production had different upstream data. The matrix row data was identical. The rule was correct. The data was wrong.

## What was done

1. Located the Action Debugger trace showing the actual input value being passed.
2. Compared the input value case between sandbox and production.
3. Found the lowercase discrepancy.
4. Fixed the upstream system in production to pass the ZoneCode in uppercase.
5. Added a comment to the IP documenting the case sensitivity requirement for this input.

An alternative fix would have been to add lowercase rows to the matrix as well, but the team chose to fix the data source.

## What was learned

BRE text matching is case-sensitive. When a rule works in one org and not another, check not just the rule definition but the actual input values being passed. Use the Action Debugger in the Omniscript preview to see the exact runtime values, not just the field values in the mapping configuration.

Input mapping looks correct in the IP canvas even when the actual runtime values are wrong. The mapping maps the variable names correctly. It does not enforce the content format.

Always run end-to-end smoke tests in the target environment with real data before calling a deployment complete.

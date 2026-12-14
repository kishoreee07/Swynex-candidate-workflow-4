# QA Report – Task 04
## Summary
Prepared a browser demo using the supplied fictional practice records to illustrate validation of status transitions and unauthorized access.

## Cases
- Normal: Viewer can read the synthetic list but has no update controls.
- Invalid transition: Closed → Open is rejected by the transition rule.
- Unauthorized: Guest role sees an access-denied message and no records.
- Missing input: Update without choosing a status is rejected.
- Valid transition: Pending → Open or Closed; Open → Closed.

## Assumptions
The demo transition policy is Pending→Open/Closed, Open→Closed, Closed→terminal. The task data supplies current statuses but no transition policy, so this rule is an explicit project assumption.

## Limitations
The role selector is only frontend simulation and can be bypassed. Production authorization must be enforced server-side. This is a local demo, not a hosted deployment. All data is synthetic.

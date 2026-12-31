# Production readiness review

[Tiếng Việt](./production-readiness.md)

Copy this sheet per run. Record the version, environment, date and reviewer. Check an item after saving the evidence.

- [ ] Record the version, on-call engineer and person authorized to pause the rollout.
- [ ] Choose one critical journey. Capture baseline p95 latency, error rate and normal traffic.
- [ ] Define a canary stop threshold and observation window. Compare against a control with similar traffic.
- [ ] Simulate a dependency timeout in staging. Check retry limits, queue bounds and the user-facing error.
- [ ] Restore the previous version against the new schema in staging. Time recovery and verify new writes remain readable.
- [ ] Confirm alerts reach the on-call engineer and link the runbook from the dashboard.

## Result

- Evidence ___
- Remaining risk ___
- Next action ___ · Owner ___ · Due ___

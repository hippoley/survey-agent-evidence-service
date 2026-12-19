# Evidence Service conformance probes

- Executor self-attestation is not accepted as independent proof.
- Stale observer, missing observation interval and contradictory sensor produce UNKNOWN/FAIL.
- Evidence hash or source reference mutation is detected.
- Evidence from different schema versions is validated or quarantined explicitly.
- Trace exists but physical effect is unproved: verdict is not PASS.
- Evidence cannot be overwritten during recovery; revisions preserve history.
- PASS requires the declared postcondition and observer independence profile.

**Reuse:** AECI conformance contracts and WindowPilot physical-observer evidence. No production assurance service is claimed.
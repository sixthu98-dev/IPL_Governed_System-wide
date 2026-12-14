# Deployment Stages

| Stage | Gate | Required evidence |
| --- | --- | --- |
| 0. Repository baseline | Owner, classification, branch protection, and isolation decisions | Repository inventory, ruleset status, ADR, and approvals |
| 1. Local and unit verification | Reproducible tests and static checks | Test output, dependency lock, and exact revision |
| 2. Container verification | Runtime image, digest, and lifecycle smoke tests | Image digest, install evidence, and checksum manifest |
| 3. Staging | Live environment credentials and tenant-safe data | Staging run log, test result, and environment audit |
| 4. Independent acceptance | Review of CI evidence and fail-closed behavior | Approved review, artifacts, and exception record |
| 5. Production | Required enterprise approval and rollback readiness | Deployment receipt, evidence bundle, and rollback confirmation |

## Promotion rule

A later stage may start only after the prior stage has all required evidence.
Pending or unavailable evidence is not success.

## Evidence bundle

Each promotion bundle should contain:

- exact commit SHA;
- workflow run ID and status;
- source checksum manifest;
- artifact digests;
- test and deployment logs;
- approver and approval time;
- environment and region; and
- rollback plan or rollback receipt.

# Repository and Enterprise Governance

## Repository state

The repository boundary must record:

- owner and intended customer or tenant scope;
- public or restricted classification;
- main branch protection state;
- required status checks;
- ruleset source and applicability;
- approvers and review policy; and
- secret and artifact access policy.

## Identity and authorization

Caller-controlled headers are test metadata. Authorization must use a verified
principal and repository-enforced policy.

For GitHub deployments, the control plane must enforce:

- a verified caller principal;
- organization or enterprise membership;
- repository, environment, and branch restrictions;
- approver policy; and
- short-lived or approved credential lifecycle.

Classic personal access tokens must not be the production baseline. Fine-grained
or workload identities should be used when supported.

## Ruleset migration

Use an organization or enterprise ruleset only after:

1. the ruleset is active and applicable to the target repository;
2. the required check name and app ID are confirmed;
3. branch and pull-request context requirements are documented;
4. dependency and status behavior is verified; and
5. migration is approved in an auditable branch.

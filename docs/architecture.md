# Enterprise Architecture

## Scope

The proposed system boundary is a repository-governed, provider-neutral control
plane with deployment-specific runtime adapters.

## Logical components

| Component | Responsibility |
| --- | --- |
| Repository control plane | Source control, review, branch protection, and release provenance |
| Governance policy layer | Rulesets, environment rules, approvals, and data classification |
| FastAPI orchestrator | Tenant-scoped execution and provider-neutral API contracts |
| Runtime routing | LangGraph, OpenAI Agents SDK, and Google ADK adapter selection |
| Telemetry collector | Metadata-only operational observations |
| PostgreSQL migration layer | Tenant isolation and row-level security boundaries |
| Cloud provider adapter | AWS, Azure, self-hosted, or equivalent infrastructure contracts |
| Deployment workflow | Build, test, acceptance, evidence collection, and promotion |

## Trust boundaries

- Repository identity is proven by repository state and signed or pinned commit
  metadata, not by headers supplied by a caller.
- Runtime code must verify the target tenant and environment before side effects.
- Secrets belong only in managed environment or secret stores.
- Telemetry must exclude payloads, credentials, and restricted customer content.
- Production evidence must identify the exact commit and workflow run.

## Provider-neutral contracts

Adapters implement the same lifecycle contract:

```text
validate(request)
authorize(principal, resource, action)
execute(request)
interrupt_or_resume(request)
emit_metadata(receipt)
```

The native function behind a provider adapter must remain the same where possible.
Provider-specific pause and resume behavior is translated into the common lifecycle.

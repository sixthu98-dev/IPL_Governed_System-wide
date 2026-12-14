# ADR 0001: Provider-Neutral Cloud Evolution

- Status: Proposed
- Date: 2026-12-14

## Context

The system needs to support enterprise cloud and self-hosted deployments without
coupling governance, routing, or tenant controls to a single provider.

## Decision

The repository will use provider-neutral domain contracts and provider-specific
adapters. AWS, Azure, and self-hosted implementations may share the same
authorization, telemetry, interruption, and evidence contracts.

## Consequences

- Adapter implementations require explicit conformance tests.
- Provider capabilities must not weaken tenant isolation or approval controls.
- Deployment-specific configuration remains outside source control.
- Architecture changes require a pull request and content and link integrity checks.

## Validation

This ADR is proposed until:

- the enterprise owner approves the scope;
- provider adapters have independent conformance evidence; and
- staging and production controls pass acceptance gates.

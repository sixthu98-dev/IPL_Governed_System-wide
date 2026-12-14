# IPL Governed System-wide

This repository is the evidence and documentation boundary for the enterprise
workstreams shown by the deployment and governance process. It records repository
architecture, deployment stages, environment controls, and verification status
without treating caller-supplied identity metadata as authorization evidence.

## Phase 0 baseline

- [Enterprise architecture](docs/architecture.md)
- [Deployment stages](docs/deployment-stages.md)
- [Repository governance](docs/governance.md)
- [Enterprise environments](docs/environments.md)
- [Workstreams](docs/workstreams.md)
- [Evidence inventory](docs/evidence-inventory.md)
- [Cloud evolution ADR](docs/adr/0001-cloud-evolution.md)

## Governing rule

Work is not production-ready until its evidence is:

1. reproducible from source;
2. tied to an exact commit;
3. independently reviewed; and
4. accepted by the owner responsible for the target environment.

Unknown or pending values must remain explicit. They must not be presented as
successful verification.

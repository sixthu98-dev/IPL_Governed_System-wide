# Enterprise Environments

| Environment | Purpose | Required controls |
| --- | --- | --- |
| Local | Developer verification | Sanitized fixtures, no production secrets |
| CI | Reproducible build and test | Pinned dependencies, exact revision, isolated runner |
| Staging | Pre-production integration | Staging credentials, tenant-safe data, environment approval |
| Production | Customer workload execution | Enterprise approval, restricted secrets, rollback and audit |

## Staging configuration

Staging values must be supplied through GitHub Environments:

- `WORKOS_API_KEY`
- `WORKOS_CLIENT_ID`
- `WORKOS_REDIRECT_URI`
- `SSO_CONNECTIONS_JSON`
- `SSO_ORGANIZATION_TENANT_MAP`
- `SESSION_SECRET`
- `TEST_SSO_PROVIDER_KEY`

Secret values must not be committed to source or chat logs.

## Environment approval

Production promotion requires:

- target environment confirmed;
- approvers identified;
- tenant isolation verified;
- credential lifecycle reviewed;
- deployment digest verified; and
- rollback owner and method recorded.

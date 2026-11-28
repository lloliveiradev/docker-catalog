# Security policy

## Supported versions

Docker Catalog publishes no versioned releases. The supported line is `main`.

| Version | Supported |
| ------- | --------- |
| `main`  | yes       |

The stacks are for local development. They ship development credentials and bind host ports, so run them on a private machine and never expose them to a network you do not control.

## Reporting a vulnerability

Report a vulnerability privately through GitHub Security Advisories: open the **Security** tab of this repository and choose **Report a vulnerability**.

Do not report a vulnerability in a public issue, discussion or pull request.

In scope: a stack that exposes more than its README says, an insecure default that is not documented, a secret committed to the repository. Vulnerabilities in the upstream images belong to their projects.

## Handling secrets

A credential committed to the repository is treated as an incident: rotate it first, then remove it from the history. Hooks and CI run gitleaks. The only allowlisted values are the public example keys in `infisical/.env.example` (see `.gitleaks.toml`).

# Security Policy

## Supported Versions

ARGUS is an active research project. Security fixes are currently applied to the `main` branch.

| Version | Supported |
| --- | --- |
| `main` | Yes |

## Reporting a Vulnerability

Please do **not** disclose security vulnerabilities in public issues.

Use GitHub's private vulnerability reporting/security advisory mechanism for this repository when available. Include:

- A clear description of the vulnerability
- Steps to reproduce it
- Potential impact
- Any relevant logs, traces, or proof-of-concept details
- Suggested mitigation, if known

Please do not include real API keys, credentials, personal data, or other secrets in a report.

## Security Principles

ARGUS will follow these baseline rules:

- Secrets must never be committed to the repository.
- Credentials must be supplied through environment variables or a dedicated secret manager.
- Generated code must never execute directly on the host system.
- Research experiments will run in an isolated sandbox with resource limits.
- External tools will receive the minimum permissions required.
- Dependencies should be kept current and security alerts should be reviewed promptly.
- Security-sensitive changes should be reviewed before merging.

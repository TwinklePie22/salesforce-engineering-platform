# Security Policy

## Reporting a vulnerability

Please do not report a suspected vulnerability in a public issue. If GitHub private vulnerability reporting is enabled for this repository, use **Security → Report a vulnerability**. Otherwise, contact the repository owner privately through an available channel and ask how to provide the details securely. Do not include secrets, personal data, or exploit details in a public discussion.

Include the affected file or component, the impact you observed, steps to reproduce when safe, and any suggested mitigation. We will acknowledge and assess reports as promptly as practical; please allow time for investigation and coordinated remediation before public disclosure.

## Security expectations

- Never commit credentials, tokens, private keys, or real sensitive data.
- Use least privilege for automation and integrations.
- Review changes to authentication, authorization, data handling, dependencies, and deployment controls with appropriate care.
- Follow the relevant guidance in [`standards/Security_Standards.md`](./standards/Security_Standards.md) as it is established.

## Supported versions

SEP is currently in active development and does not yet publish a supported-version matrix. Security fixes will be considered for the current development line; consumers should review changes before adopting them.

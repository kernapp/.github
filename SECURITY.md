# Security policy

## Reporting a vulnerability

Do not open a public GitHub issue for suspected vulnerabilities.

Send a private report to:

**security@kernapp.eu**

Include:

- affected repository and component,
- a concise description,
- reproduction steps or proof of concept,
- potential impact,
- suggested mitigation if known.

Do not include real user data, private chat exports, credentials, API keys, or
Vault contents. Use synthetic examples.

The project is in an early private development phase. We will acknowledge
reports when reasonably possible, but no formal response-time commitment exists
yet.

## Sensitive areas

Reports involving any of the following should always be private:

- authentication or session handling,
- cross-user data access,
- Row-Level Security,
- prompt-injection pathways that expose private context,
- model-provider credential leakage,
- import archive processing,
- deletion failures,
- Vault encryption, key handling, or plaintext exposure.

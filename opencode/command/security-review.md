---
description: Security-focused review of the change.
agent: security
---
# /security-review

Perform a security review of:

$ARGUMENTS

## Scope
- AuthN/AuthZ - every protected operation enforces authorization on the server; no trust in client-supplied identity.
- Input validation at trust boundaries; output encoding.
- Secrets - none committed, none logged, none leaked in error responses.
- Injection - SQL/NoSQL/LDAP/command/template.
- Dependencies - new packages reviewed for origin, license, known CVEs.
- Data handling - minimization, encryption in transit/at rest, retention.
- AI-specific - prompt injection, unsafe tool use, unrestricted model output.

## Output
Findings grouped by Critical / High / Medium / Low, each with evidence and suggested remediation. If clean, state the scope covered.


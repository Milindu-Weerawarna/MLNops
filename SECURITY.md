# Security Policy

## Supported versions

MLNops is under active development. Security fixes target the latest commit on `main`; older commits and private forks are not supported.

## Report a vulnerability

Do not disclose security vulnerabilities in a public issue.

Use the repository's [private security advisory](https://github.com/Milindu-Weerawarna/MLNops/security/advisories/new) and include:

- the affected component and version or commit;
- clear reproduction steps;
- potential impact;
- logs or a proof of concept with secrets removed;
- a suggested remediation, if available.

## Scope

MLNops runs as a local stdio MCP server and does not expose a network listener by default.

In scope:

- unintended command or code execution;
- input-validation bypasses that could affect the operator's machine;
- credential or secret exposure caused by MLNops;
- directly exploitable dependency vulnerabilities.

Out of scope:

- availability or behavior of third-party services;
- rate limits from NVD, AbuseIPDB, WHOIS, DNS, or CT providers;
- vulnerabilities in the operator's MCP client;
- reports produced by scanning systems without authorization.

## Responsible use

Use MLNops only for defensive research and assessments where you have explicit authorization. Operators are responsible for their targets, scan profiles, and compliance obligations.
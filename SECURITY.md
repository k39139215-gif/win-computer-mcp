# Security Policy

## Safety Boundaries & Kill-Switch

`win-computer-mcp` provides desktop and browser automation on Windows. All safety checks, rate limits, and audit logging are enforced centrally in `guard.py`:

- **Audit Trail (`audit.log`)**: All desktop/browser tool invocations are recorded locally for traceability.
- **Configuration (`config.json`)**: Controls allowed/restricted operations and safety thresholds.
- **Emergency Kill-Switch (`STOP`)**: Creating a `STOP` file in the server root directory immediately halts automation execution.

## Supported Versions

| Version | Supported |
| :--- | :--- |
| `main` (latest) | Yes |

## Reporting a Vulnerability

If you discover a security issue or sandbox bypass, please **do not** open a public issue with exploit details. Instead, report it privately via GitHub Security Advisories or contact the maintainer directly.

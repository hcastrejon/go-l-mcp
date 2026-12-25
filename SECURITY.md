# Security Policy

## Reporting a vulnerability

Please report security issues to **[security@go-l.io](mailto:security@go-l.io)**. Do not open a public issue for vulnerabilities.

Include the affected URL or component, steps to reproduce, and the impact you observed. Please do not include real user data, decryption keys (`#k=`) or published links in your report.

- Security model and threat model: <https://go-l.io/security>
- `security.txt`: <https://go-l.io/.well-known/security.txt>

## Scope notes

- go-l is zero-knowledge: content is encrypted in the browser with AES-256-GCM, and the decryption key stays in the URL fragment.
- A preview link (`#d=` or `#t=`) is not encrypted. Never put real secrets in one.

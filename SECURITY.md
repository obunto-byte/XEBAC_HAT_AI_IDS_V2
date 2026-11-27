# Security Policy

XEBAC HAT AI-IDS is intended for defensive monitoring, local development, and authorized security testing only. Monitor only systems, applications, and networks you own or have explicit permission to assess.

This repository contains a prototype, not a hardened production service. Keep it bound to localhost by default. Before shared deployment, add TLS, strong authentication, authorization, network restrictions, rate limiting, audit logging, backups, and retention controls.

Do not submit passwords, cookies, bearer tokens, API keys, private keys, or other authentication secrets. Use pseudonymous identifiers and one-way fingerprints. Do not commit .env files, databases, logs, or credentials.

Do not publish exploit details or sensitive data in a public issue. Contact the repository maintainer privately through GitHub and include the affected version, impact, and safe reproduction details.

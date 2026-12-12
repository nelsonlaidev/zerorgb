# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability in **zerorgb** (for example, related to the Named Pipe interface, HTTP + WebSocket API, OpenRGB server, Luau plugin sandbox, or SMBus/PawnIO handling), please **do not** open a public GitHub issue.

Instead, please report it privately using one of the following methods:

1. **GitHub Security Advisories** (preferred): Open a private vulnerability report via the **Security → Advisories** tab on this repository.
2. **Direct Contact**: If private advisories are unavailable, open a minimal issue asking for a private contact channel without disclosing exploit details.

Please include:
- A clear description of the issue and potential impact
- Steps to reproduce or a minimal proof of concept
- Affected version (`zerorgb-app.exe` / commit hash) and Windows version

## Scope Notes

- **Network listeners** (`zerorgb-http`, `zerorgb-openrgb`, `zerorgb-mqtt`) are bound locally or disabled by default unless explicitly configured.
- **Luau plugins** run inside a sandboxed VM with capability-gated host APIs (`plugin.toml`).
- **PawnIO** is an external signed kernel driver required only for motherboard RAM SMBus RGB; vulnerabilities in PawnIO itself should be reported upstream to [PawnIO](https://pawnio.eu/).

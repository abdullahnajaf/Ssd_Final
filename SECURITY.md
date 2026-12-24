# Security Policy

## Supported Versions

This is a learning / coursework project. Only the latest code on the `main` branch is supported.

| Version | Supported |
|---|---|
| `main` (latest) | ✅ |
| Older commits | ❌ |

## Reporting a Vulnerability

If you find a security issue in this project, please report it responsibly:

1. **Do not** open a public issue with exploit details.
2. Contact the maintainer privately through GitHub: [@abdullahnajaf](https://github.com/abdullahnajaf)
3. Include a clear description of the issue, steps to reproduce it, and its potential impact.

You can expect an acknowledgement within a few days. Once the issue is confirmed and fixed, credit will be given to the reporter if they wish.

## Security Practices in This Project

- No secrets, tokens, or passwords are stored in this repository.
- CI/CD credentials are managed through Jenkins' credential store (`credentialsId`), never hard-coded.
- `.env` files and key material are excluded via `.gitignore`.
- Automated unit tests run in the Jenkins pipeline before build and deployment stages.
- Dependencies are kept minimal to reduce the attack surface.
